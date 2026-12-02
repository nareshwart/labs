# How to Write Ruby Scripts (`.rb` Files) in Chef / Cinc

Almost every configuration file in Chef / Cinc (`recipes/*.rb`, `attributes/*.rb`, `metadata.rb`, `libraries/*.rb`, `resources/*.rb`, `roles/*.rb`, `client.rb`) is a **Ruby (`.rb`) file**.

You **do not** need to know all of Ruby to write effective Chef automation — Chef uses a **Ruby-based DSL (Domain-Specific Language)** where ~80% is declarative resource blocks and ~20% is basic Ruby syntax (variables, arrays, hashes, conditionals, and loops).

---

## Where `.rb` Files Are Used in Chef / Cinc

| File | Purpose | Style Used |
|---|---|---|
| `recipes/*.rb` | Declare resources (`package`, `file`, `service`) | Chef DSL + basic Ruby |
| `attributes/*.rb` | Define tunable variables (`default[...]`) | Chef attribute methods + Ruby values |
| `metadata.rb` | Cookbook name, version & dependencies | Simple key-value DSL |
| `libraries/*.rb` | Reusable helper functions & custom logic | Pure Ruby (`module` / `class`) |
| `resources/*.rb` | Custom reusable resources (`property`, `action`) | Custom Resource DSL + Ruby |
| `roles/*.rb`, `environments/*.rb` | Role/Environment definitions (alternative to `.json`) | Ruby DSL |
| `client.rb`, `knife.rb` | Client and Workstation configuration | Ruby config assignments |

---

## Essential Ruby Syntax for Chef `.rb` Files

### 1. Comments
```ruby
# Single-line comment

=begin
Multi-line comment block
(rarely used — `#` on each line is preferred)
=end
```

### 2. Strings, Interpolation & Heredocs (`<<~`)
- **Single quotes `'...'`:** Literal text (no variable expansion — preferred when there's no interpolation).
- **Double quotes `"..."`:** Supports `#{...}` interpolation and `\n` escape sequences.
- **Squiggly Heredoc `<<~EOF`:** Clean multi-line text with automatic indentation stripping (great for config files!).

```ruby
app_name = 'orders_api'           # Literal string
greeting = "Hello #{app_name}\n"  # Interpolated string

file '/etc/orders.conf' do
  content <<~CONF
    APP_NAME=#{app_name}
    HOST=#{node['hostname']}
  CONF
  mode '0644'
end
```

### 3. Symbols (`:install`, `:create`, `:start`)
Words starting with a colon `:` are **Symbols** (lightweight immutable labels). Chef uses symbols for resource actions and options:

```ruby
package 'nginx' do
  action :install          # Single symbol
end

service 'nginx' do
  action [:enable, :start] # Array of symbols
end
```

### 4. Variables, Arrays & Hashes
```ruby
# Local variables (lowercase_snake_case)
port      = 8080
is_prod   = false
nothing   = nil

# Arrays (two equivalent ways)
packages = ['git', 'curl', 'tree']
packages = %w(git curl tree)       # Shorthand for array of strings (no quotes/commas needed)

# Hashes (key-value maps)
# Symbol keys (common in `variables(...)` and options)
db_opts = { host: 'localhost', port: 5432 }

# String keys (common in `attributes/` and JSON-like data)
app_cfg = { 'name' => 'orders', 'port' => 8080 }
```

### 5. Conditionals (`if / elsif / else / unless`)
```ruby
# Standard if / elsif / else
if platform_family?('debian')
  pkg_name = 'apache2'
elsif platform_family?('rhel')
  pkg_name = 'httpd'
else
  pkg_name = 'nginx'
end

package pkg_name do
  action :install
end

# Inline one-liner guard inside a resource
file '/etc/prod-only.flag' do
  content "enabled\n"
  only_if { node['env'] == 'prod' }
end
```
*(In Ruby, only `false` and `nil` are falsy — everything else, including `0` and `""`, is truthy.)*

### 6. Loops (`.each`)
Avoid repeating the same resource block — loop over an array or hash with `.each`:

```ruby
# Loop over an array
%w(git curl htop).each do |pkg|
  package pkg do
    action :install
  end
end

# Loop over a hash
users_to_create = {
  'alice' => 1001,
  'bob'   => 1002,
}

users_to_create.each do |username, uid_num|
  user username do
    uid    uid_num
    shell  '/bin/bash'
    action :create
  end
end
```

