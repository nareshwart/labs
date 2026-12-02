## first cookbook

## 📦 STEP 1 — Write a Basic Cookbook

This cookbook will:

| Task | Resource Used |
|---|---|
| 📦 Install **git** | `package` |
| 📄 Create `/etc/motd_cinc` with custom content | `file` |
| 🌐 Install **nginx** | `package` |
| 🔄 Ensure **nginx** is running & enabled | `service` |

### 1A — Generate the Cookbook

```bash
cd ~/cinc-repo
mkdir -p cookbooks
chef generate cookbook cookbooks/demo_config
# Note: 'chef generate' works because cinc-workstation ships the chef-cli generator tools
```

### 1B — Write the Default Recipe

Replace the contents of `cookbooks/demo_config/recipes/default.rb`:

```ruby
# cookbooks/demo_config/recipes/default.rb
# Managed by Cinc — Chef-compatible open source IaC

# ── 1. Install git ──────────────────────────────────────────
package 'git' do
  action :install
end

# ── 2. Create a file with custom content ────────────────────
file '/etc/motd_cinc' do
  content "This node is managed by Cinc (Chef-compatible). Last run: #{Time.now}\n"
  owner   'root'
  group   'root'
  mode    '0644'
  action  :create
end

# ── 3. Install nginx ─────────────────────────────────────────
package 'nginx' do
  action :install
end

# ── 4. Ensure nginx is enabled and running ───────────────────
service 'nginx' do
  action [:enable, :start]
end
```

### 1C — Verify Cookbook Syntax

```bash
cd ~/cinc-repo

# Check Ruby syntax
ruby -c cookbooks/demo_config/recipes/default.rb
# Expected: Syntax OK

# Run Cookstyle linter
cookstyle cookbooks/demo_config/
```

---

## ☁️ STEP 2 — Upload Cookbook to Cinc Server

```bash
cd ~/cinc-repo

# Upload the cookbook
knife cookbook upload demo_config

# Confirm it's on the server
knife cookbook list
# Expected:
# demo_config   0.1.0

# Assign cookbook to Node1 and Node2 run-lists
knife node run_list add node1 'recipe[demo_config]'
knife node run_list add node2 'recipe[demo_config]'

# Confirm run-lists
knife node show node1 --run-list
knife node show node2 --run-list
```

---

## 🤖 STEP 3 — cinc-client Pull Demonstration

### 3A — Manual Pull on a Node

SSH into **Node 1** and trigger a run immediately:

```bash
ssh ubuntu@node1

# Run cinc-client manually
sudo cinc-client
```

Expected output:

```
Starting Cinc Infra Client, version 18.x.x
resolving cookbooks for run list: ["demo_config"]
Synchronizing cookbooks: demo_config (0.1.0)
Compiling cookbooks...
Converging 4 resources
Recipe: demo_config::default
  * apt_package[git] action install
    - install version 1:2.43.x of package git
  * file[/etc/motd_cinc] action create
    - create new file /etc/motd_cinc
  * apt_package[nginx] action install
    - install version 1.24.x of package nginx
  * service[nginx] action enable (up to date)
  * service[nginx] action start (up to date)
Cinc Infra Client finished, 3/4 resources updated
```

Verify the results on Node 1:

```bash
# Git installed?
git --version

# File created?
cat /etc/motd_cinc

# Nginx running?
systemctl status nginx
```

---

### 3B — Automatic Pull via Cron

Set up cinc-client to run automatically every 30 minutes on **each node**:

```bash
# Create log directory
sudo mkdir -p /var/log/cinc
sudo chmod 755 /var/log/cinc

# Add cron job
sudo crontab -e
```

Add this line:

```cron
# Run cinc-client every 30 minutes
*/30 * * * * /usr/bin/cinc-client --logfile /var/log/cinc/client.log 2>&1
```

Monitor the log in real time:

```bash
sudo tail -f /var/log/cinc/client.log
```

---

### 3C — Live Change Demo: Push Update → Watch Nodes Converge

> [!TIP]
> This is the most impactful part of the demo — make a visible change, upload, and watch nodes self-correct automatically.

**On Workstation (VM1) — bump version and update recipe:**

```bash
cd ~/cinc-repo

# Bump cookbook version to 0.2.0
sed -i "s/version '0.1.0'/version '0.2.0'/" cookbooks/demo_config/metadata.rb

# Update the MOTD message in the recipe
cat > cookbooks/demo_config/recipes/default.rb <<'EOF'
package 'git' do
  action :install
end

file '/etc/motd_cinc' do
  content "v0.2.0 deployed via Cinc! This node is fully automated — do not edit manually.\n"
  owner   'root'
  group   'root'
  mode    '0644'
  action  :create
end

package 'nginx' do
  action :install
end

service 'nginx' do
  action [:enable, :start]
end
EOF

# Upload updated cookbook
knife cookbook upload demo_config

# Confirm new version on server
knife cookbook list
# demo_config   0.2.0
```

**Trigger manually on Node 1 to show immediate convergence:**

```bash
ssh devops@node02 "sudo cinc-client"

# Verify the file updated
ssh devops@node02 "cat /etc/motd_cinc"
# v0.2.0 deployed via Cinc! This node is fully automated — do not edit manually.
```

**Show drift correction** — manually edit the file on Node 2, then run cinc-client:

```bash
# Manually corrupt the file (simulate config drift)
ssh devops@node02 "sudo bash -c 'echo WRONG > /etc/motd_cinc'"
ssh devops@node02 "cat /etc/motd_cinc"
# WRONG  ← drifted!

# Run cinc-client — it will detect and fix the drift
ssh devops@node03 "sudo cinc-client"

# File is restored to desired state
ssh devops@node03 "cat /etc/motd_cinc"
# v0.2.0 deployed via Cinc! This node is fully automated — do not edit manually.
```

---

## 📊 Cinc vs Chef Command Cheat Sheet

| Task | Cinc Command | Chef Equivalent |
|---|---|---|
| Run agent manually | `sudo cinc-client` | `sudo chef-client` |
| Dry-run (preview) | `sudo cinc-client --why-run` | `sudo chef-client --why-run` |
| List nodes | `knife node list` | same |
| Show node | `knife node show <node>` | same |
| Upload cookbook | `knife cookbook upload <name>` | same |
| List cookbooks | `knife cookbook list` | same |
| Add run-list | `knife node run_list add <node> 'recipe[name]'` | same |
| View agent log | `sudo tail -f /var/log/cinc/client.log` | `/var/log/chef/client.log` |

> [!NOTE]
> Only the **agent binary name** differs (`cinc-client` vs `chef-client`) and **log path**. All `knife` commands, cookbook DSL, resources, roles, and environments are 100% identical.

---

## 🔄 End-to-End Flow

```mermaid
flowchart TD
    A["✍️ Write / Update Recipe\non Cinc Workstation"] --> B["🔍 Lint & Syntax Check\ncookstyle + ruby -c"]
    B --> C["📤 Upload to Cinc Server\nknife cookbook upload"]
    C --> D["📋 Assign Run-list to Nodes\nknife node run_list add"]
    D --> E{"Pull Trigger"}
    E -->|Manual| F["👆 sudo cinc-client\non node"]
    E -->|Automatic| G["⏱️ Cron every 30 min\nauto-converges"]
    F --> H["✅ Node Converged\nDesired state applied"]
    G --> H
    H -->|Config drifts?| I["🔄 Next cinc-client run\nrestores desired state"]
```