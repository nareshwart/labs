# Modular Cookbook — Subdirectories & Non-`default.rb` Files

Real-world cookbooks rarely cram everything into a single `recipes/default.rb` and `attributes/default.rb`. Instead, they split logic across **multiple named files** and **subdirectories** so different server roles, OS platforms, and teams can reuse parts of the same cookbook cleanly.

---

## Directory Layout (`app_stack` Cookbook)

```text
cookbooks/app_stack/
├── metadata.rb
├── attributes/
│   ├── default.rb                  # Core shared attributes (loaded FIRST)
│   ├── nginx.rb                    # Web-tier variables (loaded alphabetically)
│   └── database.rb                 # DB-tier variables (loaded alphabetically)
├── files/
│   ├── ubuntu/
│   │   └── sysctl.conf             # Auto-selected on Ubuntu nodes
│   ├── redhat/
│   │   └── sysctl.conf             # Auto-selected on RHEL / Rocky / Alma nodes
│   └── default/
│       ├── sysctl.conf             # Fallback for any other OS
│       └── scripts/
│           └── healthcheck.sh      # Nested subdirectory -> source 'scripts/healthcheck.sh'
├── templates/
│   └── default/
│       ├── nginx/
│       │   └── app.conf.erb        # Nested subdirectory -> source 'nginx/app.conf.erb'
│       └── systemd/
│           └── app.service.erb     # Nested subdirectory -> source 'systemd/app.service.erb'
├── recipes/
│   ├── default.rb                  # Orchestrator (includes all modular recipes)
│   ├── base_os.rb                  # OS tuning & scripts -> recipe[app_stack::base_os]
│   ├── nginx.rb                    # Web tier only       -> recipe[app_stack::nginx]
│   └── database.rb                 # DB tier only        -> recipe[app_stack::database]
├── resources/
│   └── app_vhost.rb                # Custom resource (creates `app_stack_app_vhost`)
└── libraries/
    └── port_helper.rb              # Pure Ruby helper methods
```

> [!IMPORTANT]
> **How Chef / Cinc resolves subdirectories across folders:**
> - **`files/` & `templates/`:** Support **both** platform-specificity folders (`ubuntu-22.04/`, `ubuntu/`, `redhat/`, `default/`) **and** nested logical folders (`scripts/healthcheck.sh`, `nginx/app.conf.erb`).
> - **`attributes/`:** All `*.rb` files directly inside `attributes/` are loaded automatically (`default.rb` first, then the rest alphabetically).
> - **`recipes/`:** Place modular recipe files **directly** inside `recipes/` (`nginx.rb`, `database.rb`) so you can call `recipe[app_stack::nginx]`. Chef expects flat `.rb` files under `recipes/`, not nested subfolders.

---

## Purpose of Each File & Subdirectory

| File / Subdirectory | Purpose | Real-World Use Case |
|---|---|---|
| `attributes/nginx.rb`, `attributes/database.rb` | Group variables by component | Keeps large attribute sets readable instead of one 300-line `default.rb` |
| `files/ubuntu/` vs `files/redhat/` | OS-specific static files | Ship different `sysctl.conf`, repo configs, or PAM files per OS without `if/else` in recipes |
| `files/default/scripts/` | Organize static assets by category | Keep `scripts/`, `certs/`, and `banners/` tidy inside big cookbooks |
| `templates/default/nginx/`, `systemd/` | Group ERB templates by service | Avoids filename collisions when one cookbook manages multiple services |
| `recipes/base_os.rb`, `nginx.rb`, `database.rb` | Independent functional units | Web servers run only `app_stack::nginx`; DB servers run only `app_stack::database` |
| `recipes/default.rb` | High-level entry point | All-in-one dev/test VM runs `recipe[app_stack]` to assemble every tier |
| `resources/app_vhost.rb` | Reusable custom resource | Declare multiple virtual hosts cleanly without repeating boilerplate |
| `libraries/port_helper.rb` | Shared Ruby logic | Validate ports or compute values cleanly outside recipe DSL |

---

## Step-by-Step Implementation

### Step 1 — Create the Folder Tree

```bash
mkdir -p ~/cinc-repo/cookbooks/app_stack/{attributes,recipes,libraries,resources}
mkdir -p ~/cinc-repo/cookbooks/app_stack/files/{ubuntu,redhat,default/scripts}
mkdir -p ~/cinc-repo/cookbooks/app_stack/templates/default/{nginx,systemd}
```

---

### Step 2 — `metadata.rb`

```ruby
# cookbooks/app_stack/metadata.rb
name        'app_stack'
description 'Modular multi-tier cookbook with subdirectories and named files'
version     '0.1.0'
```

---

### Step 3 — Multiple Attribute Files (`attributes/`)

1. **`attributes/default.rb`** (loaded first — shared globals):
```ruby
default['app_stack']['app_name'] = 'orders'
default['app_stack']['app_dir']  = '/opt/orders'
```

2. **`attributes/nginx.rb`** (web-tier settings):
```ruby
default['app_stack']['nginx']['port']        = 8080
default['app_stack']['nginx']['server_name'] = 'orders.internal'
```

3. **`attributes/database.rb`** (DB-tier settings):
```ruby
default['app_stack']['db']['engine'] = 'postgresql'
default['app_stack']['db']['port']   = 5432
```

---

### Step 4 — Platform-Specific & Nested `files/`