### 7. Blocks: `do ... end` vs `{ ... }`
In Ruby, both define a code block:
- **`do ... end`** is used for **multi-line** blocks (like Chef resources and multi-line `.each` loops).
- **`{ ... }`** is used for **single-line** blocks (like `only_if { ... }` and `not_if { ... }`).

---

## Important Chef Concept: Compile Time vs. Converge Time

When Chef / Cinc runs a `.rb` recipe, it executes in **two phases**:

1. **Compile Phase:** Runs all **plain Ruby** code top-to-bottom and queues up every Chef resource (`package`, `file`, `execute`, `service`) into a Resource Collection.
2. **Converge Phase:** Executes those queued resources one by one against the OS.

### The Classic Beginner Mistake

```ruby
# ❌ BROKEN: Plain Ruby runs at COMPILE time, BEFORE the `file` resource creates anything!
file '/tmp/hello.txt' do
  content 'hi'
end

if ::File.exist?('/tmp/hello.txt')   # Runs too early — evaluates to false on first run!
  puts 'File exists!'
end
```

### The Fix: Use `ruby_block` and `lazy { ... }`

1. **`ruby_block` resource:** Runs arbitrary Ruby **during the Converge phase** in exact resource order ([ruby_block docs](https://docs.chef.io/resources/ruby_block/)).
2. **`lazy { ... }`:** Defers evaluating a resource property until **Converge time** (useful when reading a value computed earlier by a `ruby_block` or `execute`).
3. *(Note: `only_if { ... }` and `not_if { ... }` guards are already evaluated at converge time — you don't need `lazy` for guards.)*

```ruby
# ✅ WORKS: Both run in exact order during the Converge phase
file '/tmp/hello.txt' do
  content "hi\n"
end

ruby_block 'check_file_and_store_result' do
  block do
    if ::File.exist?('/tmp/hello.txt')
      # Store dynamic values in `node.run_state` (temporary in-memory scratchpad)
      node.run_state['file_size'] = ::File.size('/tmp/hello.txt')
    end
  end
  action :run
end

file '/tmp/report.txt' do
  content lazy { "Hello file size: #{node.run_state['file_size']} bytes\n" }
end
```

---

## Putting It All Together — Complete Runnable `.rb` Script

Save this as `demo_ruby.rb` and run it directly without a cookbook using `cinc-apply`:

```ruby
# demo_ruby.rb — Standalone Chef/Cinc Ruby script

# 1. Variables & Hashes
app = {
  name: 'demo-service',
  dir:  '/opt/demo-service',
  dirs: %w(/opt/demo-service /opt/demo-service/logs /opt/demo-service/conf),
}

# 2. Loop over array to create directories
app[:dirs].each do |dir_path|
  directory dir_path do
    owner     'root'
    group     'root'
    mode      '0755'
    recursive true
    action    :create
  end
end

# 3. Conditional logic using Ohai facts
pkg_list = if platform_family?('debian')
             %w(curl tree net-tools)
           else
             %w(curl tree)
           end

package pkg_list do
  action :install
end

# 4. Converge-time Ruby logic via ruby_block + node.run_state
ruby_block 'collect_runtime_timestamp' do
  block do
    node.run_state['generated_at'] = Time.now.utc.strftime('%Y-%m-%dT%H:%M:%SZ')
  end
end

# 5. Heredoc + lazy evaluation
file "#{app[:dir]}/conf/app.env" do
  content lazy {
    <<~ENV
      APP_NAME=#{app[:name]}
      HOSTNAME=#{node['hostname']}
      GENERATED_AT=#{node.run_state['generated_at']}
    ENV
  }
  mode '0644'
end
```

---

## Validating, Linting & Testing `.rb` Files

Before running or uploading any Chef `.rb` file, use these built-in Workstation tools:

```bash
# 1. Check pure Ruby syntax (catches missing `end`, typos, bad quotes)
ruby -c demo_ruby.rb

# 2. Lint with Cookstyle (catches Chef best-practice issues & deprecations)
cookstyle demo_ruby.rb

# 3. Auto-fix safe formatting/style issues with Cookstyle
cookstyle -a demo_ruby.rb

# 4. Dry-run locally without modifying the system
sudo cinc-apply --why-run demo_ruby.rb

# 5. Execute locally
sudo cinc-apply demo_ruby.rb

# 6. Interactive Chef Ruby console (experiment live)
sudo cinc-shell -z
```
