# Test Kitchen — Explanation & Step-by-Step Guide

## What Is Test Kitchen?

**Test Kitchen** (included in Chef Workstation and Cinc Workstation) is an **automated integration testing tool** for infrastructure code.

Instead of testing cookbooks directly on shared servers or production VMs, Test Kitchen automatically:
1. **Spins up** fresh, isolated test VMs or containers (using Docker, Dokken, Vagrant, AWS EC2, etc.).
2. **Applies (converges)** your cookbook inside them using Chef Zero / Cinc Client.
3. **Runs automated tests** (using **InSpec / `cinc-auditor`**) to verify packages, files, ports, and running services on the real OS.
4. **Destroys** the temporary instances when finished.

### Where Test Kitchen Fits in Testing

| Tool | What It Checks | Speed | Catches Real OS Errors? |
|---|---|---|---|
| `ruby -c` & `cookstyle` | Ruby syntax, style, deprecations | Instant | No |
| **ChefSpec** (`spec/`) | Simulates resource declarations in memory | Fast (seconds) | No |
| **Test Kitchen + InSpec** | Converges real VMs/containers & asserts OS state | Slower (seconds–minutes) | **Yes** (missing packages, bad configs, failing systemd services) |

---

## Core Concepts in `kitchen.yml`

Every cookbook's root `kitchen.yml` configures 4 pluggable layers plus your test matrix:

| Section | Purpose | Common Examples |
|---|---|---|
| **`driver`** | Creates & destroys test machines | `vagrant`, `dokken` (fast Docker), `docker`, `ec2` |
| **`transport`** | Transfers files & runs commands on the instance | `ssh`, `winrm`, `dokken` |
| **`provisioner`** | Installs/runs Chef or Cinc to converge the cookbook | `chef_infra`, `chef_zero`, `dokken` |
| **`verifier`** | Runs integration tests against the converged OS | `inspec` |
| **`platforms`** | Target OSes to test against | `ubuntu-22.04`, `rockylinux-9` |
| **`suites`** | Test scenarios (run-list + attribute overrides) | `default`, `custom_port` |

*(If you define 2 `platforms` and 2 `suites`, Test Kitchen creates a matrix of 4 isolated test instances, e.g., `default-ubuntu-2204`, `custom-port-ubuntu-2204`, etc.)*

---

## Test Kitchen Lifecycle

```mermaid
flowchart LR
    C["1. kitchen create\nProvision fresh VM / container"] --> CV["2. kitchen converge\nRun Chef / Cinc cookbook"]
    CV --> V["3. kitchen verify\nRun InSpec OS tests"]
    V --> D["4. kitchen destroy\nClean up temporary instance"]

    ALL["⚡ kitchen test\nRuns steps 1 → 4 automatically\n(destroys on pass)"]
```

---

## Step-by-Step Guide (Testing a Cookbook with Test Kitchen)

### Step 1 — Generate or Prepare a Cookbook

`chef generate cookbook` creates `kitchen.yml` and `test/integration/default/` automatically:

```bash
cd ~/cinc-repo/cookbooks
chef generate cookbook web_demo
cd web_demo
```

Key files created for Test Kitchen:

```text
web_demo/
├── kitchen.yml                               # Test Kitchen configuration
├── recipes/
│   └── default.rb                            # Cookbook recipe to test
└── test/
    └── integration/
        └── default/
            └── default_test.rb               # InSpec tests for the `default` suite
```

---

### Step 2 — Write a Sample Recipe (`recipes/default.rb`)

```ruby
# recipes/default.rb
apt_update 'daily' do
  frequency 86_400
  action    :periodic
  only_if   { platform_family?('debian') }
end

package 'nginx' do
  action :install
end

file '/var/www/html/index.html' do
  content "<h1>Tested with Test Kitchen</h1>\n"
  mode    '0644'
  action  :create
end

service 'nginx' do
  action [:enable, :start]
end
```

---

### Step 3 — Configure `kitchen.yml`

Choose **Option A** (fast containers with Docker/Dokken — ideal for laptops & CI) or **Option B** (full VMs with Vagrant + VirtualBox).

#### Option A: Fast Container Testing with `dokken` + Cinc
*(Requires Docker running on your machine.)*

```yaml
---
driver:
  name: dokken
  chef_image: cincproject/cinc
  chef_version: 18
  privileged: true                # Required so systemd can run inside the container

transport:
  name: dokken

provisioner:
  name: dokken

verifier:
  name: inspec

platforms:
  - name: ubuntu-2204
    driver:
      image: dokken/ubuntu-22.04
      pid_one_command: /bin/systemd

suites:
  - name: default
    run_list:
      - recipe[web_demo::default]
    verifier:
      inspec_tests:
        - test/integration/default
```

#### Option B: Full VM Testing with Vagrant
*(Requires Vagrant + VirtualBox/VMware installed.)*

```yaml
---
driver:
  name: vagrant

provisioner:
  name: chef_infra
  product_name: cinc
  product_version: 18

verifier:
  name: inspec

platforms:
  - name: ubuntu-22.04
    driver:
      box: bento/ubuntu-22.04

suites:
  - name: default
    run_list:
      - recipe[web_demo::default]
    verifier:
      inspec_tests:
        - test/integration/default
```

---

### Step 4 — Write InSpec Integration Tests (`test/integration/default/default_test.rb`)

InSpec tests verify the **actual state of the OS** after Chef/Cinc finishes converging:

```ruby
# test/integration/default/default_test.rb

describe package('nginx') do
  it { should be_installed }
end

describe service('nginx') do
  it { should be_enabled }
  it { should be_running }
end

describe port(80) do
  it { should be_listening }
end

describe file('/var/www/html/index.html') do
  it { should exist }
  its('content') { should match(/Tested with Test Kitchen/) }
  its('mode') { should cmp '0644' }
end
```

---

### Step 5 — Run the Test Kitchen Workflow

Run all commands from inside `~/cinc-repo/cookbooks/web_demo`:

```bash
# 1. Check the configured test instances and current status
kitchen list

# 2. Boot the ephemeral container/VM
kitchen create default-ubuntu-2204

# 3. Run the cookbook inside the test instance (repeat as you edit recipes!)
kitchen converge default-ubuntu-2204

# 4. Run your InSpec tests against the converged instance
kitchen verify default-ubuntu-2204

# 5. (Optional) SSH/shell into the instance to inspect manually
kitchen login default-ubuntu-2204

# 6. Destroy the temporary instance when done
kitchen destroy default-ubuntu-2204
```

#### Run Everything in One Shot (Ideal for CI/CD)
Once you finish iterating, run the full clean pipeline across all platforms:

```bash
kitchen test
```
`kitchen test` automatically runs `destroy` → `create` → `converge` → `verify` → `destroy` (leaving the instance alive if a step fails so you can debug with `kitchen login`).

---

## `kitchen` Command Cheat Sheet

| Command | Action |
|---|---|
| `kitchen list` | Show all platform/suite instances and their status |
| `kitchen create [instance]` | Create the VM/container without running Chef |
| `kitchen converge [instance]` | Upload cookbook and run Chef/Cinc (idempotency check: run twice!) |
| `kitchen verify [instance]` | Run InSpec tests (`test/integration/<suite>/`) |
| `kitchen login [instance]` | Open an interactive shell inside the test instance |
| `kitchen destroy [instance]` | Tear down and remove test instance |
| `kitchen test` | Full end-to-end clean test (`create` → `converge` → `verify` → `destroy`) |
| `kitchen test -c 4` | Run up to 4 platform/suite tests in parallel |
