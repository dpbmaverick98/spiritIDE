# SpiritIDE Documentation

## Overview

SpiritIDE is a minimal IDE concept combining:
- **Lite XL** — lightweight, Lua-scriptable editor (~5MB)
- **Fly Sprites** — persistent cloud VMs for agent execution
- **Bridge Layer** — seamless integration between local editor and remote agents

The core philosophy: **Editor stays dumb, agents live in the cloud, human maintains visibility.**

---

## Part 1: Lite XL Deep Dive

### 1.1 Architecture

```
┌─────────────────────────────────────────┐
│           Lite XL (C + Lua)             │
├─────────────────────────────────────────┤
│  C Core (src/)                          │
│  ├── Window management (SDL2)           │
│  ├── Renderer (FreeType + AGG)          │
│  ├── Lua 5.4 interpreter                │
│  └── System APIs                        │
├─────────────────────────────────────────┤
│  Lua Layer (data/)                      │
│  ├── core/         (editor logic)       │
│  ├── plugins/      (built-in features)  │
│  └── user/         (your config)        │
└─────────────────────────────────────────┘
```

### 1.2 Key Directories

| Path | Purpose |
|------|---------|
| `~/.config/lite-xl/` | User configuration |
| `~/.config/lite-xl/init.lua` | Main user config |
| `~/.config/lite-xl/plugins/` | Installed plugins |
| `~/.config/lite-xl/libraries/` | Shared libraries |

### 1.3 Plugin Structure

A minimal plugin:

```lua
-- ~/.config/lite-xl/plugins/myplugin.lua

local core = require "core"
local command = require "core.command"
local keymap = require "core.keymap"

-- Plugin state
local myplugin = {}

-- Register a command
command.add(nil, {
  ["myplugin:hello"] = function()
    core.log("Hello from SpiritIDE!")
  end
})

-- Add keybinding
keymap.add {
  ["ctrl+shift+s"] = "myplugin:hello"
}

return myplugin
```

### 1.4 Core APIs for SpiritIDE

| Module | Purpose | Key Functions |
|--------|---------|---------------|
| `core` | Editor core | `core.log()`, `core.root_view`, `core.add_thread()` |
| `core.command` | Commands | `command.add()`, `command.perform()` |
| `core.keymap` | Key bindings | `keymap.add()`, `keymap.unbind()` |
| `core.treeview` | File tree | TreeView instance manipulation |
| `core.doc` | Document | Text manipulation |
| `process` | Subprocess | `process.start()`, `process:read()`, `process:write()` |

### 1.5 Terminal Plugin

The `terminal` plugin (install via `lpm install terminal`) provides:

```lua
-- Terminal commands
terminal:toggle()           -- Show/hide terminal
terminal:new()              -- Create new terminal tab
terminal:send(string)       -- Send text to terminal

-- Keybindings (example)
keymap.add {
  ["ctrl+`]"] = "terminal:toggle",
  ["ctrl+shift+`]"] = "terminal:new"
}
```

### 1.6 LPM (Lite XL Package Manager)

```bash
# Install packages
lpm install terminal        # Integrated terminal
lpm install lsp             # Language Server Protocol
lpm install widgets         # UI toolkit (needed for LSP)

# List installed
lpm list

