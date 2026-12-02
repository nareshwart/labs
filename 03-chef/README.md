# Chef Overview & Components

## What is Chef?

**Chef** (Progress Chef Infra) is an open-source **configuration management** and **Infrastructure as Code (IaC)** tool used to automate how servers and infrastructure are configured, deployed, and maintained.

Key characteristics:
- **Ruby-based DSL:** Configurations are written as code using a Ruby-based Domain-Specific Language.
- **Agent-based (Pull Model):** Target machines run the Chef Infra Client, which periodically pulls configuration updates from the Chef Infra Server.
- **Idempotent:** Applying the same configuration multiple times produces the same desired system state without unintended side effects.
- **Cross-platform:** Supports Linux, Windows, macOS, on-premises VMs, and cloud environments.

---

## Chef Architecture

Chef follows a three-tier **client-server (pull-based)** architecture:

![Chef Three-Tier Architecture](./chef-architecture.svg)

### How a `chef-client` Run Works

```mermaid
sequenceDiagram
    autonumber
    participant C as chef-client (Managed Node)
    participant O as Ohai (System Profiler)
    participant S as Chef Infra Server
    participant R as System Resources (pkg / svc / file)

    C->>S: Authenticate via RSA key pair
    C->>O: Gather system attributes (OS, IP, CPU, RAM)
    O-->>C: Return node facts
    C->>S: Fetch node object & expand run-list
    S-->>C: Return cookbooks, roles, attributes & data bags
    Note over C: Compile phase: build Resource Collection from recipes
    C->>R: Converge phase: apply changes only if state differs (idempotent)
    R-->>C: Execution results
    C-->>S: Save updated node state & run report
```

<details>
<summary>Text &amp; Architecture Mermaid Diagram (for terminal / GitHub)</summary>

```text
+------------------------+
|    Chef Supermarket    |  (Community Cookbooks)
+-----------+------------+
            | pull
            v
+------------------------+     2. knife bootstrap (SSH / WinRM)     +------------------------+
|    Chef Workstation    +----------------------------------------->|     Managed Nodes      |
|   (Author & Test)      |                                          |  (Linux / Win / Cloud) |
|                        |      +----------------------------+      |                        |
|  - chef-repo           |      |     Chef Infra Server      |      |  - chef-client (Agent) |
|    * Cookbooks/Recipes |  1.  |       (Central Hub)        |  3.  |  - Ohai (System Facts) |
|    * Roles & Env       +----->|                            |<---->|  - Resources:          |
|    * Data Bags         |upload|  - Cookbooks & Policies    |pull/ |    package, service,   |
|  - Kitchen / Cookstyle |HTTPS |  - Roles, Env & Data Bags  |report|    template, file      |
|  - knife CLI           |      |  - Node Metadata & RSA Keys|      |  - Converges State     |
+------------------------+      +----------------------------+      +------------------------+
```
</details>

---

## Core Components

### 1. Chef Workstation
The developer's or administrator's local machine where infrastructure code is written, tested, and uploaded.
- Comes packaged via **Chef Workstation**, which includes tools like:
  - `chef` CLI (generate cookbooks, manage Chef repo)
  - `knife` (interact with Chef Server)
  - **Test Kitchen** (spin up test VMs/containers to verify cookbooks)
  - **Cookstyle** (linting and code style checks)
  - **ChefSpec** (fast unit testing for recipes)

### 2. Chef Infra Server
The central hub and single source of truth that connects workstations and nodes.
- Stores **cookbooks**, **roles**, **environments**, **data bags**, **policyfiles**, and **node metadata** (attributes/status).
- Authenticates requests from workstations and nodes using RSA public/private key pairs.
- Can be self-hosted or used via hosted Chef.

### 3. Nodes
Any target machine (physical server, VM, cloud instance, or container) managed by Chef.
- Each node runs the **Chef Infra Client** and is registered on the Chef Server.
- Nodes are categorized by their **run-list** (the ordered list of recipes/roles applied to them).

### 4. Chef Infra Client (`chef-client`)
The agent installed on every managed node that enforces the desired state.
- Authenticates with the Chef Server.
- Runs **Ohai** to gather current system facts.
- Downloads the required cookbooks and run-list from the Chef Server.
- Compiles the resources and **converges** the node (only makes changes if the current state differs from the desired state).

### 5. Ohai
A system profiling tool that runs automatically at the start of every `chef-client` run.
- Collects system attributes (OS version, hostname, IP addresses, CPU, memory, disks, installed packages).
- Makes these attributes available inside recipes so configurations can adapt dynamically per node.

### 6. Knife
The command-line interface tool on the Chef Workstation used to bridge your local `chef-repo` and the Chef Infra Server.
- Common tasks:
  - Bootstrapping new nodes (`knife bootstrap`)
  - Uploading cookbooks (`knife cookbook upload`)
  - Managing nodes, roles, environments, and data bags
  - Searching node data on the Chef Server (`knife search`)

