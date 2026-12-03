# Simple Cookbook Step-by-Step (Variables & Recipes Only)

This is a simple cookbook (`web_banner`) using **only variables and recipes** — no templates, no custom resources, no libraries, and no extra boilerplate.

### What This Cookbook Will Do
1. Read variables from `attributes/default.rb` (app name, directory, packages list, banner message).
2. Read built-in **Ohai** variables (`hostname`, `ipaddress`, `platform`).
3. Use local Ruby variables inside `recipes/default.rb`.
4. Install packages, create a folder, and write a summary file using those variables.

---

## Step 1 — Create the Minimal Folder Structure

You only need **3 files** inside a cookbook directory:

```bash
mkdir -p ~/cinc-repo/cookbooks/web_banner/{attributes,recipes}
cd ~/cinc-repo/cookbooks/web_banner
```

Resulting layout:

```text
cookbooks/web_banner/
├── metadata.rb             # Required cookbook identity
├── attributes/
│   └── default.rb          # Cookbook variables (attributes)
└── recipes/
    └── default.rb          # Recipe instructions using those variables
```

---

## Step 2 — Add `metadata.rb`

Every cookbook requires `metadata.rb` so Chef / Cinc knows its name and version.

Create `cookbooks/web_banner/metadata.rb`:

```ruby
name        'web_banner'
description 'Simple cookbook demonstrating variables and recipes'
version     '0.1.0'
```

---

## Step 3 — Define Variables in `attributes/default.rb`

In Chef / Cinc, reusable cookbook variables are called **attributes** and live under `attributes/default.rb`.

Create `cookbooks/web_banner/attributes/default.rb`:

```ruby
# Cookbook attributes (variables)
default['web_banner']['app_name'] = 'Demo Web App'
default['web_banner']['app_dir']  = '/opt/web_banner'
default['web_banner']['env_name'] = 'dev'
default['web_banner']['packages'] = %w(curl tree)
default['web_banner']['file_mode'] = '0644'
```

### Understanding the 3 Types of Variables in Chef / Cinc
| Variable Type | Syntax Example | Scope & Purpose |
|---|---|---|
| **Cookbook Attribute** | `node['web_banner']['app_name']` | Defined in `attributes/default.rb`; can be overridden per environment/node |
| **Ohai Fact (Auto)** | `node['hostname']`, `node['ipaddress']` | Auto-discovered by Ohai on every run (read-only) |
| **Local Ruby Variable** | `banner_path = "#{app_dir}/info.txt"` | Exists only inside the current recipe file |

---

## Step 4 — Write the Recipe in `recipes/default.rb`

Now reference both the **cookbook attributes** (`node['web_banner'][...]`) and **local Ruby variables** inside `recipes/default.rb`.

Create `cookbooks/web_banner/recipes/default.rb`:

```ruby
# 1. Assign cookbook attributes to short local Ruby variables (optional, keeps code clean)
app_name  = node['web_banner']['app_name']
app_dir   = node['web_banner']['app_dir']
env_name  = node['web_banner']['env_name']
pkgs      = node['web_banner']['packages']
file_mode = node['web_banner']['file_mode']

# Local computed variable
info_file = "#{app_dir}/server-info.txt"

# 2. Loop over a variable array to install packages
pkgs.each do |pkg_name|
  package pkg_name do
    action :install
  end
end

# 3. Create the app directory using a variable
directory app_dir do
  owner     'root'
  group     'root'
  mode      '0755'
  recursive true
  action    :create
end

# 4. Create a file combining cookbook attributes + Ohai system facts
file info_file do
  content <<~INFO
    Application : #{app_name}
    Environment : #{env_name}
    Hostname    : #{node['hostname']}
    IP Address  : #{node['ipaddress']}
    OS Platform : #{node['platform']} #{node['platform_version']}
  INFO
  owner  'root'
  group  'root'
  mode   file_mode
  action :create
end
```

---

## Step 5 — Validate Syntax Before Running

```bash
cd ~/cinc-repo

# Ruby syntax check
ruby -c cookbooks/web_banner/attributes/default.rb
ruby -c cookbooks/web_banner/recipes/default.rb

# Style/lint check
cookstyle cookbooks/web_banner/
```

