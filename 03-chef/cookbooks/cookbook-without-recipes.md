# Cookbooks Without Recipes (Library & Resource Cookbooks)

## What Is a Cookbook Without Recipes?

Technically, **`metadata.rb`** is the **only** strictly mandatory file in a Chef / Cinc cookbook. A cookbook that intentionally omits the `recipes/` directory is called a **Library Cookbook** or **Resource Cookbook**.

Instead of doing work on a node by itself, a recipe-less cookbook acts like a **shared software library**: it provides reusable **Custom Resources (`resources/`)**, **Ruby Helpers (`libraries/`)**, **Shared Attributes (`attributes/`)**, or **Shared Files/Templates** that *other* cookbooks import and use.

```text
company_helpers/             <-- No recipes/ directory!
├── metadata.rb              <-- Required identity & version
├── attributes/
│   └── default.rb           <-- Optional shared defaults
├── files/
│   └── corp-ca.crt          <-- Optional shared static assets
├── libraries/
│   └── helpers.rb           <-- Reusable Ruby methods
└── resources/
    └── app_banner.rb        <-- Reusable Custom Resources
```

---

## How Do We Use It?

### The Golden Rule
- **You CANNOT** add a recipe-less cookbook directly to a node's `run_list` (`recipe[company_helpers]`) or call `include_recipe 'company_helpers'` — Chef/Cinc will fail with `Chef::Exceptions::RecipeNotFound` because `recipes/default.rb` does not exist.
- **You DO** declare it as a dependency inside a **consumer cookbook's `metadata.rb`** using `depends`.

```mermaid
flowchart LR
    L["📚 Library Cookbook (company_helpers)\nNo recipes/ — only resources/, libraries/, files/"]
    C["📦 Consumer Cookbook (orders_api)\nmetadata.rb: depends 'company_helpers'\nrecipes/default.rb uses custom resources & helpers"]
    S["🖥️ Chef / Cinc Server\nResolves dependency & ships both cookbooks"]
    N["🔧 Managed Node (cinc-client)\nLoads helpers/resources, then runs orders_api::default"]

    C -- "depends 'company_helpers'" --> L
    C --> S
    L --> S
    S -- "pull both cookbooks" --> N
```

When `cinc-client` runs `recipe[orders_api]`, Chef automatically:
1. Reads `orders_api/metadata.rb` and sees `depends 'company_helpers'`.
2. Downloads **both** `orders_api` and `company_helpers`.
3. Loads `company_helpers`'s `libraries/`, `attributes/`, and `resources/` **before** executing `orders_api::default`.

---

## Real-Time Production Scenarios

### Scenario 1 — Platform Custom Resource Cookbook (Most Common)
- **Problem:** A company has 20 microservice cookbooks (`orders`, `payments`, `auth`, etc.). Every team copy-pastes the same 50 lines of recipe code to create a service user, directory layout, systemd unit, and logrotate rule.
- **Solution:** The Platform team maintains a **recipe-less** cookbook (`company_service`) containing only `resources/systemd_app.rb`.
- **Usage in any app cookbook:**
  ```ruby
  # In payments_api/metadata.rb
  depends 'company_service', '~> 1.2'

  # In payments_api/recipes/default.rb
  company_service_systemd_app 'payments' do
    port 8080
    user 'payments'
  end
  ```
- **Why no recipes?** `company_service` shouldn't install anything on its own—each app cookbook decides *when* and *with what parameters* to call the resource.

---

### Scenario 2 — Shared Ruby Helpers & Secrets Lookup (`libraries/`)
- **Problem:** Multiple cookbooks need to fetch secrets from HashiCorp Vault / AWS Secrets Manager, parse JSON configs, or enforce standard naming conventions.
- **Solution:** Create a recipe-less `cloud_helpers` cookbook containing only `libraries/secrets.rb`.
- **Usage in any cookbook:**
  ```ruby
  # In orders_api/metadata.rb
  depends 'cloud_helpers', '~> 2.0'

  # In orders_api/recipes/default.rb
  db_pass = fetch_vault_secret('secret/data/orders/db', 'password')
  ```
- **Benefit:** Secrets-lookup logic lives in one tested place instead of being duplicated across dozens of cookbooks.

