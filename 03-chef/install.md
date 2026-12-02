# 🍴 Chef (Cinc) — Quick Demo Guide
### Ubuntu 24.04 LTS · Workstation + Server + 2 Managed Nodes

---

## 💡 Why Cinc Instead of Chef?

> [!IMPORTANT]
> **Progress Software (Chef's owner) now requires a paid or registered license** to download and run Chef Workstation, Chef Infra Server, and Chef Infra Client. Attempting to download without a license results in a `402 License validation failed` error.
>
> **[Cinc](https://cinc.sh)** is the solution — it is a **community-maintained, 100% open-source fork** of Chef released under the **Apache 2.0 license** with zero license restrictions.
>
> | | Cinc | Chef (official) |
> |---|---|---|
> | License | ✅ Apache 2.0 — Free forever | ⚠️ Requires paid/registered license |
> | Compatibility | ✅ 100% Chef-compatible | ✅ — |
> | Cookbooks | ✅ Same format, same DSL | ✅ — |
> | `knife` / run-lists | ✅ Identical commands | ✅ — |
> | Best for demos/labs | ✅ **Yes — no friction** | ❌ License setup required |
>
> Every cookbook, recipe, and `knife` command in this guide works identically with official Chef — only the **package names and install method** differ.

---

## 🗺️ Lab Architecture

```mermaid
flowchart LR
    WS["👨‍💻 VM1\nCinc Workstation + Cinc Server\n192.168.1.10"]
    N1["🔧 Node 1\nCinc Client\n192.168.1.11"]
    N2["🔧 Node 2\nCinc Client\n192.168.1.12"]

    WS -->|knife bootstrap| N1
    WS -->|knife bootstrap| N2
    WS -->|knife upload cookbooks| WS
    N1 -->|cinc-client pull every 30 min| WS
    N2 -->|cinc-client pull every 30 min| WS
```

| VM | Role | OS | IP (example) |
|---|---|---|---|
| VM1 | Cinc Workstation + Cinc Server | Ubuntu 24.04 LTS | 192.168.1.10 |
| VM2 | Managed Node 1 (Cinc Client) | Ubuntu 24.04 LTS | 192.168.1.11 |
| VM3 | Managed Node 2 (Cinc Client) | Ubuntu 24.04 LTS | 192.168.1.12 |

---

## 🧰 Pre-requisites (All VMs)

Run on **every VM** before starting:

```bash
# Update packages
sudo apt update && sudo apt upgrade -y

# Set hostnames — run on respective VM
# On VM1:
sudo hostnamectl set-hostname cinc-server

# On VM2:
sudo hostnamectl set-hostname node02

# On VM3:
sudo hostnamectl set-hostname node03
```

Add to `/etc/hosts` on **all three VMs** so they can resolve each other:

```bash
sudo tee -a /etc/hosts <<EOF
192.168.1.10  cinc-server
192.168.1.11  node02
192.168.1.12  node03
EOF
```

---

## 🔀 Set Up Chef Aliases (Feel Like Native Chef!)

> [!TIP]
> Cinc is 100% Chef-compatible under the hood. Run the block below **once on every VM** to alias all Cinc binaries to their familiar Chef names. After this, every command in this guide can be typed as `chef`, `chef-client`, or `chef-server-ctl` — exactly as you would with a licensed Chef install.

### On VM1 (Workstation + Server)

```bash
# Alias cinc → chef  (workstation CLI)
echo "alias chef='cinc'"                         >> ~/.bashrc

# Alias cinc-client → chef-client
echo "alias chef-client='cinc-client'"           >> ~/.bashrc

# Alias cinc-server-ctl → chef-server-ctl  (server management)
echo "alias chef-server-ctl='cinc-server-ctl'"  >> ~/.bashrc

# Apply immediately in the current shell
source ~/.bashrc
```

### On VM2 & VM3 (Managed Nodes)

```bash
# Alias cinc-client → chef-client
echo "alias chef-client='cinc-client'"  >> ~/.bashrc
source ~/.bashrc
```

### Verify the aliases work

```bash
# Should print the Cinc version — but feel free to call it Chef!
chef --version          # same as: cinc --version
chef-client --version   # same as: cinc-client --version

# On VM1 only:
sudo chef-server-ctl status   # same as: sudo cinc-server-ctl status
```

> [!NOTE]
> These are **shell aliases only** — no files are modified and Cinc is not renamed. The underlying binary is always Cinc; the aliases simply let you type the Chef names you are used to. All existing commands in this guide (which use the `cinc-*` names) continue to work unchanged alongside the aliases.

---

## 🖥️ STEP 1 — Install Cinc Server & Workstation on VM1

### 1A — Install Cinc Infra Server

```bash
# Download the latest Cinc Server .deb for Ubuntu 24.04
# Version 15.10.125 — check https://downloads.cinc.sh/files/stable/cinc-server/ for newer releases
22.04 LTS
curl -O https://downloads.cinc.sh/files/stable/cinc-server/15.10.125/ubuntu/22.04/cinc-server-core_15.10.125-1_amd64.deb

24.04 LTS
wget https://downloads.cinc.sh/files/stable/cinc-server/15.10.125/ubuntu/24.04/cinc-server-core_15.10.125-1_amd64.deb

# Install
sudo dpkg -i cinc-server-core_15.10.125-1_amd64.deb

# Initial configuration (takes ~3-5 minutes)
sudo cinc-server-ctl reconfigure

# Verify all services are running
sudo cinc-server-ctl status
```

Expected output from `status`:

```
run: bookshelf:        (pid 1234)  5s; run: log: ...
run: nginx:            (pid 1235)  5s; run: log: ...
run: oc_bifrost:       (pid 1236)  5s; run: log: ...
run: oc_erchef:        (pid 1237)  5s; run: log: ...
run: postgresql:       (pid 1238)  5s; run: log: ...
```

### 1A (Post-install) — Enable Auto-start on Reboot

> [!IMPORTANT]
> Cinc Server 15.x on Ubuntu 24.04 does **not** register a systemd unit automatically during `reconfigure`. Without this step, Cinc Server services will **not come back after a reboot**. Run this once immediately after the first successful `reconfigure`.

```bash
# Create the systemd unit file pointing to the correct Cinc paths
sudo tee /etc/systemd/system/cinc-server-runsvdir.service <<'EOF'
[Unit]
Description=Cinc Server Runit Process Supervisor
After=network.target multi-user.target

[Service]
Type=simple
ExecStart=/opt/cinc-project/embedded/bin/runsvdir -P /opt/cinc-project/service
Restart=always
KillMode=process
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF

# Reload systemd so it picks up the new unit
sudo systemctl daemon-reload

# Enable the unit to auto-start on every boot
sudo systemctl enable cinc-server-runsvdir.service

# Kill the orphan runsvdir started by reconfigure (not managed by systemd yet)
# and hand control over to systemd cleanly
RUNSVDIR_PID=$(pgrep -f "runsvdir -P /opt/cinc-project/service")
sudo kill $RUNSVDIR_PID

# Start the service under systemd management
sudo systemctl start cinc-server-runsvdir.service

# Verify systemd now owns it
sudo systemctl status cinc-server-runsvdir.service

# Confirm all Cinc sub-services are healthy
sudo cinc-server-ctl status
```

Expected `systemctl status` output:
```
● cinc-server-runsvdir.service - Cinc Server Runit Process Supervisor
     Loaded: loaded (/etc/systemd/system/cinc-server-runsvdir.service; enabled; preset: enabled)
     Active: active (running) since ...
```

> [!NOTE]
> From this point on, all Cinc Server sub-services (nginx, postgresql, oc_erchef, etc.) will start automatically on every reboot — no manual intervention needed. After a reboot, wait ~60 seconds for PostgreSQL to fully initialise, then verify with `sudo cinc-server-ctl status`.

### 1B — Create Admin User & Organisation

```bash
# Create an admin user (saves private key to admin.pem)
sudo mkdir -p /etc/cinc
sudo cinc-server-ctl user-create admin Admin User admin@example.com 'AdminPassword123!' \
  --filename /etc/cinc/admin.pem

# Create an organisation
sudo cinc-server-ctl org-create demoorg "Demo Organisation" \
  --association_user admin \
  --filename /etc/cinc/demoorg-validator.pem
```

### 1C — Install Cinc Workstation

```bash
# Install via the official Cinc Omnitruck script (auto-detects Ubuntu 24.04)
curl -L https://omnitruck.cinc.sh/install.sh | sudo bash -s -- -P cinc-workstation

# Verify installation
cinc --version
knife --version
```

### 1D — Configure Knife

```bash
# Create cinc repo and .cinc directory
mkdir -p ~/cinc-repo/.cinc
cd ~/cinc-repo

# Copy authentication keys
sudo cp /etc/cinc/admin.pem .cinc/
sudo cp /etc/cinc/demoorg-validator.pem .cinc/
sudo chown $USER:$USER .cinc/*.pem

# Write knife config
# Note: knife reads ~/.chef/knife.rb globally; we write there for reliable detection
mkdir -p ~/.chef
cat > ~/.chef/knife.rb <<'EOF'
log_level                :info
log_location             STDOUT
node_name                'admin'
client_key               '/root/cinc-repo/.cinc/admin.pem'
chef_server_url          'https://chef-server/organizations/demoorg'
cookbook_path            ['/root/cinc-repo/cookbooks']
ssl_verify_mode          :verify_none
EOF

# Fetch and trust the server's SSL certificate
knife ssl fetch

# Test connection — should return: demoorg-validator
knife client list
```

> [!NOTE]
> `ssl_verify_mode :verify_none` is used here because Cinc Server generates a **self-signed certificate** by default. In production, replace this with a proper CA-signed certificate.

---

## 🔗 STEP 2 — Bootstrap the Managed Nodes

### What is Bootstrapping in Chef?

> Bootstrapping is the process of preparing and registering a new node with the Chef Server so that it can be managed by Chef.

```
During bootstrapping, Chef typically:

Installs the Chef (or Cinc) Client on the node.
Creates the required Chef configuration files.
Registers the node with the Chef Server.
Exchanges authentication keys and certificates.
Performs the initial Chef Client run.
````

> [!IMPORTANT]
> Ensure SSH access from VM1 to VM2 and VM3 before bootstrapping. Cinc Client will be installed automatically on the nodes during bootstrap.

### Setup SSH Key Access from Workstation to Nodes

```bash
## run the below on VM1, VM2 and VM3

cd /tmp ; wget https://github.com/nareshwart/labs/raw/refs/heads/master/scripts/setupUser.sh
sudo bash /tmp/setupUser.sh
````
> ***the above script creates a user "devops" and sets a password as "today@1234"***
```bash
## switch to devops user 
sudo su - devops on VM1(chef-server)
``` 
```bash
# Generate SSH key on VM1 (skip if already exists)
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""

# Copy public key to Node1 and Node2
ssh-copy-id devops@node02
ssh-copy-id devops@node03

# Test connectivity
ssh devops@node02 "hostname"
ssh devops@node03 "hostname"
```

### Bootstrap Node 1

```bash
cd ~/cinc-repo

knife bootstrap node1 \
  --connection-user devops \
  --sudo \
  --node-name node1 \
  --run-list '' \
  -i ~/.ssh/id_rsa \
  --bootstrap-install-command "curl -L https://omnitruck.cinc.sh/install.sh | sudo bash"
```

### Bootstrap Node 2

```bash
knife bootstrap node2 \
  --connection-user devops \
  --sudo \
  --node-name node2 \
  --run-list '' \
  -i ~/.ssh/id_rsa \
  --bootstrap-install-command "curl -L https://omnitruck.cinc.sh/install.sh | sudo bash"
```

### Verify Nodes Are Registered

```bash
knife node list
# Expected output:
# node1
# node2

# Inspect a node
knife node show node1
```
