# Chef Zero (Local Mode) — Complete Guide

## What Is Chef Zero?

**Chef Zero** is a lightweight, **in-memory Chef / Cinc Infra Server** built directly into `chef-client` / `cinc-client` and `knife`.

When you run `cinc-client --local-mode` (or shorthand `-z`), you don't need an external Chef Server, PostgreSQL database, organization, or `.pem` keys. Instead, Chef Zero:
1. Starts an **in-memory HTTP server** locally (listening on `127.0.0.1`, scanning ports `8889–9999`).
2. Reads your local `chef-repo` / `cinc-repo` (`cookbooks/`, `roles/`, `environments/`, `data_bags/`, `nodes/`).
3. Converges the machine using the **exact same Chef Server API** (including Search, Data Bags, Environments, and Roles).
4. Saves updated node metadata locally as JSON under `nodes/<node_name>.json` and shuts down cleanly.

```mermaid
flowchart LR
    subgraph Normal["Standard Client-Server Mode"]
        R1["Git / Workstation"] -->|knife upload| S1["Chef / Cinc Server\n(Orgs, Users, Keys, DB)"]
        S1 -->|HTTPS pull| N1["Managed Nodes\n(cinc-client)"]
    end

    subgraph Zero["Chef Zero / Local Mode (-z)"]
        R2["Local Repo on Disk\n(cookbooks, roles, data_bags, nodes)"] <-->|In-Memory API| Z["Chef Zero\n(127.0.0.1:8889)"]
        Z <-->|Converge| N2["cinc-client -z\n(Same Machine)"]
    end
```

---

## Chef Zero vs. Other Execution Modes

| Feature | `cinc-apply` | `cinc-solo` (Legacy) | **Chef Zero (`cinc-client -z`)** | Chef / Cinc Server |
|---|---|---|---|---|
| **External Server Needed?** | No | No | **No** | Yes |
| **Users / Orgs / `.pem` Keys?** | No | No | **No** | Yes |
| **Supports Cookbooks?** | No (single `.rb` only) | Yes | **Yes** | Yes |
| **Roles, Environments & Data Bags?** | No | Limited | **Yes (full API)** | Yes |
| **Supports `search()`?** | No | No | **Yes** (from local `nodes/*.json`) | Yes (fleet-wide) |
| **Best For** | Quick 1-file tests | Legacy standalone scripts | **Image builds, CI, local dev, Git-pull fleets** | Centralized multi-node fleets |

---

## How to Use Chef Zero

### Method 1 — Run Cookbooks Locally with `cinc-client -z`

Assume you have a local repo directory `~/cinc-repo`:

```text
~/cinc-repo/
├── cookbooks/
│   └── web_app/
├── roles/
│   └── webserver.json
├── environments/
│   └── prod.json
├── data_bags/
│   └── secrets/
│       └── api_keys.json
└── nodes/                  # Chef Zero writes node state JSON here automatically
```

Run from inside `~/cinc-repo`:

```bash
cd ~/cinc-repo

# 1. Run a single cookbook recipe locally
sudo cinc-client -z -o 'recipe[web_app]'

# 2. Preview changes first (dry-run)
sudo cinc-client -z --why-run -o 'recipe[web_app]'

# 3. Run with a role, environment, and custom JSON attributes
sudo cinc-client -z -E prod -j custom-attrs.json -o 'role[webserver]'

# 4. Run on a custom Chef Zero port (useful if 8889 is busy)
sudo cinc-client -z --chef-zero-port 9001 -o 'recipe[web_app]'
```

> [!TIP]
> **`-o` (`--override-runlist`) vs `-r` (`--runlist`):**
> - `-o` runs the specified run-list **once** without permanently overwriting the saved run-list in `nodes/<hostname>.json`.
> - `-r` saves the run-list into `nodes/<hostname>.json`.

#### Optional: Enable Local Mode Permanently in `client.rb`
If a machine always runs serverless via Chef Zero, set it in `/etc/cinc/client.rb` (or `~/.chef/config.rb`):

```ruby
local_mode true
chef_repo_path '/opt/cinc-repo'
chef_zero.port 8889
```

Then you only need to run:

```bash
sudo cinc-client
```

---

### Method 2 — Persistent Local Server with `knife serve`

