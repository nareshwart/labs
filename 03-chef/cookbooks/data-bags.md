# Chef / Cinc Data Bags — Complete Guide & Quick Demo

## What Are Data Bags?

A **Data Bag** is a **global key-value JSON store** in Chef / Cinc (stored on Chef/Cinc Server or under `data_bags/` in Local Mode `-z`). Unlike cookbook attributes—which are tied to specific cookbooks, roles, or environments—Data Bags are **global** and can be read or searched by **any** cookbook on **any** node.

A Data Bag has two levels:
- **Data Bag** → A named collection/folder (e.g., `users`, `secrets`, `app_configs`).
- **Data Bag Item** → An individual JSON document inside that bag (e.g., `alice.json`, `db_prod.json`). Every item **must** include an `"id"` field.

```mermaid
flowchart LR
    subgraph DB["Data Bags (Global JSON Store)"]
        U["📁 users/\n• alice.json (id: alice)\n• bob.json (id: bob)"]
        S["🔒 secrets/\n• db_prod.json (encrypted)"]
    end

    N1["🖥️ web01\n(reads users & secrets)"]
    N2["🖥️ app01\n(reads users & secrets)"]
    N3["🖥️ db01\n(reads users & secrets)"]

    DB --> N1
    DB --> N2
    DB --> N3
```

---

## Why Do We Need Data Bags?

| Need | Why Attributes / Roles Aren't Enough | How Data Bags Help |
|---|---|---|
| **Global shared data** | Cookbook attributes are scoped to cookbooks/roles/nodes | Any recipe on any node can call `data_bag_item('bag', 'item')` |
| **Dynamic lists (e.g., 50 users)** | Hardcoding 50 `user` blocks in a recipe forces code edits & version bumps | Add/remove a JSON file in `data_bags/users/`; the recipe loops over them automatically |
| **Encrypting secrets** | Attributes, roles, and environments are stored in plain text | **Encrypted Data Bags** encrypt values with a shared secret key before uploading to Server / Git |
| **Queryable (`search`)** | Static files aren't indexed for queries | Search items with `search(:users, 'role:admin')` |

---

## Quick Demo — Part A: Unencrypted Data Bag (`users`)

In this demo, a recipe reads every JSON file from `data_bags/users/` and creates the corresponding Linux users automatically.

### Step 1 — Create the Directory Structure
```bash
mkdir -p ~/cinc-repo/data_bags/users
mkdir -p ~/cinc-repo/cookbooks/team_users/recipes
cd ~/cinc-repo
```

### Step 2 — Create Data Bag Items (`data_bags/users/`)

**`data_bags/users/alice.json`:**
```json
{
  "id": "alice",
  "comment": "Alice - DevOps Lead",
  "shell": "/bin/bash",
  "action": "create"
}
```

**`data_bags/users/bob.json`:**
```json
{
  "id": "bob",
  "comment": "Bob - Backend Engineer",
  "shell": "/bin/bash",
  "action": "create"
}
```

### Step 3 — Write a Recipe That Consumes the Data Bag

**`cookbooks/team_users/metadata.rb`:**
```ruby
name    'team_users'
version '0.1.0'
```

**`cookbooks/team_users/recipes/default.rb`:**
```ruby
# `data_bag('users')` returns an array of all item IDs: ['alice', 'bob']
data_bag('users').each do |user_id|
  u = data_bag_item('users', user_id)

  user u['id'] do
    comment     u['comment']
    shell       u['shell'] || '/bin/bash'
    manage_home true
    action      u['action'].to_sym
  end
end
```

### Step 4 — Run the Demo

#### Option A: Run Locally with Chef Zero (`-z`)
```bash
cd ~/cinc-repo
sudo cinc-client -z -c /dev/null -o 'recipe[team_users]'
```

#### Option B: Upload & Run via Chef / Cinc Server (`knife`)
```bash
cd ~/cinc-repo

# 1. Create the empty data bag on the server
knife data bag create users

# 2. Upload each JSON item
knife data bag from file users data_bags/users/alice.json
knife data bag from file users data_bags/users/bob.json

# 3. Upload cookbook and assign to node
knife cookbook upload team_users
knife node run_list add node01 'recipe[team_users]'

# 4. Converge on the node
ssh devops@node01 "sudo cinc-client"
```

### Step 5 — Verify
```bash
id alice
id bob
```

*(Now, if a new teammate `charlie` joins, you only add `charlie.json` and upload it with `knife data bag from file` — zero changes to the `team_users` cookbook!)*

---

## Quick Demo — Part B: Encrypted Data Bags (For Passwords & API Keys)

Never store plain-text passwords in unencrypted JSON. Encrypted Data Bags encrypt item values (while keeping `"id"` unencrypted) using a shared secret key.

### Step 1 — Generate a Shared Secret Key
```bash
openssl rand -base64 512 | tr -d '\r\n' > ~/cinc-repo/data_bag_key
chmod 600 ~/cinc-repo/data_bag_key
```
*(Distribute `data_bag_key` securely to `/etc/cinc/encrypted_data_bag_secret` on authorized nodes — never commit the key itself to Git!)*

### Step 2 — Create & Encrypt the Item (`knife`)
Create a plain JSON file `db_prod.json`:
```json
{
  "id": "db_prod",
  "username": "app_user",
  "password": "SuperSecretPassword123!"
}
```

Create the bag and upload the **encrypted** item to Chef/Cinc Server:
```bash
knife data bag create secrets
knife data bag from file secrets db_prod.json --secret-file ~/cinc-repo/data_bag_key
```

If you inspect it on the server (`knife data bag show secrets db_prod`), the values appear encrypted (`cipher: aes-256-cbc`). Only nodes holding `data_bag_key` can decrypt them!

### Step 3 — Read & Decrypt in a Recipe (`sensitive true`)
In Chef 13+, `data_bag_item` **automatically decrypts** the item if the node has `/etc/cinc/encrypted_data_bag_secret` (or `encrypted_data_bag_secret` configured in `client.rb`):

```ruby
db = data_bag_item('secrets', 'db_prod')

file '/opt/app/.db_env' do
  content   "DB_USER=#{db['username']}\nDB_PASS=#{db['password']}\n"
  mode      '0600'
  sensitive true   # Hides password diffs from Chef/Cinc console & logs!
end
```

> [!TIP]
> For large enterprises needing automatic key rotation or per-node access control without distributing one shared secret file, teams often pair Chef/Cinc with **HashiCorp Vault**, **AWS Secrets Manager**, or **Chef Vault**.

---

## `knife data bag` Command Cheat Sheet

| Task | Command |
|---|---|
| Create a data bag | `knife data bag create <bag_name>` |
| List all data bags | `knife data bag list` |
| Upload item from JSON file | `knife data bag from file <bag> <file.json>` |
| Upload **encrypted** item | `knife data bag from file <bag> <file.json> --secret-file <key>` |
| Show items in a bag | `knife data bag show <bag>` |
| View item (decrypted locally) | `knife data bag show <bag> <item> --secret-file <key>` |
| Edit item interactively | `knife data bag edit <bag> <item>` |
| Delete an item / bag | `knife data bag delete <bag> [<item>]` |