---

## Chef Code & Configuration Building Blocks

### 7. Cookbooks
The fundamental unit of configuration and policy distribution in Chef. A cookbook packages everything needed to configure a specific application or service (e.g., `nginx`, `mysql`, `users`).
- Typical structure:
  - `recipes/` — Ruby files defining what to configure
  - `attributes/` — Default variables/settings
  - `templates/` — Dynamic ERB configuration files
  - `files/` — Static files to copy to nodes
  - `metadata.rb` — Name, version, and cookbook dependencies

### 8. Recipes
Ruby scripts inside a cookbook (e.g., `recipes/default.rb`) that describe the desired state of resources in execution order.
- A recipe contains one or more **resources** and can include other recipes.

### 9. Resources
The basic building blocks inside a recipe representing a piece of the system and its desired state.
- Common built-in resources: `package`, `service`, `file`, `template`, `directory`, `user`, `execute`.
- Example:
  ```ruby
  package 'nginx' do
    action :install
  end

  service 'nginx' do
    action [:enable, :start]
  end
  ```

### 10. Attributes
Key-value pairs representing details about a node or configuration parameters for a cookbook (e.g., `default['nginx']['port'] = 80`).
- Can be set by Ohai, cookbooks, roles, or environments with a defined precedence hierarchy.

### 11. Templates & Files
- **Templates (`.erb`):** Embedded Ruby files used to generate dynamic configuration files on nodes using node attributes (e.g., `nginx.conf.erb`).
- **Files:** Static files copied as-is from the cookbook to a target path on the node.

### 12. Roles, Environments & Data Bags
- **Roles:** Define a server's purpose (e.g., `webserver`, `database`) by grouping a run-list and attribute overrides.
- **Environments:** Separate infrastructure stages (e.g., `dev`, `staging`, `prod`) by pinning specific cookbook versions and environment-wide attributes.
- **Data Bags:** Global JSON stores on the Chef Server accessible across nodes/cookbooks (commonly encrypted to store secrets, API keys, or user lists).

### 13. Chef Supermarket
The community repository (similar to Ansible Galaxy or Docker Hub) for sharing and reusing open-source cookbooks (`https://supermarket.chef.io`). Organizations can also host a private Supermarket.

---

## Typical Chef Workflow

1. **Author:** Write or edit a cookbook on the **Chef Workstation**.
2. **Test:** Validate locally using `cookstyle`, `chefspec`, and **Test Kitchen**.
3. **Upload:** Push the cookbook to the **Chef Infra Server** using `knife`.
4. **Bootstrap:** Install `chef-client` on a target **Node** and assign its run-list.
5. **Converge:** `chef-client` runs **Ohai**, pulls the run-list/cookbooks from the server, and brings the node into the desired state.

---

## Chef Licensing & Cinc ("Cinc Is Not Chef")

While Chef's source code is Apache 2.0 open source, its official pre-built binaries have been governed by the **Chef EULA** since 2019. **Cinc** (*Cinc Is Not Chef*) compiles Chef's open-source code without Chef trademarks or proprietary components so teams can run free, pre-built packages in production.

| Aspect | Chef (Official / Progress) | Cinc (*Cinc Is Not Chef*) |
| :--- | :--- | :--- |
| **Source Code License** | Apache 2.0 (Open Source) | Apache 2.0 (built from Chef's OSS source) |
| **Binary / Package License** | Chef EULA (restricts free commercial/prod use) | Apache 2.0 (free for unlimited production nodes) |
| **Pre-built Packages** | `chef-client`, `chef-workstation`, `chef-server` | `cinc-client`, `cinc-workstation`, `cinc-server`, `cinc-auditor` |
| **Install Paths & Binaries** | `/opt/chef`, `/opt/chef-workstation` (`chef-client`, `chef-solo`) | `/opt/cinc`, `/opt/cinc-workstation` (`cinc-client`, `cinc-solo`; compatibility wrappers available) |
| **EULA Acceptance** | Requires `--chef-license accept` / `CHEF_LICENSE=accept` | No license prompt or acceptance required |
| **Branding & Telemetry** | Official Chef trademarks & product telemetry | Chef trademarks, proprietary bits & telemetry removed |
| **Chef Automate (Web UI)** | Included in commercial Chef stack (reporting/compliance UI) | Not available (no Cinc equivalent; often paired with solo/zero mode or Chef Server) |
| **Releases & Support** | Day-zero upstream releases + paid enterprise SLA support | Tracks upstream (slight release lag) + community/best-effort support |
| **Cookbook Compatibility** | Native | Drop-in compatible (same cookbooks, Ohai, resources) |
| **When to Use** | Paid enterprise support / Chef Automate stack | Running Chef-compatible automation freely in production |
