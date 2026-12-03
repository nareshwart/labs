 Chef / Cinc Roles & Environments

## What Are Roles & Environments (and Why Are They Required)?

### 1. What Is a Role?
A **Role** is a reusable server profile that defines **what a server does** (for example: `webserver`, `database`, `cache`, or `base`) by bundling:
- A **`run_list`** (the ordered recipes applied to servers of that type), and
- **Role attributes** (`default_attributes` / `override_attributes`) tailored to that function.

**Why Roles are required:**
- **Eliminate repetitive `run_list` setup:** Instead of manually assigning 5–10 recipes (`base`, `firewall`, `nginx`, `app`, `monitoring`) to every new web server, you assign one `role[webserver]`.
- **Single point of update:** Adding a new recipe (like a security agent) to the `webserver` role updates every web server on its next `cinc-client` / `chef-client` run.
- **Role-specific overrides:** Reuse the same generic cookbooks across different server types by overriding attributes (like port numbers or worker counts) inside the role.
- **Dynamic service discovery (`search`):** Other nodes (such as a load balancer) can query `search(:node, 'role:webserver')` to discover all web servers automatically.

---

### 2. What Is an Environment?
An **Environment** represents a **lifecycle stage** of your infrastructure (for example: `dev`, `qa`, `staging`, `prod`) and controls:
- **Cookbook version pinning (`cookbook_versions`):** Locks which cookbook versions nodes in that stage are allowed to pull.
- **Stage-specific attributes:** Supplies environment-wide settings (e.g., debug logging in `dev`, strict TLS/warn logging in `prod`, different API endpoints).

**Why Environments are required:**
- **Safe staged rollouts:** Without environments, uploading a new cookbook (`v0.2.0`) immediately hits production servers too. Environments let `dev` test `= 0.2.0` while `prod` stays safely pinned to `= 0.1.0`.
- **Zero code duplication across stages:** The exact same cookbooks and roles run in `dev`, `staging`, and `prod`, with only environment attributes and version constraints changing.

---

## Roles vs. Environments (How They Work Together)

| Concept | Question It Answers | What It Controls | Stored In |
|---|---|---|---|
| **Role** (`webserver`, `db`) | *What is this server's job?* | `run_list`, role attributes, optional `env_run_lists` | `roles/` (`.json` or `.rb`) |
| **Environment** (`dev`, `prod`) | *Which lifecycle stage is this server in?* | **Pinned cookbook versions** (`cookbook_versions`) + stage attributes | `environments/` (`.json` or `.rb`) |

Every node belongs to **one Environment** (defaults to `_default`) and can have **one or more Roles** in its `run_list`:

```mermaid
flowchart LR
    R["🎭 Role: webserver\n• run_list: recipe[portal_app]\n• default port: 8080\n• env_run_lists (extra debug recipe in dev)"]
    ED["🧪 Environment: dev\n• portal_app = 0.2.0\n• log_level: debug\n• banner: DEV Sandbox"]
    EP["🛡️ Environment: prod\n• portal_app = 0.1.0\n• log_level: warn\n• banner: PROD Live"]

    N1["🖥️ node01 (dev web server)\nRole: webserver + Env: dev"]
    N2["🖥️ node02 (prod web server)\nRole: webserver + Env: prod"]

    R --> N1
    ED --> N1
    R --> N2
    EP --> N2
```

---

## Attribute Precedence: Role vs. Environment

Notice an important Chef rule — precedence flips between `default` and `override` attributes:

- **Default attributes (lowest → highest):**
  `Cookbook default` → `Role default_attributes` → **`Environment default_attributes`** *(Environment wins)*
- **Override attributes (lowest → highest):**
  `Cookbook override` → `Environment override_attributes` → **`Role override_attributes`** *(Role wins)*

---

## Step-by-Step Demo

In this demo we will:
1. Build a small cookbook **`portal_app`** (and simulate releasing `0.1.0` and `0.2.0`).
2. Create one Role **`webserver`** (with `env_run_lists` so `dev` runs an extra debug recipe).
3. Create two Environments **`dev`** and **`prod`** with different attributes and pinned cookbook versions.
4. Run against **Local Mode (`cinc-client -z`)** and **Chef/Cinc Server (`knife`)** to see the differences.

---

### Step 1 — Create the Repo Layout

```bash
mkdir -p ~/cinc-repo/cookbooks/portal_app/{attributes,recipes}
mkdir -p ~/cinc-repo/{roles,environments}
cd ~/cinc-repo
```

---

### Step 2 — Create the Cookbook (`portal_app`)

1. **`cookbooks/portal_app/metadata.rb`:**
```ruby
name        'portal_app'
description 'Demo cookbook for Roles and Environments'
version     '0.1.0'
```

2. **`cookbooks/portal_app/attributes/default.rb`:**
```ruby
default['portal_app']['port']      = 8080
default['portal_app']['log_level'] = 'info'
default['portal_app']['banner']    = 'Generic Default'
```

3. **`cookbooks/portal_app/recipes/default.rb`:**
```ruby
cfg = node['portal_app']

file '/tmp/portal_app.txt' do
  content <<~TEXT
    Cookbook Version : #{run_context.cookbook_collection['portal_app'].version}
    Environment      : #{node.chef_environment}
    Banner           : #{cfg['banner']}
    Port             : #{cfg['port']}
    Log Level        : #{cfg['log_level']}
  TEXT
  mode '0644'
end
```

4. **`cookbooks/portal_app/recipes/debug_tools.rb`** (only runs in `dev` via `env_run_lists`):
```ruby
file '/tmp/portal_debug_enabled.flag' do
  content "Debug mode enabled for #{node.chef_environment}\n"
  mode    '0644'
end
```

