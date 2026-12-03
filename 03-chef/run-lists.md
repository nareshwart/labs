# Chef / Cinc `run_list` — Purpose, Usage & Scenarios

## What Is a `run_list`?

A **`run_list`** is an **ordered list** of recipes and/or roles that tells `chef-client` / `cinc-client` **what to configure on a node and in what exact sequence**.

Every managed node has a `run_list` stored on Chef / Cinc Server (or passed locally via Chef Zero `-z` / JSON).

### Valid `run_list` Entry Formats

| Format | Meaning | Example |
|---|---|---|
| `recipe[COOKBOOK]` | Runs `COOKBOOK::default` | `'recipe[nginx]'` |
| `recipe[COOKBOOK::RECIPE]` | Runs a specific recipe inside a cookbook | `'recipe[app_stack::database]'` |
| `recipe[COOKBOOK::RECIPE@VERSION]` | Pins a specific cookbook version | `'recipe[nginx::default@5.1.0]'` |
| `role[ROLE]` | Expands the role's own `run_list` and applies its attributes | `'role[webserver]'` |

*(Always wrap entries in single quotes in Bash/Zsh so the shell doesn't interpret `[` and `]`.)*

---

## Why Do We Require `run_list`s?

1. **Separates Server Purpose from Cookbook Storage:**
   Your Chef / Cinc Server (or `cookbooks/` repo) may store 30 different cookbooks (`nginx`, `postgres`, `redis`, `docker`, `java`). A node's `run_list` defines *which subset* belongs on **this** server.
2. **Guarantees Strict Execution Order:**
   Infrastructure setup is order-sensitive (e.g., configure firewall & users → mount disk → install Java → start Tomcat). A `run_list` executes **strictly left to right**.
3. **Automatic Deduplication:**
   If two roles in the same `run_list` both include `recipe[base_os]`, Chef expands the list, keeps the **first occurrence**, and skips duplicates—preventing redundant work.
4. **Safe One-Off Overrides:**
   Using `-o` (`--override-runlist`), you can temporarily run a single recipe on a node without erasing its normal saved `run_list`.

---

## How `run_list` Expansion Works

Before compiling resources, `cinc-client` / `chef-client` flattens roles and recipes into a deduplicated, ordered **expanded run-list**:

```mermaid
flowchart TD
    NL["Node run_list:\n1. role[base]\n2. role[webserver]\n3. recipe[monitoring]"]
    R1["role[base] expands to:\n• recipe[base_os::users]\n• recipe[base_os::firewall]"]
    R2["role[webserver] expands to:\n• recipe[base_os::firewall] (duplicate - skipped)\n• recipe[nginx]\n• recipe[app_deploy]"]
    EXP["Final Expanded Execution Order:\n1. base_os::users\n2. base_os::firewall\n3. nginx::default\n4. app_deploy::default\n5. monitoring::default"]

    NL --> R1
    NL --> R2
    R1 --> EXP
    R2 --> EXP
```

---

## How We Use `run_list`s

### 1. Manage a Node's `run_list` on Chef / Cinc Server (`knife`)

```bash
# Append a recipe or role to the end of the node's run_list
knife node run_list add node01 'recipe[nginx]'
knife node run_list add node01 'role[webserver]'

# Insert in a specific position using --before (-b) or --after (-a)
knife node run_list add node01 'recipe[firewall]' --before 'recipe[nginx]'
knife node run_list add node01 'recipe[monitoring]' --after 'role[webserver]'

# Replace the entire run_list (overwrites previous entries)
knife node run_list set node01 'role[base],role[webserver],recipe[monitoring]'

# Remove an item from the run_list
knife node run_list remove node01 'recipe[monitoring]'

# View a node's current run_list
knife node show node01 --run-list
```

### 2. Define a `run_list` Inside a Role (`roles/webserver.json`)

```json
{
  "name": "webserver",
  "description": "Web tier servers",
  "json_class": "Chef::Role",
  "chef_type": "role",
  "run_list": [
    "recipe[base_os]",
    "recipe[nginx]"
  ],
  "env_run_lists": {
    "dev": [
      "recipe[base_os]",
      "recipe[nginx]",
      "recipe[debug_tools]"
    ],
    "prod": [
      "recipe[base_os]",
      "recipe[nginx]",
      "recipe[hardening]"
    ]
  }
}
```

### 3. Pass a `run_list` at Runtime (`cinc-client` / `chef-client`)

| Flag | Long Flag | Behavior |
|---|---|---|
| `-r` | `--runlist` | **Saves** the run-list onto the node (`nodes/<name>.json` or Server) and runs it |
| `-o` | `--override-runlist` | Runs **once** without modifying the node's saved run-list |

```bash
# Permanently set & run (local mode)
sudo cinc-client -z -r 'role[webserver]'

# Temporarily run ONLY one recipe without changing saved run_list
sudo cinc-client -o 'recipe[ssh_keys]'
```

### 4. First-Boot JSON File (`-j first-boot.json`)
Used during cloud provisioning / Packer / `knife bootstrap`:

```json
{
  "run_list": [
    "role[base]",
    "role[webserver]"
  ]
}
```

```bash
sudo cinc-client -j /etc/cinc/first-boot.json
```

---

## Real-Time Production Scenarios

### Scenario 1 — Multi-Tier Architecture (Same Repo, Different `run_list`s)
All cookbooks live in one repository, while each server group gets only the recipes it needs:
- **`web01`, `web02`:** `'role[base],recipe[app_stack::nginx]'`
- **`db01`:** `'role[base],recipe[app_stack::postgres]'`
- **`cache01`:** `'role[base],recipe[redis]'`

### Scenario 2 — Enforcing Dependency Order During Server Setup
Your app fails to start unless the `/data` volume is mounted and the `appuser` account exists first. By ordering the `run_list`:
```bash
knife node run_list set app01 'recipe[disk_setup],recipe[users],recipe[java],recipe[orders_api]'
```
every step runs in deterministic order from scratch on a fresh VM.

### Scenario 3 — Emergency Hotfix Across Nodes (`--override-runlist` / `-o`)
You just rotated an SSH key or need to urgently patch `openssl` on 20 servers *now*, without waiting for a full 10-minute cookbook converge:
```bash
sudo cinc-client -o 'recipe[security::patch_openssl]'
```
It runs only `security::patch_openssl` and leaves each node's regular `run_list` untouched.

### Scenario 4 — Environment-Specific Behavior via `env_run_lists`
Using `env_run_lists` inside a Role lets `dev` nodes automatically include `recipe[debug_tools]` while `prod` nodes include `recipe[hardening]`—all while every node simply carries `role[webserver]` in its `run_list`.

### Scenario 5 — Auto-Scaling Cloud Nodes (AWS EC2 / GCP User-Data)
When an Auto Scaling Group launches a new instance, its cloud-init script writes `/etc/cinc/first-boot.json` (`{"run_list": ["role[api_node]"]}`) and runs `cinc-client -j /etc/cinc/first-boot.json`, bringing the new instance online with zero manual steps.