`knife serve` starts Chef Zero in the foreground against your local repo so you can run `knife` commands against it just like a real Chef Server:

```bash
# Terminal 1: Start local Chef Zero server
cd ~/cinc-repo
knife serve
# Listening on http://127.0.0.1:8889

# Terminal 2: Query it using knife (pointing to local server)
knife node list -s http://127.0.0.1:8889
knife search node "role:webserver" -s http://127.0.0.1:8889
knife data bag show secrets api_keys -s http://127.0.0.1:8889
```

---

## Where to Use Chef Zero (and Where Not To)

### Best Places to Use Chef Zero
- **Local Development & Testing:** Validate full cookbooks, roles, environments, and encrypted data bags on a test VM before uploading to Chef Server.
- **Image Baking (Packer / Docker):** Provision golden AMIs, Azure images, or containers without standing up or registering nodes with a live Chef Server.
- **CI/CD & Test Kitchen:** Test Kitchen defaults to `provisioner: chef_zero` (or `chef_infra` local mode) to converge ephemeral containers/VMs cleanly.
- **Masterless / Git-Pull Deployments:** Small-to-medium fleets where nodes pull a Git repo and converge locally without maintaining a central server.
- **Air-Gapped / Offline Environments:** Bastion hosts, edge nodes, or restricted labs without network access to a central Chef Server.

### When to Use a Full Chef / Cinc Infra Server Instead
- You manage **hundreds/thousands of nodes** and need live cross-node `search()` (e.g., load balancers automatically discovering newly spun-up app servers).
- You need **centralized audit logs, RBAC permissions, and node health reporting** in one place.
- You want **one-click central run-list/cookbook updates** without deploying a Git-sync agent to every machine.

---

## Real-Time Production Scenarios

### Scenario 1 — Baking Golden AMIs with Packer (Most Popular Cloud Pattern)
- **Problem:** Your CI pipeline builds fresh AWS AMIs / GCP images every week using HashiCorp Packer. Registering temporary build VMs to your production Chef Server leaves behind dead/stale node records and requires validator keys inside CI.
- **How Chef Zero solves it:** Packer uploads `cinc-repo/` to `/tmp/cinc-repo` on the temporary build VM, runs:
  ```bash
  sudo cinc-client -z -o 'role[base_ami],recipe[hardening]'
  ```
  then cleans up `/tmp/cinc-repo` and snapshots the AMI. **Zero stale nodes on Chef Server, zero `.pem` keys needed.**

---

### Scenario 2 — "Masterless" Git-Pull Architecture (Zero Server Overhead)
- **Problem:** A team wants Chef/Cinc's idempotent cookbooks, roles, and encrypted data bags across 25 servers, without paying for or maintaining a dedicated Chef Infra Server VM.
- **How Chef Zero solves it:** Each server runs a cron job or systemd timer every 30 minutes:
  ```bash
  cd /opt/infra-repo && git pull --ff-only origin main
  sudo cinc-client -z -c /opt/infra-repo/client.rb -j /etc/cinc/node-role.json
  ```
  Git acts as the single source of truth, and Chef Zero executes all cookbooks locally on every server.

---

### Scenario 3 — Testing `search()` and Data Bags Locally Before Production
- **Problem:** Your load-balancer recipe uses `search(:node, 'role:app')` to discover backend IPs and pulls TLS certs from an encrypted Data Bag. Testing this against the live production Chef Server risks breaking production or requires mocking nodes manually.
- **How Chef Zero solves it:** Drop sample node JSON files (`nodes/app01.json`, `nodes/app02.json`) and test data bags (`data_bags/certs/tls.json`) into your local `cinc-repo/`, then run `sudo cinc-client -z -o 'recipe[lb_proxy]'`. Chef Zero's search index returns `app01` and `app02` just like a real Chef Server!

---

### Scenario 4 — Ephemeral Test Kitchen Verification
- **Problem:** Developers need to verify a cookbook across both Ubuntu 22.04 and Rocky Linux 9 locally before opening a pull request.
- **How Chef Zero solves it:** Inside `kitchen.yml`, Test Kitchen automatically spins up Docker/Vagrant instances and runs **Chef Zero** inside each container — giving full cookbook dependency resolution without touching any external server.
