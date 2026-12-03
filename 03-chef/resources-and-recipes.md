# Built-in Resources & Recipes

## What Are Chef Resources?

A **resource** is the smallest, fundamental building block in Chef / Cinc. It is a declarative Ruby statement that describes **one specific piece of your system** (such as a package, file, directory, user, cron job, or service) and the **desired state** it should be in.

Key characteristics of Chef resources:
- **Declarative ("what", not "how"):** You state *what* you want (e.g., *"ensure `nginx` is installed and running"*), rather than writing OS-specific shell scripts.
- **Cross-platform abstraction:** A single `package 'nginx'` or `service 'nginx'` resource automatically uses the right backend tool (`apt`, `dnf`, `yum`, `systemd`, etc.) based on the OS.
- **Idempotent:** Chef checks the system's current state first and only makes changes if the current state differs from the desired state.
- **Building blocks of recipes:** If **resources** are the individual bricks, a **recipe** is the ordered file that puts those bricks together.

> Official reference: [All Infra Resources — docs.chef.io](https://docs.chef.io/resources/)

---

## Anatomy of a Resource Block

Every built-in resource follows this pattern:

```ruby
resource_type 'resource_name' do
  property_name value
  another_prop  value
  action        :action_name
end
```

| Part | Meaning | Example |
|---|---|---|
| `resource_type` | What kind of OS object you want to manage | `package`, `file`, `service`, `user` |
| `'resource_name'` | The default "name property" (e.g., package name, file path, username) | `'nginx'`, `'/etc/motd'`, `'webapp'` |
| `properties` | Configuration settings for that resource | `mode '0644'`, `owner 'root'`, `content '...'` |
| `action` | What to do (`:install`, `:create`, `:start`, etc.). If omitted, uses the resource's default action. | `action :install` or `action [:enable, :start]` |

---

## What Is a Recipe?

A **recipe** is a Ruby DSL file (e.g., `setup_webapp.rb`) that declares the **desired state** of a machine using **resources** (`package`, `file`, `directory`, `service`, `user`, `execute`, etc.).

You **do not need a cookbook or a server** to write and run a recipe locally — you can run any standalone `.rb` recipe file directly on your machine using `cinc-apply` (or `chef-apply`).

Key rules about recipes:
- **Executed in order:** Resources run top-to-bottom in the order they appear in the file.
- **Two-phase execution:**
  1. **Compile phase:** Evaluates Ruby variables/logic and builds a list of resources to manage.
  2. **Converge phase:** Checks each resource's current state and applies changes **only if needed** (idempotency).

> Official guide: [About Recipes — docs.chef.io](https://docs.chef.io/recipes/) | [Recipe DSL Reference](https://docs.chef.io/dsl_recipe/)

---

## Complete Standalone Recipe Example (`setup_webapp.rb`)

Save this single file anywhere (for example, `~/setup_webapp.rb`) — no extra directories required:

```ruby
# setup_webapp.rb

# Local Ruby variables
app_dir  = '/opt/webapp'
app_port = 8080

# 1. Refresh apt cache periodically (Debian/Ubuntu)
apt_update 'daily_refresh' do
  frequency 86_400
  action    :periodic
  only_if   { platform_family?('debian') }
end

# 2. Install packages
package %w(nginx curl) do
  action :install
end

# 3. Create group and service user
group 'webapp' do
  action :create
end

user 'webapp' do
  group  'webapp'
  home   app_dir
  shell  '/bin/bash'
  system true
  action :create
end

# 4. Create application directory
directory app_dir do
  owner     'webapp'
  group     'webapp'
  mode      '0755'
  recursive true
  action    :create
end

# 5. Write a landing page file using Ohai system facts
file "#{app_dir}/index.html" do
  content <<~HTML
    <h1>Hello from #{node['hostname']}</h1>
    <p>OS: #{node['platform']} #{node['platform_version']}</p>
  HTML
  owner  'webapp'
  group  'webapp'
  mode   '0644'
  action :create
end

# 6. Write Nginx config directly using `file` and reload nginx ONLY if changed
file '/etc/nginx/conf.d/webapp.conf' do
  content <<~NGINX
    server {
        listen #{app_port};
        root #{app_dir};
        index index.html;
    }
  NGINX
  mode     '0644'
  notifies :reload, 'service[nginx]', :delayed
end

# 7. Run a one-time command safely using a guard
execute 'init_webapp_marker' do
  command "date > #{app_dir}/.initialized"
  not_if  { ::File.exist?("#{app_dir}/.initialized") }
end

# 8. Ensure nginx service is enabled and running
service 'nginx' do
  supports status: true, restart: true, reload: true
  action   [:enable, :start]
end
```

---

## How to Run a Standalone Recipe Locally

Use **`cinc-apply`** (or `chef-apply` if using official Chef Workstation) to execute a single `.rb` recipe file directly:

### 1. Check Ruby Syntax First
```bash
ruby -c setup_webapp.rb
```

### 2. Apply the Recipe Locally
```bash
# Cinc
sudo cinc-apply setup_webapp.rb

# Official Chef
sudo chef-apply setup_webapp.rb
```

### 3. Verify Idempotency
Run `sudo cinc-apply setup_webapp.rb` a second time — every resource reports `(up to date)` and nothing changes unless configuration drifted.

---

## Essential Built-in Resources Reference

### 1. Packages

| Resource | Purpose | Common Actions | Key Properties | Official Docs |
|---|---|---|---|---|
| `package` | Cross-platform package management (`apt`, `dnf`, `yum`, etc.) | `:install` *(default)*, `:upgrade`, `:remove`, `:purge` | `package_name`, `version`, `options` | [package docs](https://docs.chef.io/resources/package/) |
| `apt_update` | Update `apt` package cache on Debian/Ubuntu | `:periodic` *(default)*, `:update` | `frequency` (seconds) | [apt_update docs](https://docs.chef.io/resources/apt_update/) |

```ruby
package 'git' do
  action :install
end
```

---

### 2. Files & Directories

| Resource | Purpose | Common Actions | Key Properties | Official Docs |
|---|---|---|---|---|
| `file` | Create/manage file directly from inline string | `:create` *(default)*, `:create_if_missing`, `:delete`, `:touch` | `path`, `content`, `owner`, `group`, `mode` | [file docs](https://docs.chef.io/resources/file/) |
| `directory` | Create/manage folders & permissions | `:create` *(default)*, `:delete` | `path`, `owner`, `group`, `mode`, `recursive` | [directory docs](https://docs.chef.io/resources/directory/) |
| `remote_file` | Download file from HTTP/HTTPS/FTP URL | `:create` *(default)*, `:create_if_missing`, `:delete` | `source`, `checksum`, `owner`, `group`, `mode` | [remote_file docs](https://docs.chef.io/resources/remote_file/) |

```ruby
remote_file '/tmp/app.tar.gz' do
  source   'https://example.com/releases/app-1.0.tar.gz'
  checksum 'e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855'
  mode     '0644'
  action   :create_if_missing
end
```

---

### 3. Services

| Resource | Purpose | Common Actions | Key Properties | Official Docs |
|---|---|---|---|---|
| `service` | Start, stop, restart, reload, enable/disable OS services | `:start`, `:stop`, `:restart`, `:reload`, `:enable`, `:disable`, `:nothing` *(default)* | `service_name`, `supports`, `start_command`, `restart_command` | [service docs](https://docs.chef.io/resources/service/) |

```ruby
service 'nginx' do
  action [:enable, :start]
end
```

---

### 4. Users & Groups

| Resource | Purpose | Common Actions | Key Properties | Official Docs |
|---|---|---|---|---|
| `user` | Manage local OS users | `:create` *(default)*, `:modify`, `:remove`, `:lock`, `:unlock` | `username`, `uid`, `gid`, `home`, `shell`, `system`, `manage_home` | [user docs](https://docs.chef.io/resources/user/) |
| `group` | Manage local OS groups | `:create` *(default)*, `:modify`, `:remove`, `:manage`, `:append` | `group_name`, `gid`, `members`, `append` | [group docs](https://docs.chef.io/resources/group/) |

---

### 5. Commands & Scripts (Use Guards for Idempotency!)

| Resource | Purpose | Common Actions | Key Properties | Official Docs |
|---|---|---|---|---|
| `execute` | Run a single OS command | `:run` *(default)*, `:nothing` | `command`, `creates`, `cwd`, `environment`, `user`, `timeout` | [execute docs](https://docs.chef.io/resources/execute/) |
| `bash` | Run a multi-line Bash script | `:run` *(default)*, `:nothing` | `code`, `creates`, `cwd`, `environment`, `user`, `flags` | [bash docs](https://docs.chef.io/resources/bash/) |

```ruby
bash 'build_assets' do
  cwd     '/opt/webapp'
  code    <<~BASH
    npm ci
    npm run build
  BASH
  creates '/opt/webapp/dist/index.html'
end
```

---

### 6. Scheduled Jobs

| Resource | Purpose | Common Actions | Key Properties | Official Docs |
|---|---|---|---|---|
| `cron` | Manage crontab entries | `:create` *(default)*, `:delete` | `minute`, `hour`, `day`, `month`, `weekday`, `command`, `user` | [cron docs](https://docs.chef.io/resources/cron/) |

```ruby
cron 'cleanup_logs' do
  minute  '0'
  hour    '2'
  command '/usr/local/bin/cleanup.sh'
  user    'root'
end
```

---

## Common Properties Available on ALL Resources

Every built-in resource inherits common functionality ([Common Resource Functionality Docs](https://docs.chef.io/resource_common/)):

### 1. Guards (`only_if` and `not_if`)
Prevent a resource from running unless a condition is met — essential for keeping `execute` and `bash` idempotent.

```ruby
execute 'run_db_migration' do
  command '/opt/webapp/migrate.sh'
  only_if { ::File.exist?('/opt/webapp/migrate.sh') }
  not_if  'test -f /opt/webapp/.migrated'   # String runs as a shell command (exit 0 = true)
end
```
- **Ruby block `{ ... }`:** Evaluated as Ruby truthiness.
- **String `'...'`:** Executed in a shell; exit code `0` means `true`.

### 2. Notifications (`notifies` and `subscribes`)
React only when another resource actually changes something:
- **`:delayed`** *(default)* — runs once at the very end of the run (avoids restarting a service multiple times).
- **`:immediately`** — runs right after the notifying resource finishes.

```ruby
file '/etc/nginx/conf.d/webapp.conf' do
  content  '...'
  notifies :reload, 'service[nginx]', :delayed
end
```

### 3. Reliability & Security Helpers
- **`retries 3`** & **`retry_delay 5`**: Retry transient failures (e.g., network package installs).
- **`ignore_failure true`**: Continue the run even if this resource fails.
- **`sensitive true`**: Masks file contents, passwords, and diffs from log output.

---

## Where to Find Official Resources & Syntax Information

### Official Documentation Links
- **Complete List of All Built-in Resources:** [https://docs.chef.io/resources/](https://docs.chef.io/resources/)
- **Direct URL Pattern for Any Resource:** `https://docs.chef.io/resources/<resource_name>/` (e.g., `/resources/package/`, `/resources/systemd_unit/`, `/resources/firewalld/`)
- **Common Properties, Guards & Notifications:** [https://docs.chef.io/resource_common/](https://docs.chef.io/resource_common/)
- **About Recipes:** [https://docs.chef.io/recipes/](https://docs.chef.io/recipes/)
- **Recipe DSL Reference:** [https://docs.chef.io/dsl_recipe/](https://docs.chef.io/dsl_recipe/)
- **Writing Your Own Custom Resources:** [https://docs.chef.io/custom_resources/](https://docs.chef.io/custom_resources/)

### Quick Offline / CLI Ways to Check Resource Syntax
1. **Interactive Shell (`cinc-shell` / `chef-shell`):**
   Experiment with resource syntax interactively on a local machine:
   ```bash
   sudo cinc-shell -z
   ```
2. **Dry-Run Preview with `cinc-client --why-run`:**
   When running cookbooks via `cinc-client`, preview what will change without modifying the system:
   ```bash
   sudo cinc-client -z --why-run -o 'recipe[my_cookbook]'
   ```
3. **Inspect Local Gem Source (Workstation):**
   All built-in resource definitions are installed locally on your workstation under `/opt/cinc-workstation/embedded/lib/ruby/gems/*/gems/chef-*/lib/chef/resource/` (or `/opt/chef-workstation/...`), letting you inspect every property and default value offline.

---

## Why Do We Go for a Cookbook Then?

If a standalone recipe works locally with `cinc-apply`, why does almost every real project use a **Cookbook** instead?

| Limitation of a Standalone Recipe (`cinc-apply`) | How a Cookbook Solves It |
|---|---|
| **No ERB Templates or Static File Folders:** Large config files must be pasted as giant strings inside `file` resources. | Cookbooks give you `templates/` (dynamic `.erb` files via `template`) and `files/` (static assets via `cookbook_file`), including OS-specific folders (`ubuntu/`, `redhat/`). |
| **Hardcoded Variables:** Values live inside the `.rb` file itself, making `dev` vs `prod` overrides messy. | Cookbooks separate variables into `attributes/` so Roles, Environments, or `-j` JSON can override settings cleanly without touching recipe code. |
| **No Modularity or Dependencies:** Everything sits in one file; you can't share reusable code across teams. | Cookbooks support multiple modular recipes (`include_recipe`), dependencies (`depends`), `libraries/` helpers, and `resources/` custom resources. |
| **Cannot Upload to Chef / Cinc Server:** `knife cookbook upload` and automated `cinc-client` fleet pulls only work with cookbooks. | Cookbooks are versioned (`metadata.rb`), uploaded once to Chef/Cinc Server, and pulled automatically by hundreds of nodes. |
| **No Structured Testing Pipeline:** No built-in way to unit-test or spin up multi-OS integration tests. | Cookbooks integrate directly with `cookstyle` (linting), **ChefSpec** (`spec/`), and **Test Kitchen + InSpec** (`kitchen.yml`, `test/`). |

### Rule of Thumb
- **Quick one-off task or learning resource syntax on one machine?** → Write a standalone `.rb` recipe and run `cinc-apply`.
- **Repeatable infrastructure, multi-environment configs, templates, or managing multiple servers?** → Package it as a **Cookbook**.
