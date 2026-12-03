# Cookbook Step-by-Step — Using `files/` and `templates/`

a simple cookbook (`nginx_site`) that serves a custom web page with Nginx using:
- **`files/` (`cookbook_file` resource):** For **static** files copied as-is (e.g., `styles.css`).
- **`templates/` (`template` resource):** For **dynamic** `.erb` files rendered using variables and node facts (e.g., `site.conf.erb`, `index.html.erb`).

---

## Step 1 — Create the Cookbook Directory Structure

```bash
mkdir -p ~/cinc-repo/cookbooks/nginx_site/{attributes,files,templates,recipes}
cd ~/cinc-repo/cookbooks/nginx_site
```

Resulting layout:

```text
cookbooks/nginx_site/
├── metadata.rb
├── attributes/
│   └── default.rb
├── files/
│   └── styles.css           # Static CSS file (copied verbatim)
├── templates/
│   ├── site.conf.erb        # Dynamic Nginx virtual host config
│   └── index.html.erb       # Dynamic HTML page showing node info
└── recipes/
    └── default.rb
```

> [!NOTE]
> You can place files directly in `files/` and `templates/`, or inside platform-specific subfolders like `files/ubuntu/`, `templates/ubuntu-22.04/`, and `templates/default/`. Chef/Cinc checks the most specific OS match first and falls back to `default/` or the root `files/` / `templates/` folder.

---

## Step 2 — Add `metadata.rb`

Create `cookbooks/nginx_site/metadata.rb`:

```ruby
name        'nginx_site'
description 'Configures an Nginx site using static files and ERB templates'
version     '0.1.0'
```

---

## Step 3 — Define Attributes in `attributes/default.rb`

Create `cookbooks/nginx_site/attributes/default.rb`:

```ruby
default['nginx_site'].tap do |site|
  site['port']        = 8080
  site['doc_root']    = '/var/www/nginx_site'
  site['site_title']  = 'Cinc Automated Site'
  site['environment'] = 'dev'
  site['enable_gzip'] = true
end
```

---

## Step 4 — Add a Static File in `files/styles.css`

Use `files/` whenever a file **does not change** between servers or environments.

Create `cookbooks/nginx_site/files/styles.css`:

```css
body {
  font-family: system-ui, -apple-system, sans-serif;
  max-width: 680px;
  margin: 48px auto;
  padding: 24px;
  background: #0f172a;
  color: #f8fafc;
}

.card {
  background: #1e293b;
  border: 1px solid #334155;
  border-radius: 10px;
  padding: 20px;
}

code {
  color: #38bdf8;
}
```

---

## Step 5 — Create Dynamic ERB Templates in `templates/`

Templates use **Embedded Ruby (`.erb`)**:
- `<%= ... %>` — evaluates Ruby and **prints** the output.
- `<% ... %>` — runs Ruby logic (`if`, `each`) **without printing**.

### 5A — Nginx Config Template (`templates/site.conf.erb`)

Create `cookbooks/nginx_site/templates/site.conf.erb`:

```erb
# Managed by Chef / Cinc — manual changes will be overwritten

server {
    listen <%= @port %>;
    server_name <%= node['fqdn'] || node['hostname'] %>;

    root <%= @doc_root %>;
    index index.html;

    <% if @enable_gzip %>
    gzip on;
    gzip_types text/plain text/css application/json;
    <% end %>

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### 5B — HTML Page Template (`templates/index.html.erb`)

Create `cookbooks/nginx_site/templates/index.html.erb`:

```erb
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title><%= @site_title %></title>
  <link rel="stylesheet" href="/styles.css" />
</head>
<body>
  <div class="card">
    <h1><%= @site_title %></h1>
    <p>Environment: <code><%= @env_name %></code></p>
    <p>Hostname: <code><%= node['hostname'] %></code></p>
    <p>IP Address: <code><%= node['ipaddress'] %></code></p>
    <p>OS: <code><%= node['platform'] %> <%= node['platform_version'] %></code></p>
  </div>
</body>
</html>
```

---

## Step 6 — Write the Recipe (`recipes/default.rb`)

Create `cookbooks/nginx_site/recipes/default.rb`:

```ruby
site = node['nginx_site']

# 1. Install nginx
package 'nginx' do
  action :install
end

# 2. Create web root directory
directory site['doc_root'] do
  owner     'root'
  group     'root'
  mode      '0755'
  recursive true
  action    :create
end

# 3. Copy static CSS file from files/styles.css
cookbook_file "#{site['doc_root']}/styles.css" do
  source 'styles.css'
  owner  'root'
  group  'root'
  mode   '0644'
  action :create
end

# 4. Render HTML page from templates/index.html.erb
template "#{site['doc_root']}/index.html" do
  source 'index.html.erb'
  owner  'root'
  group  'root'
  mode   '0644'
  variables(
    site_title: site['site_title'],
    env_name:   site['environment']
  )
  action :create
end

# 5. Render Nginx config from templates/site.conf.erb
#    Only reload nginx if this config file actually changes!
template '/etc/nginx/conf.d/nginx_site.conf' do
  source 'site.conf.erb'
  owner  'root'
  group  'root'
  mode   '0644'
  variables(
    port:        site['port'],
    doc_root:    site['doc_root'],
    enable_gzip: site['enable_gzip']
  )
  notifies :reload, 'service[nginx]', :delayed
  action   :create
end

# 6. Ensure nginx is enabled and running
service 'nginx' do
  action [:enable, :start]
end
```

> [!TIP]
> Notice `notifies :reload, 'service[nginx]', :delayed`. If `site.conf` did not change, Nginx is **not** reloaded unnecessarily; if it did change, Nginx reloads once at the end of the run.

---

## Step 7 — Validate, Run & Verify

### Validate Syntax

```bash
cd ~/cinc-repo
ruby -c cookbooks/nginx_site/attributes/default.rb
ruby -c cookbooks/nginx_site/recipes/default.rb
cookstyle cookbooks/nginx_site/
```

### Run Locally (`--local-mode`) or via Server

```bash
# Option A: Run locally without a server
cd ~/cinc-repo
sudo cinc-client --local-mode --runlist 'recipe[nginx_site]'

# Option B: Upload to Chef / Cinc Server and run on a node
knife cookbook upload nginx_site
knife node run_list add node01 'recipe[nginx_site]'
ssh devops@node01 "sudo cinc-client"
```

### Verify the Result

```bash
# Check rendered Nginx config
cat /etc/nginx/conf.d/nginx_site.conf

# Test the live HTTP response on port 8080
curl -i http://localhost:8080
curl -i http://localhost:8080/styles.css
```

---

## Quick Comparison: `file` vs `cookbook_file` vs `template`

| Resource | Source Location | Best Used For | Dynamic Variables? |
|---|---|---|---|
| `file` | Inline `content '...'` in recipe | Tiny 1–3 line files or quick notes | String interpolation only |
| `cookbook_file` | `files/` directory | Static assets (CSS, certs, scripts, configs that never vary) | No (copied verbatim) |
| `template` | `templates/*.erb` directory | Config files & HTML that adapt per node/environment | Yes (ERB + `@variables` + `node[...]`) |