---

### Scenario 3 — Central CA Certificates & Shared Templates (`files/` & `templates/`)
- **Problem:** Every internal server needs the same corporate Root CA certificate or standardized Nginx security-headers snippet, without duplicating those files into every team's repo.
- **Solution:** Put the static certs in `corp_assets/files/corp-root-ca.crt` (or shared partials in `corp_assets/templates/`), with **no recipes**.
- **Usage in another cookbook** (using the `cookbook` property on `cookbook_file` / `template`):
  ```ruby
  # In web_app/metadata.rb
  depends 'corp_assets'

  # In web_app/recipes/default.rb
  cookbook_file '/usr/local/share/ca-certificates/corp-root-ca.crt' do
    source   'corp-root-ca.crt'
    cookbook 'corp_assets'   # <-- Pulls the file from corp_assets instead of web_app!
    mode     '0644'
  end
  ```

---

## Step-by-Step Mini Example

Let's build a recipe-less library cookbook (`company_helpers`) and consume it from `orders_api`.

### Part A — Create the Recipe-less Library Cookbook (`company_helpers`)

```bash
mkdir -p ~/cinc-repo/cookbooks/company_helpers/{libraries,resources}
```

1. **`cookbooks/company_helpers/metadata.rb`:**
```ruby
name        'company_helpers'
description 'Shared custom resources and Ruby helpers (no recipes)'
version     '0.1.0'
```

2. **`cookbooks/company_helpers/libraries/format_helper.rb`:**
```ruby
module CompanyHelpers
  module Format
    def banner_header(service_name)
      "=== Managed Service: #{service_name.upcase} ==="
    end
  end
end

Chef::DSL::Universal.include(CompanyHelpers::Format)
```

3. **`cookbooks/company_helpers/resources/app_marker.rb`:**
```ruby
provides :company_app_marker
unified_mode true

property :app_name, String, name_property: true
property :path,     String, required: true

action :create do
  file new_resource.path do
    content "#{banner_header(new_resource.app_name)}\nHost: #{node['hostname']}\n"
    mode    '0644'
    action  :create
  end
end
```

Notice: **`company_helpers` has zero files in `recipes/`** (the `recipes/` directory doesn't even exist).

---

### Part B — Create a Consumer Cookbook (`orders_api`)

```bash
mkdir -p ~/cinc-repo/cookbooks/orders_api/recipes
```

1. **`cookbooks/orders_api/metadata.rb`:**
```ruby
name        'orders_api'
description 'Uses company_helpers custom resource and library'
version     '0.1.0'

depends 'company_helpers', '~> 0.1'
```

2. **`cookbooks/orders_api/recipes/default.rb`:**
```ruby
# Uses the custom resource and Ruby helper from company_helpers
company_app_marker 'orders_api' do
  path '/tmp/orders_api_marker.txt'
end
```

---

### Part C — Run and Verify

```bash
cd ~/cinc-repo

# Test locally with cinc-client
sudo cinc-client --local-mode --runlist 'recipe[orders_api]'

# Verify the output
cat /tmp/orders_api_marker.txt
```

Expected output:

```text
=== Managed Service: ORDERS_API ===
Host: node01
```

If using a Chef / Cinc Server, upload **both** cookbooks so the server can satisfy the dependency:

```bash
knife cookbook upload company_helpers
knife cookbook upload orders_api
```

---

## Common Pitfalls & Best Practices

| Mistake | What Happens | Fix |
|---|---|---|
| Putting `recipe[company_helpers]` in a node `run_list` | Fails with `RecipeNotFound` | Put `orders_api` in `run_list` and use `depends 'company_helpers'` |
| Forgetting `depends 'company_helpers'` in `metadata.rb` | Fails with `NoMethodError` / unknown resource | Always declare dependencies in the consumer's `metadata.rb` |
| Mixing recipes into a library cookbook | Causes accidental side effects when depended on | Keep shared resources/helpers strictly recipe-less |
| Not pinning versions (`depends 'x', '~> 1.0'`) | Breaking library updates hit all teams at once | Use SemVer constraints (`~> 1.0`) so teams upgrade safely |
