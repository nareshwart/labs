# Chef / Cinc Cookbook — Complete Anatomy & Deep Dive

A **Cookbook** is the fundamental unit of configuration and policy distribution in Chef/Cinc. Everything needed to install, configure, test, and document a component (like `nginx`, `postgresql`, or `users`) lives inside its cookbook directory.

Generate a new cookbook using Chef Workstation / Cinc Workstation:

```bash
chef generate cookbook cookbooks/my_webapp
```

---

## Complete Cookbook Directory Structure

```text
my_webapp/
├── metadata.rb                  # Cookbook name, version, OS support & dependencies (Required)
├── Policyfile.rb                # Modern run-list + locked dependency graph (Optional)
├── chefignore                   # Files/folders excluded from upload to Chef/Cinc Server
├── kitchen.yml                  # Test Kitchen config (drivers, platforms, test suites)
├── README.md                    # Usage, attributes & recipe documentation
├── CHANGELOG.md                 # Version-by-version release notes
├── LICENSE                      # Cookbook license (e.g., Apache-2.0)
│
├── recipes/                     # Execution scripts defining desired system state
│   ├── default.rb               # Entry-point recipe (run when only cookbook name is given)
│   ├── install.rb               # Modular recipe (e.g., recipe[my_webapp::install])
│   └── configure.rb             # Modular recipe (e.g., recipe[my_webapp::configure])
│
├── attributes/                  # Default variables & tunable parameters
│   └── default.rb               # Loaded automatically before recipes run
│
├── templates/                   # Dynamic ERB (.erb) configuration templates
│   └── nginx.conf.erb           # Rendered using node attributes via `template` resource
│
├── files/                       # Static files copied verbatim to nodes
│   └── index.html               # Deployed via `cookbook_file` resource
│
├── resources/                   # Custom Resources (reusable domain-specific building blocks)
│   └── webapp_site.rb           # Invoked in recipes just like built-in resources
│
├── libraries/                   # Plain Ruby helpers, modules & extensions
│   └── helpers.rb               # Shared utility methods callable in recipes/templates
│
├── spec/                        # ChefSpec unit tests (fast, in-memory RSpec tests)
│   ├── spec_helper.rb
│   └── unit/
│       └── recipes/
│           └── default_spec.rb
│
└── test/                        # Test Kitchen integration tests (InSpec / cinc-auditor)
    └── integration/
        └── default/
            └── default_test.rb
```

---

## Quick Reference Table

| Item | Purpose | Required? | Uploaded to Server? |
|---|---|---|---|
| `metadata.rb` | Identity, semantic version, platform support & `depends` | **Yes** | Yes |
| `recipes/` | Ruby DSL declaring resources & desired state | Yes for runnable cookbooks; optional for [library/resource cookbooks](./cookbook-without-recipes.md) | Yes |
| `attributes/` | Configurable key-value defaults for the cookbook | Optional | Yes |
| `templates/` | Dynamic `.erb` config files populated with attributes | Optional | Yes |
| `files/` | Static files copied as-is to managed nodes | Optional | Yes |
| `resources/` | Custom reusable resources (`property`, `action`) | Optional | Yes |
| `libraries/` | Pure Ruby helper functions & custom classes | Optional | Yes |
| `Policyfile.rb` | Deterministic dependency & run-list pinning | Optional | Via `chef push` |
| `chefignore` | Prevents test/git files from uploading to server | Recommended | No (controls upload) |
| `spec/` | Fast unit tests with **ChefSpec** | Recommended | Excluded via `chefignore` |
| `test/` & `kitchen.yml` | Real VM/container integration tests (**Test Kitchen + InSpec**) | Recommended | Excluded via `chefignore` |
| `README.md` / `CHANGELOG.md` | Documentation & release history | Recommended | Optional |

---

## Detailed Breakdown of Every Component

### 1. `metadata.rb` (Cookbook Manifest)
Defines **what the cookbook is**, **which versions/platforms it supports**, and **what other cookbooks it depends on**. Chef/Cinc Server uses `metadata.rb` to resolve dependencies before sending cookbooks to a node.

```ruby
name             'my_webapp'
maintainer       'Platform Team'
maintainer_email 'platform@example.com'
license          'Apache-2.0'
description      'Installs and configures my_webapp with Nginx'
version          '0.1.0'
chef_version     '>= 17.0'

supports 'ubuntu', '>= 22.04'
supports 'redhat', '>= 8.0'

# Pulls in other cookbooks automatically during resolution
depends 'logrotate', '~> 2.3'
```