# Update
lpm update
```

---

## Part 2: Fly Sprites Deep Dive

### 2.1 What is a Sprite?

A Sprite is:
- **Persistent VM** — Firecracker micro-VM with 100GB storage
- **Fast boot** — 1-12 seconds to create
- **Scale-to-zero** — Sleeps when idle, no charge
- **Pre-configured** — Claude Code, Node, Python, Go, Rust, etc.
- **Checkpoint/restore** — 300ms snapshots

### 2.2 Architecture

```
┌─────────────────────────────────────────┐
│           Fly.io Infrastructure         │
├─────────────────────────────────────────┤
│  Sprite VM (Firecracker)                │
│  ├── Root namespace (orchestration)     │
│  │   ├── Storage stack                  │
│  │   ├── Service manager                │
│  │   └── Logs                           │
│  │                                       │
│  └── Inner container (user space)       │
│      ├── /workspace (persistent)        │
│      ├── /.sprite/ (system)             │
│      └── Your code runs here            │
└─────────────────────────────────────────┘
```

### 2.3 Key Directories in Sprite

| Path | Purpose |
|------|---------|
| `/workspace/` | Persistent user data |
| `/.sprite/` | System files |
| `/.sprite/logs/` | Service logs |
| `/.sprite/checkpoints/` | Last 5 checkpoints |
| `/.sprite/docs/` | Documentation |

### 2.4 CLI Commands

```bash
# Authentication
sprite login                    # Browser auth
sprite org auth                 # API token auth

# Lifecycle
sprite create <name>            # Create new Sprite
sprite list                     # List all Sprites
sprite console -s <name>        # Interactive shell
sprite destroy <name>           # Delete permanently

# Execution
sprite exec -s <name> <cmd>     # Run command
sprite exec --env K=V <name>    # With env vars
sprite exec --file local:remote # Upload file

# Checkpoints
sprite checkpoint create        # Snapshot current state
sprite checkpoint list          # List checkpoints
sprite restore <id>             # Restore to checkpoint

# Networking
sprite proxy 8080 3000          # Forward ports
sprite url                      # Show URL
sprite url update --auth public # Make public
```

### 2.5 Services API

Sprites have a **service manager** — persistent processes that survive restarts.

**Create a service:**
```bash
# Via API
PUT /v1/sprites/{name}/services/{service_name}

# Request body
{
  "cmd": "python",
  "args": ["-m", "http.server", "8000"],
  "http_port": 8000,
  "needs": []  # dependencies
}
```

**Service lifecycle:**
```
stopped → starting → running → stopping → stopped
                    ↓
                  failed (if error)
```

**This is the init hook.** Services auto-start when Sprite boots.

### 2.6 Environment Variables

| Method | When | Scope |
|--------|------|-------|
| `sprite exec --env K=V` | Runtime | Single command |
| Service definition | Boot | Persistent |
| `/.sprite/` config | Boot | System |

**Important:** `sprite create` does NOT accept env vars directly. Must use `exec` or Services API after creation.

---

## Part 3: Integration Architecture

### 3.1 The Bridge Concept

```
┌─────────────────────────────────────────────────────────────┐
│                        Lite XL (Local)                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ File Tree   │  │ Editor      │  │ Terminal            │ │
│  │             │  │             │  │                     │ │
│  │ (local OR   │  │ (local OR   │  │ $ sprite console    │ │
│  │  Sprite FS) │  │  remote)    │  │ $ claude code       │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
│                                                              │
│  SpiritIDE Plugin:                                           │
│  ├── Project detection (git remote)                         │
│  ├── GitHub auth storage (OS keyring)                       │
│  ├── Sprite lifecycle management                            │
│  └── Context switching (local ↔ cloud)                      │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ HTTP / WebSocket
                              ▼
                    ┌─────────────────────┐
                    │   Fly Sprites API   │
                    │   sprites.dev       │
                    └─────────────────────┘
                              │
                              │ Create / Exec / Console
                              ▼
                    ┌─────────────────────┐
                    │   Sprite VM         │
                    │   ├── GitHub CLI    │
                    │   ├── Claude Code   │
                    │   └── Your repo     │
                    └─────────────────────┘
```

### 3.2 Data Flow

**Opening project in Sprite:**

```
1. User clicks "Open in Sprite"
   ↓
2. Lite XL detects git remote URL
   ↓
3. Prompt for GitHub token (if not stored)
   ↓
4. sprite create $PROJECT_NAME
   ↓