1. **`files/ubuntu/sysctl.conf`** (used automatically on Ubuntu):
```conf
# Ubuntu network tuning
net.core.somaxconn = 1024
```

2. **`files/redhat/sysctl.conf`** (used automatically on RHEL/CentOS/Rocky):
```conf
# RHEL network tuning
net.core.somaxconn = 2048
```

3. **`files/default/sysctl.conf`** (fallback for other OSes):
```conf
# Generic fallback tuning
net.core.somaxconn = 512
```

4. **`files/default/scripts/healthcheck.sh`** (nested subdirectory):
```bash
#!/usr/bin/env bash
set -euo pipefail
echo "Node $(hostname) is healthy at $(date)"
```

---

### Step 5 — Nested `templates/`

1. **`templates/default/nginx/app.conf.erb`**:
```erb
server {
    listen <%= @port %>;
    server_name <%= @server_name %>;
    root <%= @doc_root %>;
}
```

2. **`templates/default/systemd/app.service.erb`**:
```ini
[Unit]
Description=<%= @app_name %> background worker
After=network.target

[Service]
ExecStart=/usr/local/bin/healthcheck.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

---

### Step 6 — Multiple Recipes (`recipes/`)

1. **`recipes/base_os.rb`** (pulls OS-matched `sysctl.conf` + nested script):
```ruby
# Automatically selects files/ubuntu/sysctl.conf, files/redhat/sysctl.conf, or files/default/sysctl.conf
cookbook_file '/etc/sysctl.d/99-app-stack.conf' do
  source 'sysctl.conf'
  mode   '0644'
end

# References nested subdirectory inside files/default/scripts/
cookbook_file '/usr/local/bin/healthcheck.sh' do
  source 'scripts/healthcheck.sh'
  mode   '0755'
end
```

2. **`recipes/nginx.rb`** (web tier only — uses nested templates):
```ruby
package 'nginx' do
  action :install
end

directory node['app_stack']['app_dir'] do
  recursive true
  mode      '0755'
end

# References nested subdirectory inside templates/default/nginx/
template '/etc/nginx/conf.d/app_stack.conf' do
  source 'nginx/app.conf.erb'
  variables(
    port:        node['app_stack']['nginx']['port'],
    server_name: node['app_stack']['nginx']['server_name'],
    doc_root:    node['app_stack']['app_dir']
  )
  notifies :reload, 'service[nginx]', :delayed
end

service 'nginx' do
  action [:enable, :start]
end
```

3. **`recipes/database.rb`** (DB tier only):
```ruby
package node['app_stack']['db']['engine'] do
  action :install
end

file '/etc/app_stack_db.info' do
  content "DB Engine: #{node['app_stack']['db']['engine']} on port #{node['app_stack']['db']['port']}\n"
  mode    '0644'
end
```

4. **`recipes/default.rb`** (orchestrator that combines all recipes):
```ruby
include_recipe 'app_stack::base_os'
include_recipe 'app_stack::nginx'
include_recipe 'app_stack::database'
```

---

### Step 7 — Named `libraries/` & `resources/` Files

1. **`libraries/port_helper.rb`** (shared Ruby validation helper):
```ruby
module AppStack
  module PortHelper
    def valid_app_port?(port)
      port.is_a?(Integer) && port.between?(1024, 65535)
    end
  end
end

Chef::DSL::Universal.include(AppStack::PortHelper)
```

2. **`resources/app_vhost.rb`** (reusable custom resource):
```ruby
provides :app_stack_app_vhost
unified_mode true

property :site_name, String, name_property: true
property :port,      Integer, default: 8080
property :doc_root,  String, required: true

action :create do
  raise "Invalid port: #{new_resource.port}" unless valid_app_port?(new_resource.port)

  template "/etc/nginx/conf.d/#{new_resource.site_name}.conf" do
    source 'nginx/app.conf.erb'
    variables(
      port:        new_resource.port,
      server_name: "#{new_resource.site_name}.internal",
      doc_root:    new_resource.doc_root
    )
  end
end
```

---

## Real-World Use Cases: How Nodes Run Only What They Need

Instead of installing Nginx and PostgreSQL on every server, assign **specific recipes** per node role:

```bash
# 1. Web server VM — installs ONLY base OS tuning + Nginx (no database!)
sudo cinc-client --local-mode --runlist 'recipe[app_stack::base_os],recipe[app_stack::nginx]'

# 2. Database server VM — installs ONLY base OS tuning + Database (no Nginx!)
sudo cinc-client --local-mode --runlist 'recipe[app_stack::base_os],recipe[app_stack::database]'

# 3. Single all-in-one Dev/Lab VM — runs default.rb (everything)
sudo cinc-client --local-mode --runlist 'recipe[app_stack]'
```

With Chef / Cinc Server:

```bash
knife node run_list add web01 'recipe[app_stack::base_os],recipe[app_stack::nginx]'
knife node run_list add db01  'recipe[app_stack::base_os],recipe[app_stack::database]'
```

---

## Key Takeaways
- **Split `recipes/` by role or lifecycle** (`install.rb`, `configure.rb`, `nginx.rb`, `database.rb`) and use `default.rb` purely as an orchestrator with `include_recipe`.
- **Split `attributes/` by component** (`nginx.rb`, `database.rb`) so configuration remains easy to navigate.
- **Use subdirectories inside `files/` and `templates/`** both for **OS specificity** (`ubuntu/`, `redhat/`, `default/`) and **clean asset grouping** (`nginx/`, `systemd/`, `scripts/`).