---

## Step 6 — Run the Cookbook

### Option A: Test Locally Without a Server (`--local-mode`)
Great for fast testing on a single VM — no Chef/Cinc Server needed:

```bash
cd ~/cinc-repo
sudo cinc-client --local-mode --runlist 'recipe[web_banner]'
```

### Option B: Upload to Chef / Cinc Server and Run on a Node

```bash
# On Workstation
cd ~/cinc-repo
knife cookbook upload web_banner
knife node run_list add node01 'recipe[web_banner]'

# On Node (node01)
sudo cinc-client
```

### Verify the Output

```bash
cat /opt/web_banner/server-info.txt
```

Example output:

```text
Application : Demo Web App
Environment : dev
Hostname    : node01
IP Address  : 10.0.1.15
OS Platform : ubuntu 22.04
```

---

## Step 7 — Override Variables Without Editing the Recipe

The whole point of putting variables in `attributes/default.rb` is that you can change behavior **without changing the recipe**.

Create a quick JSON override file `custom-vars.json`:

```json
{
  "web_banner": {
    "app_name": "Production API",
    "env_name": "prod"
  }
}
```

Run again passing `-j custom-vars.json`:

```bash
sudo cinc-client --local-mode -j custom-vars.json --runlist 'recipe[web_banner]'
cat /opt/web_banner/server-info.txt
```

Output updates automatically:

```text
Application : Production API
Environment : prod
Hostname    : node01
IP Address  : 10.0.1.15
OS Platform : ubuntu 22.04
```

---

## Understanding Attribute Syntax & Alternatives

### Why `default['web_banner']['app_name']` Looks Like That
That line does two things at once:
1. **`default[...]` (Precedence Level):** Marks the value as a base default so Roles, Environments, or `-j custom-vars.json` can override it later.
2. **`['web_banner']['app_name']` (Namespace):** Chef / Cinc merges attributes from **all** cookbooks on a node into one shared `node` hash. Prefixing with the cookbook name (`'web_banner'`) prevents your keys (`app_name`, `port`, etc.) from colliding with another cookbook's keys.

### Other Ways to Write Variables

#### 1. Plain Ruby variables inside `recipes/default.rb` (simplest)
If a value never needs to be overridden by Environments, Roles, or `-j` JSON:

```ruby
app_name = 'Demo Web App'
app_dir  = '/opt/web_banner'
```

- **Pros:** Pure Ruby, no `default[...]` syntax.
- **Cons:** Hardcoded in the recipe — requires editing the recipe to change values.

#### 2. Ruby `.tap` block in `attributes/default.rb` (avoids repeating the prefix)
```ruby
default['web_banner'].tap do |wb|
  wb['app_name']  = 'Demo Web App'
  wb['app_dir']   = '/opt/web_banner'
  wb['env_name']  = 'dev'
  wb['packages']  = %w(curl tree)
  wb['file_mode'] = '0644'
end
```

#### 3. Single Hash assignment in `attributes/default.rb`
```ruby
default['web_banner'] = {
  'app_name'  => 'Demo Web App',
  'app_dir'   => '/opt/web_banner',
  'env_name'  => 'dev',
  'packages'  => %w(curl tree),
  'file_mode' => '0644',
}
```
> [!NOTE]
> Assigning `=` to `default['web_banner']` replaces the top-level hash, whereas individual lines or `.tap` update keys one by one.

#### 4. Flat attribute (no cookbook namespace)
```ruby
default['app_name'] = 'Demo Web App'   # Read as node['app_name']
```
Valid, **but avoid it** in multi-cookbook setups because another cookbook using `default['app_name']` will overwrite yours.

#### 5. Other precedence keywords (`override`, `normal`)
Instead of `default[...]`, Chef also supports `override[...]` (higher priority, used in wrapper cookbooks) and `normal[...]` (persisted on the node object in Chef Server). In most cookbooks, `default[...]` is recommended.

### Quick Rule of Thumb
- **Static value internal to the recipe?** → Use a plain Ruby variable inside `recipes/default.rb`.
- **Tunable value (`dev` vs `prod`, Roles, `-j` JSON)?** → Use `default['cookbook_name']['var']` (or `.tap`) in `attributes/default.rb`.