5. sprite exec --env GITHUB_TOKEN=$token \
      --env GIT_URL=$remote \
      $PROJECT_NAME -- /bin/bash -c '
        gh auth login --with-token <<< $GITHUB_TOKEN
        git clone $GIT_URL /workspace/$PROJECT_NAME
      '
   ↓
6. sprite console -s $PROJECT_NAME
   ↓
7. User sees terminal connected to Sprite
```

**Switching back to local:**

```
1. User clicks "Switch to Local"
   ↓
2. Terminal detaches from Sprite
   ↓
3. File tree switches to local filesystem
   ↓
4. Editor continues with local files
```

### 3.3 Key Integration Points

| Feature | Lite XL Side | Sprite Side | Bridge |
|---------|-------------|-------------|--------|
| **File sync** | TreeView refresh | `git pull/push` | Git as source of truth |
| **Terminal** | `terminal` plugin | `sprite console` | CLI wrapper |
| **GitHub auth** | OS keyring storage | `gh auth` | Token pass-through |
| **Agent visibility** | Terminal output | Claude stdout | Same terminal |
| **Persistence** | Project config | VM checkpoint | Sprite name = project name |

---

## Part 4: Implementation Approaches

### 4.1 Approach A: Simple Exec (MVP)

**Concept:** Use `sprite exec` for everything, no persistent services.

```lua
-- SpiritIDE simple plugin
local function open_in_sprite()
  local project = detect_git_project()  -- Get remote URL
  local token = get_github_token()      -- From keyring
  local name = project.name
  
  -- Create Sprite
  os.execute("sprite create " .. name)
  
  -- Setup in one exec
  local setup_cmd = string.format(
    'sprite exec --env GITHUB_TOKEN=%s --env GIT_URL=%s %s -- ' ..
    '/bin/bash -c "gh auth login --with-token <<< $GITHUB_TOKEN && ' ..
    'git clone $GIT_URL /workspace/%s"',
    token, project.remote, name, name
  )
  os.execute(setup_cmd)
  
  -- Open terminal to Sprite
  terminal:send("sprite console -s " .. name .. "\n")
end
```

**Pros:**
- Simple, no Services API needed
- Easy to understand

**Cons:**
- Setup runs every time Sprite wakes
- No persistent agent state between sessions
- Token exposed in command history

### 4.2 Approach B: Init Service (Recommended)

**Concept:** Create a service that runs once on first boot, sets up environment.

```lua
-- SpiritIDE with service
local function open_in_sprite()
  local project = detect_git_project()
  local token = get_github_token()
  local name = project.name
  
  -- Create Sprite
  os.execute("sprite create " .. name)
  
  -- Create init script via exec
  local init_script = [[
    mkdir -p /workspace/]] .. name .. [[
    cat > /.sprite/init-project.sh << 'EOF'
#!/bin/bash
if [ ! -f /workspace/]] .. name .. [[/.initialized ]; then
  gh auth login --with-token <<< $GITHUB_TOKEN
  git clone $GIT_URL /workspace/]] .. name .. [[
  touch /workspace/]] .. name .. [[/.initialized
fi
EOF
    chmod +x /.sprite/init-project.sh
  ]]
  
  os.execute("sprite exec --env GITHUB_TOKEN=" .. token .. 
             " --env GIT_URL=" .. project.remote .. 
             " " .. name .. " -- /bin/bash -c '" .. init_script .. "'")
  
  -- Create service via API
  local service_def = {
    cmd = "/bin/bash",
    args = {"/workspace/" .. name .. "/.sprite/init-project.sh"},
    needs = {}
  }
  -- POST to /v1/sprites/{name}/services/init-project
  
  -- Open console
  terminal:send("sprite console -s " .. name .. "\n")
end
```

**Pros:**
- Setup persists across Sprite sleeps
- Service runs automatically on wake
- Clean separation

**Cons:**
- Requires Services API calls
- More complex

### 4.3 Approach C: Git-First (Hybrid)

**Concept:** Use Git as the bridge. Local and Sprite are just two clones.

```
Local:     ~/projects/my-app  ←→  GitHub  ←→  Sprite: /workspace/my-app
                ↑                                    ↑
           Lite XL edits                      Agent edits
           (human)                            (Claude)
