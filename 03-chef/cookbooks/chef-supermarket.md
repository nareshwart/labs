# Chef Supermarket — Step-by-Step Guide & Demo

## What Is Chef Supermarket?

**Chef Supermarket** ([https://supermarket.chef.io](https://supermarket.chef.io)) is the official community repository for sharing and reusing open-source Chef / Cinc cookbooks — similar to **Docker Hub** for containers or **Ansible Galaxy** for Ansible roles.

- **Public Supermarket:** Hosted at `https://supermarket.chef.io` with thousands of cookbooks (`nginx`, `postgresql`, `docker`, `logrotate`, `java`, etc.).
- **Private Supermarket:** Organizations can also host an internal Supermarket inside their own network for private company cookbooks.
- **No account needed to download:** Searching, downloading, and resolving cookbooks with Cinc or Chef Workstation is completely free and requires no login.

---

## Method 1 — Quick Search & Download (`knife supermarket`)

Great for exploring or grabbing a single standalone cookbook quickly.

### Step 1 — Search Supermarket
```bash
knife supermarket search logrotate
```

### Step 2 — Inspect Cookbook Details & Versions
```bash
knife supermarket show logrotate
```

### Step 3 — Download & Extract into `cookbooks/`
```bash
mkdir -p ~/cinc-repo/cookbooks
cd ~/cinc-repo/cookbooks

# Downloads a .tar.gz archive (or pass a specific version: `knife supermarket download logrotate 2.3.0`)
knife supermarket download logrotate

# Extract and remove the tarball
tar -xzf logrotate-*.tar.gz
rm -f logrotate-*.tar.gz

ls -la logrotate/
```

### Step 4 — Test or Upload
```bash
cd ~/cinc-repo

# Option A: Run locally with Chef Zero (-z)
sudo cinc-client -z -c /dev/null -o 'recipe[logrotate]'

# Option B: Upload to Chef / Cinc Server
knife cookbook upload logrotate
```

> [!WARNING]
> **`knife supermarket download` limitation:** It downloads **only** the single cookbook you named. If that cookbook lists other cookbooks under `depends` in its `metadata.rb`, you must download those dependencies too—or use **Method 2 (`Policyfile.rb`)**, which resolves every dependency automatically.

---

## Method 2 — Recommended Way: `Policyfile.rb` (Auto-Resolves Dependencies)

In real projects, **Policyfiles** (`Policyfile.rb`) are the standard way to pull cookbooks from Supermarket because they automatically resolve all dependencies and lock exact versions into `Policyfile.lock.json`.

### Step 1 — Create a Working Directory & `Policyfile.rb`
```bash
mkdir -p ~/supermarket-demo
cd ~/supermarket-demo
```

Create `Policyfile.rb`:

```ruby
# Policyfile.rb
name 'supermarket_demo'

# Pull cookbooks automatically from https://supermarket.chef.io
default_source :supermarket

# Run-list to execute
run_list 'logrotate::default'
```

### Step 2 — Resolve & Lock Cookbooks (`chef install`)
```bash
chef install Policyfile.rb
```

What this does:
1. Connects to `https://supermarket.chef.io`.
2. Downloads `logrotate` **and** any cookbooks it depends on into your local cache (`~/.cinc/cache` or `~/.chef/cache`).
3. Generates **`Policyfile.lock.json`** with exact versions and content hashes so every future run is 100% reproducible.

### Step 3 — Run Locally (`chef export` + `cinc-client -z`) OR Push to Server

#### Option A: Run Locally Without a Server
`chef export` packages the locked policy and all resolved cookbooks into a self-contained directory:

```bash
# Export a Chef Zero-ready bundle
chef export Policyfile.lock.json /tmp/supermarket_bundle

# Run cinc-client in local mode using the exported bundle's config
cd /tmp/supermarket_bundle
sudo cinc-client -z
```

*(You can also run `chef export Policyfile.lock.json /tmp/bundle.tgz --archive` to create a single tarball to copy onto any offline/managed node.)*

#### Option B: Push to Chef / Cinc Server (`chef push`)
```bash
# Uploads the policy & all locked cookbooks to the 'dev' policy group on your Server
chef push dev Policyfile.rb
```

---

## Method 3 — Using a Supermarket Cookbook Inside Your Own Cookbook

Most often, you don't run a community cookbook directly—you use its resources/recipes inside **your own** cookbook.

### Step 1 — Declare `depends` in Your Cookbook's `metadata.rb`
```ruby
# cookbooks/my_app/metadata.rb
name        'my_app'
version     '0.1.0'

# Pulls the `logrotate` cookbook from Supermarket
depends 'logrotate', '~> 2.3'
```

### Step 2 — Use Its Resource or Recipe in `recipes/default.rb`
```ruby
# cookbooks/my_app/recipes/default.rb
logrotate_app 'my_app_logs' do
  path      '/var/log/my_app/*.log'
  frequency 'daily'
  rotate    7
  create    '0644 root root'
end
```

### Step 3 — Resolve Both Together in `Policyfile.rb`
```ruby
# Policyfile.rb inside my_app/
name 'my_app'
default_source :supermarket

run_list 'my_app::default'

# Load my_app from the current folder; pull `logrotate` from Supermarket
cookbook 'my_app', path: '.'
```

Then run:

```bash
chef install Policyfile.rb
chef export Policyfile.lock.json /tmp/my_app_bundle
cd /tmp/my_app_bundle && sudo cinc-client -z
```

---

## Private Supermarket & Useful Commands

### Pointing to a Private Company Supermarket
- **In `Policyfile.rb`:**
  ```ruby
  default_source :supermarket, 'https://supermarket.internal.company.com'
  ```
- **With `knife` (`-m` / `--supermarket-site`):**
  ```bash
  knife supermarket search my_internal_cb -m https://supermarket.internal.company.com
  ```

### Quick Command Cheat Sheet

| Task | Command |
|---|---|
| Search Supermarket | `knife supermarket search <name>` |
| View cookbook details | `knife supermarket show <name>` |
| Download cookbook tarball | `knife supermarket download <name>` |
| Resolve & lock Policyfile | `chef install Policyfile.rb` |
| Update locked versions | `chef update Policyfile.rb` |
| Export for local `-z` run | `chef export Policyfile.lock.json <dir>` |
| Push policy to Chef/Cinc Server | `chef push <policy_group> Policyfile.rb` |

---

## Best Practices
- **Pin versions (`~> 2.3`):** Never depend on unpinned community cookbooks in production — a major upstream update could break your nodes.
- **Review before running:** Always inspect downloaded community cookbooks and test them with `cinc-client -z` or Test Kitchen before pushing to production.
- **Keep `Policyfile.lock.json` in Git:** Committing the lockfile guarantees `dev`, `staging`, and `prod` run the exact same cookbook bits.