---

### Step 3 — Create the `webserver` Role (`roles/webserver.json`)

This role defines the base `run_list`, sets a role attribute (`port`), and uses `env_run_lists` so `dev` gets `portal_app::debug_tools` while `prod` does not:

```json
{
  "name": "webserver",
  "description": "Web server role with environment-aware run-list",
  "json_class": "Chef::Role",
  "chef_type": "role",
  "default_attributes": {
    "portal_app": {
      "port": 9090
    }
  },
  "override_attributes": {},
  "run_list": [
    "recipe[portal_app]"
  ],
  "env_run_lists": {
    "dev": [
      "recipe[portal_app]",
      "recipe[portal_app::debug_tools]"
    ],
    "prod": [
      "recipe[portal_app]"
    ]
  }
}
```

---

### Step 4 — Create `dev` and `prod` Environments (`environments/`)

#### `environments/dev.json`
```json
{
  "name": "dev",
  "description": "Development environment — tests new cookbook v0.2.0",
  "cookbook_versions": {
    "portal_app": "= 0.2.0"
  },
  "json_class": "Chef::Environment",
  "chef_type": "environment",
  "default_attributes": {
    "portal_app": {
      "log_level": "debug",
      "banner": "DEV Sandbox"
    }
  },
  "override_attributes": {}
}
```

#### `environments/prod.json`
```json
{
  "name": "prod",
  "description": "Production environment — locked to stable v0.1.0",
  "cookbook_versions": {
    "portal_app": "= 0.1.0"
  },
  "json_class": "Chef::Environment",
  "chef_type": "environment",
  "default_attributes": {
    "portal_app": {
      "log_level": "warn",
      "banner": "PROD Live"
    }
  },
  "override_attributes": {}
}
```

*(Prefer Ruby DSL instead of JSON? You can write `environments/prod.rb` like this:)*
```ruby
name        'prod'
description 'Production environment — locked to stable v0.1.0'
cookbook    'portal_app', '= 0.1.0'
default_attributes 'portal_app' => { 'log_level' => 'warn', 'banner' => 'PROD Live' }
```

---

### Step 5 — Run the Demo

#### Option A: Quick Local Test with Chef Zero (`-z`)
*(Note: Local mode reads the single cookbook version currently in `cookbooks/portal_app/` on disk. To test both `dev` and `prod` locally with `0.1.0`, temporarily remove `"cookbook_versions"` from `dev.json` or bump `metadata.rb` to `0.2.0` when testing `dev`.)*

```bash
cd ~/cinc-repo

# 1. Run as PROD environment
sudo rm -f /tmp/portal_debug_enabled.flag
sudo cinc-client -z -c /dev/null -E prod -o 'role[webserver]'
cat /tmp/portal_app.txt
ls -la /tmp/portal_debug_enabled.flag 2>/dev/null || echo "No debug flag in prod"
```

Expected output in `prod`:
```text
Cookbook Version : 0.1.0
Environment      : prod
Banner           : PROD Live
Port             : 9090
Log Level        : warn
No debug flag in prod
```

Now test `dev` (bump `metadata.rb` to `0.2.0` if testing version constraint):
```bash
sed -i "s/0.1.0/0.2.0/" cookbooks/portal_app/metadata.rb
sudo cinc-client -z -c /dev/null -E dev -o 'role[webserver]'
cat /tmp/portal_app.txt
cat /tmp/portal_debug_enabled.flag
```

Expected output in `dev`:
```text
Cookbook Version : 0.2.0
Environment      : dev
Banner           : DEV Sandbox
Port             : 9090
Log Level        : debug
Debug mode enabled for dev
```

---

#### Option B: Full Multi-Version Rollout via Chef / Cinc Server (`knife`)
Chef / Cinc Server stores **both** `0.1.0` and `0.2.0` at the same time so `dev` and `prod` nodes stay isolated automatically:

```bash
cd ~/cinc-repo

# 1. Upload cookbook v0.1.0 (frozen)
sed -i "s/0.2.0/0.1.0/" cookbooks/portal_app/metadata.rb
knife cookbook upload portal_app --freeze

# 2. Bump to v0.2.0 and upload it alongside v0.1.0
sed -i "s/0.1.0/0.2.0/" cookbooks/portal_app/metadata.rb
knife cookbook upload portal_app --freeze

# Confirm both versions exist on server
knife cookbook show portal_app
# portal_app   0.2.0   0.1.0

# 3. Upload role and environments
knife role from file roles/webserver.json
knife environment from file environments/dev.json
knife environment from file environments/prod.json

# 4. Assign environments & role to nodes
knife node environment_set node01 dev
knife node environment_set node02 prod

knife node run_list set node01 'role[webserver]'
knife node run_list set node02 'role[webserver]'

# 5. Converge both nodes
ssh devops@node01 "sudo cinc-client && cat /tmp/portal_app.txt"   # Gets 0.2.0 + DEV Sandbox + debug_tools
ssh devops@node02 "sudo cinc-client && cat /tmp/portal_app.txt"   # Stays on 0.1.0 + PROD Live
```

---

## `knife environment` & `knife role` Cheat Sheet

| Task | Command |
|---|---|
| Upload/update environment from file | `knife environment from file environments/prod.json` |
| List all environments | `knife environment list` |
| Show environment details | `knife environment show prod` |
| Move a node to an environment | `knife node environment_set <node> <env>` |
| Find all nodes in an environment | `knife search node "chef_environment:prod"` |
| Upload/update role from file | `knife role from file roles/webserver.json` |
| Find all nodes with a role + env | `knife search node "role:webserver AND chef_environment:prod"` |