```

**Workflow:**
1. Human edits locally in Lite XL
2. Commits/pushes when ready
3. Agent pulls in Sprite, works
4. Agent pushes, human pulls

**Pros:**
- No complex sync needed
- Git history tracks everything
- Works offline locally

**Cons:**
- Manual sync steps
- Merge conflicts possible

---

## Part 5: Step-by-Step Learning Guide

### Phase 1: Understand Lite XL (Days 1-2)

**Step 1.1: Install and explore**
```bash
# Download Lite XL
wget https://github.com/lite-xl/lite-xl/releases/download/v2.1.5/lite-xl-v2.1.5-linux-x86_64.tar.gz
tar -xzf lite-xl-v2.1.5-linux-x86_64.tar.gz
./lite-xl/lite-xl
```

**Step 1.2: Install terminal plugin**
```bash
lpm install terminal
# Restart Lite XL
```

**Step 1.3: Write first plugin**
```lua
-- ~/.config/lite-xl/plugins/hello.lua
local core = require "core"
local command = require "core.command"

command.add(nil, {
  ["hello:say"] = function()
    core.log("Hello from SpiritIDE!")
  end
})
```

**Step 1.4: Read existing plugins**
- Study `terminal` plugin source
- Study `lsp` plugin for complex example

### Phase 2: Understand Sprites (Days 3-4)

**Step 2.1: Install CLI**
```bash
curl -fsSL https://sprites.dev/install.sh | bash
sprite login
```

**Step 2.2: Manual workflow**
```bash
# Create
sprite create test-sprite

# Explore
sprite console -s test-sprite
# Inside: ls -la /.sprite/
# inside: cat /.sprite/docs/agent-context.md

# Exec with env
sprite exec --env MYVAR=hello test-sprite -- env | grep MYVAR

# File upload
sprite exec --file /etc/hostname:/tmp/host test-sprite -- cat /tmp/host

# Cleanup
sprite destroy test-sprite
```

**Step 2.3: Test Services API**
```bash
# Get token
export SPRITES_TOKEN=$(cat ~/.config/sprites/config.json | jq -r '.tokens[0].token')

# Create service
curl -X PUT https://api.sprites.dev/v1/sprites/test-sprite/services/test-service \
  -H "Authorization: Bearer $SPRITES_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"cmd":"python","args":["-m","http.server","8000"],"http_port":8000}'

# List services
sprite api /sprites/test-sprite/services
```

### Phase 3: Build Bridge (Days 5-7)

**Step 3.1: Git detection**
```lua
-- Detect if current dir is git repo
local function get_git_info()
  local proc = process.start({"git", "remote", "get-url", "origin"}, {
    cwd = core.project_dir,
    stdout = process.REDIRECT_PIPE
  })
  proc:wait()
  local url = proc:read_stdout():gsub("%s+$", "")
  return url ~= "" and url or nil
end
```

**Step 3.2: Token storage**
```lua
-- Use lua-keyring or similar
-- Or simple file with restricted permissions
local function store_token(token)
  local path = USERDIR .. "/.spiritide-github-token"
  local f = io.open(path, "w")
  f:write(token)
  f:close()
  -- Set permissions: chmod 600
  os.execute("chmod 600 " .. path)
end
```

**Step 3.3: Sprite lifecycle wrapper**
```lua
-- Create and setup Sprite
local function sprite_bootstrap(name, git_url, token)
  -- Step 1: Create
  local proc = process.start({"sprite", "create", name, "--skip-console"})
  proc:wait()
  
  -- Step 2: Setup (with env)
  local setup = string.format(
    'gh auth login --with-token <<< "%s" && git clone "%s" /workspace/%s',
    token, git_url, name
  )
  local proc2 = process.start({
    "sprite", "exec",
    "--env", "GITHUB_TOKEN=" .. token,
    name, "--", "/bin/bash", "-c", setup
  })
  proc2:wait()
  
  return true