> [!NOTE]
> Always bump `version` (SemVer: `MAJOR.MINOR.PATCH`) when changing a cookbook so Chef/Cinc Server and nodes track updates cleanly (and so frozen versions aren't overwritten).

---

### 2. `recipes/` (Desired State Instructions)
Recipes are Ruby DSL files that declare **resources** (`package`, `file`, `template`, `service`, `user`, `execute`) in the order they should execute.

- `recipes/default.rb` is the default entry point when a run-list specifies `recipe[my_webapp]`.
- Large cookbooks split responsibilities into focused recipes (`install.rb`, `configure.rb`, `service.rb`) and compose them with `include_recipe`:

```ruby
# recipes/default.rb
include_recipe 'my_webapp::install'
include_recipe 'my_webapp::configure'
```

```ruby
# recipes/configure.rb
template '/etc/nginx/sites-available/webapp.conf' do
  source   'webapp.conf.erb'
  mode     '0644'
  variables(
    port: node['my_webapp']['port'],
    root: node['my_webapp']['doc_root']
  )
  notifies :reload, 'service[nginx]', :delayed
end

service 'nginx' do
  action [:enable, :start]
end
```

**Key behaviors:**
- **Idempotency:** Each resource checks current state first and only makes changes if current state differs from desired state.
- **Notifications (`notifies` / `subscribes`):** Trigger actions (like reloading `nginx`) *only* when a config file actually changes.

---

### 3. `attributes/` (Configurable Parameters)
Attributes store default configuration variables (`node['cookbook']['setting']`) so recipes stay reusable across environments (`dev`, `staging`, `prod`) without editing recipe code.

```ruby
# attributes/default.rb
default['my_webapp']['port']     = 8080
default['my_webapp']['doc_root'] = '/var/www/my_webapp'

# Dynamically adapt using Ohai system facts
if platform_family?('debian')
  default['my_webapp']['nginx_user'] = 'www-data'
else
  default['my_webapp']['nginx_user'] = 'nginx'
end
```

**Common attribute precedence levels (lowest → highest):**
1. Cookbook `attributes/` (`default`)
2. Role / Environment `default_attributes`
3. Cookbook / Role / Environment `override_attributes`
4. Ohai automatic facts (`automatic` — highest precedence, read-only system facts like `node['ipaddress']`, `node['os']`)

---

### 4. `templates/` (Dynamic Configuration Files)
Templates use **ERB (Embedded Ruby)** (`*.erb`) to generate node-specific config files dynamically using `node` attributes or explicit `variables`.

```erb
# templates/webapp.conf.erb
# Managed by Chef/Cinc — do not edit manually

server {
    listen <%= @port %>;
    server_name <%= node['fqdn'] %>;
    root <%= @root %>;

    <% if node['my_webapp']['enable_gzip'] %>
    gzip on;
    <% end %>
}
```

- `<%= ... %>` evaluates Ruby and **prints** the value into the output file.
- `<% ... %>` runs Ruby control flow (`if`, `each`) **without printing**.
- **Specificity lookup:** If you organize subfolders like `templates/ubuntu-22.04/`, `templates/ubuntu/`, and `templates/default/`, Chef/Cinc automatically picks the most specific match for the target node (falling back to `templates/default/` or `templates/`).

---

### 5. `files/` (Static Files)
Holds static files (certificates, scripts, static HTML, binaries) copied **as-is** to nodes without ERB rendering using `cookbook_file`:

```ruby
cookbook_file '/var/www/my_webapp/index.html' do
  source 'index.html'
  owner  'root'
  group  'root'
  mode   '0644'
  action :create
end
```

- Supports the same platform-specificity folder lookup as `templates/` (`files/ubuntu/`, `files/default/`, or `files/`).
- **Rule of thumb:** Use `files/` for small static assets, `templates/` when variables/logic are needed, and `remote_file` (with a URL/checksum) for large binaries so you don't bloat Chef Server.

---

### 6. `resources/` (Custom Resources)
Custom resources let you package a multi-step pattern into your own clean, declarative DSL resource—instead of repeating boilerplate or legacy definitions.

```ruby
# resources/webapp_site.rb
provides :webapp_site
unified_mode true

property :site_name, String, name_property: true
property :port, Integer, default: 8080

action :create do
  directory "/var/www/#{new_resource.site_name}" do
    recursive true
    mode      '0755'
  end

  template "/etc/nginx/conf.d/#{new_resource.site_name}.conf" do
    source    'webapp.conf.erb'
    variables port: new_resource.port, root: "/var/www/#{new_resource.site_name}"
  end
end
```

Used inside any recipe cleanly as:

```ruby
webapp_site 'portal' do
  port 9000
end
```

---

### 7. `libraries/` (Ruby Helpers & Extensions)
Contains pure Ruby classes or helper modules loaded automatically before attributes/recipes compile. Great for:
- Parsing JSON/YAML or computing complex strings/ports
- Making API lookups or checking custom preconditions
- Keeping recipes clean and declarative instead of embedding raw Ruby logic

```ruby
# libraries/helpers.rb
module MyWebapp
  module Helpers
    def webapp_healthy?(port)
      system("curl -sf http://localhost:#{port}/health >/dev/null")
    end
  end
end

Chef::DSL::Universal.include(MyWebapp::Helpers)
```

---

### 8. `spec/` (ChefSpec Unit Tests)
Runs **fast, in-memory unit tests** on your workstation without creating VMs or containers. Verifies that your recipes declare the expected resources given specific Ohai platforms or attributes.

```ruby
# spec/unit/recipes/default_spec.rb
require 'spec_helper'

describe 'my_webapp::default' do
  let(:chef_run) do
    ChefSpec::SoloRunner.new(platform: 'ubuntu', version: '22.04')
                        .converge(described_recipe)
  end

  it 'installs nginx' do
    expect(chef_run).to install_package('nginx')
  end
end
```

Run locally with: `chef exec rspec`

---

### 9. `kitchen.yml` & `test/` (Test Kitchen + InSpec Integration Tests)
While ChefSpec tests *what Chef intends to do*, **Test Kitchen** spins up an actual ephemeral container/VM (Docker, Vagrant, EC2), converges the cookbook, and runs **InSpec / `cinc-auditor`** tests to verify the **real OS state**.

```yaml
# kitchen.yml
driver:
  name: docker

provisioner:
  name: chef_infra

verifier:
  name: inspec

platforms:
  - name: ubuntu-22.04

suites:
  - name: default
    run_list:
      - recipe[my_webapp::default]
```

```ruby
# test/integration/default/default_test.rb
describe package('nginx') do
  it { should be_installed }
end

describe port(8080) do
  it { should be_listening }
end
```

Run locally with: `kitchen test`

---

### 10. `Policyfile.rb` (Modern Dependency & Policy Management)
Replaces the older `Berksfile` + separate Roles/Environments workflow by locking exact cookbook revisions and defining a node group's run-list in one reproducible artifact (`Policyfile.lock.json`).

```ruby
name 'my_webapp'
default_source :supermarket
run_list 'my_webapp::default'
cookbook 'my_webapp', path: '.'
```

Workflow: `chef install` (builds lockfile) → `chef push prod` (uploads locked bundle to Chef/Cinc Server).

---

### 11. `chefignore` & Documentation Files
- **`chefignore`**: Works like `.gitignore` for `knife cookbook upload`. Prevents uploading `spec/`, `test/`, `kitchen.yml`, `.git/`, and editor temp files to Chef/Cinc Server.
- **`README.md`**: Documents supported platforms, attributes, and example usage.
- **`CHANGELOG.md`**: Tracks changes per semantic version.
- **`LICENSE`**: States usage terms for sharing/reusing the cookbook.

---

## Execution Order During a `chef-client` / `cinc-client` Run

When a node pulls a cookbook from the server, files are loaded and evaluated in this exact sequence:

```text
1. metadata.rb    ──▶ Resolve dependencies & fetch all required cookbooks
2. libraries/     ──▶ Load Ruby helper modules & extensions
3. attributes/    ──▶ Set default node attributes (using Ohai facts)
4. resources/     ──▶ Register Custom Resources
5. recipes/       ──▶ Compile phase: build the Resource Collection in order
6. templates/ &   ──▶ Converge phase: render ERB templates, copy files, and
   files/             apply resource actions idempotently
```

---

## Legacy Items You May See in Older Cookbooks

| Legacy File / Folder | Modern Replacement | Notes |
|---|---|---|
| `Berksfile` | `Policyfile.rb` | Legacy dependency manager (Berkshelf) |
| `providers/` + `resources/` (LWRP) | Unified `resources/*.rb` | Old split Lightweight Resource/Provider pattern |
| `definitions/` | `resources/*.rb` | Old macro-like resource wrappers (deprecated; lack `notifies` & proper idempotency) |
