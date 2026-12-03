# Chef / Cinc Roles — Complete Guide & Demo

## What Is a Role?

A **Role** is a reusable blueprint in Chef / Cinc that defines **what a server's purpose is** (for example: `webserver`, `database`, `cache`, or `base`) by bundling two things together:

1. **`run_list`**: An ordered list of recipes (and even other nested roles) to run on every node assigned this role.
2. **Attribute values** (`default_attributes` / `override_attributes`): Role-specific settings (e.g., ports, worker counts, feature flags) that customize cookbooks for that server type.

```mermaid
flowchart LR
    R["🎭 Role: webserver\n• run_list: [base, nginx, simple_web]\n• attributes: port=80, env_label='Web Tier'"]
    N1["🖥️ web01\nrun_list: role[webserver]"]
    N2["🖥️ web02\nrun_list: role[webserver]"]
    N3["🖥️ web03\nrun_list: role[webserver]"]

    R --> N1
    R --> N2
    R --> N3
```

---

## Where & How Are Roles Used?

### Where They Live
Roles are stored inside the `roles/` folder of your `chef-repo` / `cinc-repo` in either **JSON** (`roles/webserver.json`) or **Ruby DSL** (`roles/webserver.rb`) format, and uploaded to Chef / Cinc Server (or read directly by Chef Zero `-z`).

### How & Why Teams Use Roles

| Use Case | Without Roles | With Roles |
|---|---|---|
| **Consistent Server Groups** | Manually assign `recipe[base], recipe[firewall], recipe[nginx], recipe[monitoring]` to all 20 web servers | Assign one `role[webserver]` to all 20 nodes |
| **Fleet-Wide Updates** | Edit the `run_list` on every single node one by one | Update `roles/webserver.json` once → all 20 nodes pick it up on next `cinc-client` run |
| **Role-Specific Settings** | Duplicate cookbooks or pass `-j` JSON manually | Set `default_attributes` / `override_attributes` right inside the role |
| **Dynamic Discovery (`search`)** | Hardcode web server IPs in your load balancer config | Load balancer runs `search(:node, 'role:webserver')` to discover all web nodes automatically |
| **Environment Variants** | Maintain separate role copies per stage | Use `env_run_lists` inside one role (e.g., extra debug tools in `dev`, strict hardening in `prod`) |

### Roles vs. Cookbooks vs. Environments vs. Policyfiles

| Concept | Answers the Question... |
|---|---|
| **Cookbook** | *How* to install and configure a piece of software (e.g., `nginx`) |
| **Role** | *What kind of server* this node is (e.g., `webserver` = `base` + `nginx` + `app`) |
| **Environment** | *Which lifecycle stage* this node belongs to (e.g., `dev`, `staging`, `prod` + pinned cookbook versions) |
| **Policyfile** | *Modern alternative* combining role-like run-lists + exact locked cookbook versions in one reproducible artifact |

---

## Simple Hands-On Demo (`webserver` Role)

In this demo, we create a tiny cookbook (`simple_web`) with default values, then use a **`webserver` role** to bundle its run-list and override its variables without editing the cookbook.

### Step 1 — Create a Simple Cookbook (`simple_web`)

```bash
mkdir -p ~/cinc-repo/cookbooks/simple_web/{attributes,recipes}
mkdir -p ~/cinc-repo/roles
```

1. **`cookbooks/simple_web/metadata.rb`:**
```ruby
name        'simple_web'
description 'Minimal web demo cookbook for Role testing'
version     '0.1.0'
```

2. **`cookbooks/simple_web/attributes/default.rb`** (base defaults):
```ruby
default['simple_web']['site_title'] = 'Default Generic Page'
default['simple_web']['port']       = 8080
```

3. **`cookbooks/simple_web/recipes/default.rb`:**
```ruby
package 'nginx' do
  action :install
end

file '/var/www/html/index.html' do
  content <<~HTML
    <h1>#{node['simple_web']['site_title']}</h1>
    <p>Server: #{node['hostname']} | Port: #{node['simple_web']['port']}</p>
  HTML
  mode '0644'
end

file '/etc/nginx/conf.d/simple_web.conf' do
  content <<~NGINX
    server {
        listen #{node['simple_web']['port']};
        root /var/www/html;
        index index.html;
    }
  NGINX
  mode     '0644'
  notifies :reload, 'service[nginx]', :delayed
end

service 'nginx' do
  action [:enable, :start]
end
```

---

### Step 2 — Create the `webserver` Role

You can write a role in **JSON** or **Ruby** (both work identically — pick whichever you prefer; JSON is the most common).

#### Option A: JSON Format (`roles/webserver.json`)
```json
{
  "name": "webserver",
  "description": "Web server tier running Nginx and simple_web",
  "json_class": "Chef::Role",
  "default_attributes": {
    "simple_web": {
      "site_title": "Production Web Tier (Configured by Role!)",
      "port": 8088
    }
  },
  "override_attributes": {},
  "chef_type": "role",
  "run_list": [
    "recipe[simple_web]"
  ]
}
```

#### Option B: Ruby DSL Format (`roles/webserver.rb`)
```ruby
name        'webserver'
description 'Web server tier running Nginx and simple_web'

run_list 'recipe[simple_web]'

default_attributes(
  'simple_web' => {
    'site_title' => 'Production Web Tier (Configured by Role!)',
    'port'       => 8088,
  }
)
```

> [!NOTE]
> **`default_attributes` vs `override_attributes` in a Role:**
> - Role `default_attributes` beats a cookbook's `attributes/default.rb` (so our role overrides `8080` → `8088`).
> - Role `override_attributes` has even higher precedence and beats cookbook `override` attributes too.

---

### Step 3 — Run the Role Demo

#### Option A: Run Locally Without a Server (Chef Zero `-z`)
```bash
cd ~/cinc-repo
sudo cinc-client -z -o 'role[webserver]'
```

#### Option B: Upload & Run via Chef / Cinc Server (`knife`)
```bash
cd ~/cinc-repo

# 1. Upload the cookbook and the role to Chef / Cinc Server
knife cookbook upload simple_web
knife role from file roles/webserver.json

# 2. Verify the role exists on the server
knife role list
knife role show webserver

# 3. Assign the role to a node (e.g., node01)
knife node run_list add node01 'role[webserver]'

# 4. Run cinc-client on node01
ssh devops@node01 "sudo cinc-client"
```

---

### Step 4 — Verify the Role Applied Both the Recipe & Attribute Overrides

```bash
curl http://localhost:8088
```

Expected output:

```html
<h1>Production Web Tier (Configured by Role!)</h1>
<p>Server: node01 | Port: 8088</p>
```

Notice how `simple_web` had `Default Generic Page` and port `8080` in its cookbook attributes, yet the node converged with **`Production Web Tier (Configured by Role!)`** on port **`8088`** because `role[webserver]` supplied those attributes!

---

### Step 5 — Quick Cheat Sheet for `knife role` Commands

| Task | Command |
|---|---|
| Upload / update role from file | `knife role from file roles/webserver.json` |
| List all roles on server | `knife role list` |
| Inspect a role's run-list & attributes | `knife role show webserver` |
| Assign role to a node | `knife node run_list add <node> 'role[webserver]'` |
| Remove role from a node | `knife node run_list remove <node> 'role[webserver]'` |
| Delete a role from server | `knife role delete webserver` |
| Find all nodes with a role | `knife search node "role:webserver"` |