end
```

**Step 3.4: Terminal integration**
```lua
-- Open Sprite console in terminal
local function sprite_console(name)
  -- Send command to terminal plugin
  command.perform("terminal:toggle")
  terminal:send("sprite console -s " .. name .. "\n")
end
```

### Phase 4: Polish (Days 8-10)

**Step 4.1: UI commands**
- Add treeview context menu
- Add status bar indicator
- Add command palette entries

**Step 4.2: Error handling**
- Handle Sprite creation failures
- Handle auth failures
- Handle network issues

**Step 4.3: Configuration**
```lua
-- ~/.config/lite-xl/plugins/spiritide.lua config section
local config = require "core.config"

config.plugins.spiritide = {
  github_token_path = USERDIR .. "/.spiritide-github-token",
  default_sprite_org = nil,  -- Use personal
  auto_checkpoint = false,
  sync_on_switch = true,
}
```

---

## Part 6: API Reference

### 6.1 Lite XL Core APIs

```lua
-- core
core.log(message, ...)           -- Log to status bar
core.project_dir                 -- Current project directory
core.add_thread(fn)              -- Run async

-- command
command.add(context, commands)   -- Register commands
command.perform(command_name)    -- Execute command

-- keymap
keymap.add(bindings)             -- Add keybindings
keymap.unbind(key, command)      -- Remove binding

-- process
process.start(args, options)     -- Spawn subprocess
proc:wait()                      -- Wait for completion
proc:read_stdout()               -- Read output
proc:write(str)                  -- Write to stdin

-- treeview
treeview.treeview                -- Global instance
treeview.treeview:invalidate()   -- Refresh
```

### 6.2 Sprite CLI Reference

| Command | Flags | Purpose |
|---------|-------|---------|
| `create` | `--skip-console`, `-o org` | Create VM |
| `exec` | `--env K=V`, `--file src:dst`, `--tty` | Run command |
| `console` | `-s name`, `-o org` | Interactive shell |
| `destroy` | `-o org` | Delete VM |
| `api` | `-o org`, `-s name` | Raw API call |

### 6.3 Sprite Services API

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/v1/sprites/{name}/services` | GET | List services |
| `/v1/sprites/{name}/services/{svc}` | PUT | Create/update |
| `/v1/sprites/{name}/services/{svc}/start` | POST | Start service |
| `/v1/sprites/{name}/services/{svc}/stop` | POST | Stop service |
| `/v1/sprites/{name}/services/{svc}/logs` | GET | Stream logs |

---

## Part 7: Open Questions & Risks

### Unverified Assumptions

1. **Can we read Sprite filesystem from Lite XL?**
   - No SSH, so no SSHFS
   - Options: `sprite exec cat`, or git-based sync

2. **How fast is `sprite create`?**
   - Docs say 1-12 seconds
   - Need UX for waiting

3. **Token security?**
   - Passed via `--env` visible in process list
   - Alternative: write to temp file, `exec --file`

4. **Multiple projects per Sprite?**
   - One Sprite = one project recommended
   - Keeps isolation clean

### Risk Mitigation

| Risk | Mitigation |
|------|------------|
| Sprite creation slow | Show progress, cache ready Sprites |
| Token exposure | Use temp files, not env vars |
| Network failures | Retry with backoff, local fallback |
| Git conflicts | Clear UI for sync status |

---

## Part 8: Next Steps

1. **Verify Sprite init hook** — Can we write to `/.sprite/init.d/`?
2. **Test file sync** — How to efficiently sync local ↔ Sprite?
3. **Prototype token storage** — OS keyring integration?
4. **Build MVP** — Simple exec-based version first

---

*Document Version: 1.0*
*Last Updated: 2026-03-17*
*Target Repo: https://github.com/dpbmaverick98/spiritIDE*
