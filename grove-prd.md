# Grove - AI Session Manager

## Product Requirements Document

**Version:** 1.0  
**Last Updated:** November 2025  
**Status:** Ready for Development

---

## Table of Contents

1. [Overview](#1-overview)
2. [Goals & Non-Goals](#2-goals--non-goals)
3. [User Workflow](#3-user-workflow)
4. [Technical Architecture](#4-technical-architecture)
5. [Data Models](#5-data-models)
6. [Project Structure](#6-project-structure)
7. [Core Features](#7-core-features)
8. [Implementation Guide](#8-implementation-guide)
9. [Performance Requirements](#9-performance-requirements)
10. [Future Considerations](#10-future-considerations)

---

## 1. Overview

### 1.1 Problem Statement

Developers using AI coding tools (Claude Code, Codex, Cursor CLI) often need to run multiple parallel sessions on different features or tasks. Managing these sessions across different git branches leads to conflicts, context switching overhead, and lost work.

### 1.2 Solution

Grove is a cross-platform desktop application that manages multiple AI coding sessions through git worktrees. Each AI agent operates in an isolated worktree with its own filesystem state, eliminating conflicts between parallel sessions.

### 1.3 Target Users

- Developers using AI coding assistants
- Teams practicing trunk-based development
- Users who want parallel AI sessions without git conflicts

### 1.4 Tech Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| Framework | Tauri 2.x | Lightweight, Rust backend, system webview |
| Frontend | Svelte 5 | Runes reactivity, compiled, minimal runtime |
| Database | SQLite (sqlx) | Embedded, async, zero config |
| PTY | portable-pty | Cross-platform terminal emulation |
| Terminal UI | xterm.js | Industry standard terminal rendering |
| Git | git2-rs | Native git operations |

### 1.5 Supported Platforms

- macOS (primary)
- Linux (secondary)

---

## 2. Goals & Non-Goals

### 2.1 Goals

- Manage multiple git repositories and their worktrees
- Spawn isolated terminal sessions in each worktree
- Full PTY support (colors, interactive prompts, neovim compatibility)
- Optional AI activity detection (idle/working status)
- Integrated lazygit sessions per worktree
- Devcontainer support for existing `.devcontainer/` configs
- Performance: handle 5-10 concurrent sessions without degradation
- Resource efficient (< 200MB RAM baseline)

### 2.2 Non-Goals

- IDE functionality (editing, LSP, etc.)
- Git GUI beyond lazygit integration
- Cloud sync or collaboration features
- Creating/editing devcontainer configurations
- Windows support (for initial release)
- AI tool integration beyond activity detection

---

## 3. User Workflow

### 3.1 Recommended Worktree Workflow for AI Coding

```
main (bare or regular clone)
├── .git/worktrees/
├── feature-auth/          ← Claude Code session 1
├── feature-payments/      ← Claude Code session 2  
├── bugfix-login/          ← Codex session
└── spike-new-api/         ← Cursor CLI session
```

**Workflow steps:**

1. User adds a repository to Grove
2. User creates a worktree for a new task (e.g., `feature-auth` on branch `feature-auth`)
3. Grove spawns a terminal session in the worktree directory
4. User runs their AI coding tool (e.g., `claude-code`)
5. AI works in isolation - no conflicts with parallel sessions
6. User can open a git session (lazygit) to manage commits
7. When done: merge to main via lazygit or external tool
8. User deletes the worktree through Grove
9. Grove cleans up: runs `git worktree remove`

**Key benefits:**

- Each AI agent has isolated filesystem state
- No git conflicts between parallel sessions
- Easy to review/discard entire branches
- Trunk-based: short-lived branches, frequent merges

### 3.2 User Journey

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. SETUP                                                        │
│    User adds repository path → Grove validates git repo         │
│    Grove stores repo metadata in SQLite                         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. CREATE WORKTREE                                              │
│    User clicks "Add Worktree" → enters name + branch            │
│    Grove runs: git worktree add ../<name> -b <branch>           │
│    Worktree appears in sidebar under repository                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. OPEN TERMINAL                                                │
│    User clicks worktree → "Open Terminal"                       │
│    Grove spawns PTY in worktree directory                       │
│    Terminal panel shows xterm.js with full PTY support          │
│    Status indicator: idle (if AI detection enabled)             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. RUN AI TOOL                                                  │
│    User types: claude-code (or codex, cursor, etc.)             │
│    AI detection (if enabled) updates status to "working"        │
│    User interacts with AI tool normally                         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 5. GIT OPERATIONS                                               │
│    User toggles to Git tab → lazygit opens in same worktree     │
│    User stages, commits, pushes changes                         │
│    Toggle back to main terminal to continue AI session          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 6. CLEANUP                                                      │
│    User clicks "Delete Worktree"                                │
│    Grove closes terminal sessions                               │
│    Grove runs: git worktree remove <path>                       │
│    Worktree removed from sidebar                                │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. Technical Architecture

### 4.1 Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                          Tauri Application                         │
├─────────────────────────────────────────────────────────────────────┤
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    Svelte Frontend (WebView)                  │  │
│  │  ┌─────────────┐  ┌─────────────────────────────────────────┐ │  │
│  │  │  Sidebar    │  │         Terminal Panel                  │ │  │
│  │  │  - Repos    │  │  ┌─────────────────────────────────────┐│ │  │
│  │  │  - Worktrees│  │  │  xterm.js instance                  ││ │  │
│  │  │  - Status   │  │  │  (PTY output rendering)             ││ │  │
│  │  │             │  │  └─────────────────────────────────────┘│ │  │
│  │  └─────────────┘  │  [Toggle: Main Terminal | Git (lazygit)]│ │  │
│  │                   └─────────────────────────────────────────┘ │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                              │ IPC (Tauri Commands)                 │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                      Rust Backend                             │  │
│  │  ┌──────────────┐ ┌──────────────┐ ┌────────────────────────┐ │  │
│  │  │ Repo Manager │ │ PTY Manager  │ │ Devcontainer Launcher  │ │  │
│  │  │ (git2-rs)    │ │(portable-pty)│ │ (devcontainer CLI)     │ │  │
│  │  └──────────────┘ └──────────────┘ └────────────────────────┘ │  │
│  │  ┌──────────────┐ ┌──────────────┐ ┌────────────────────────┐ │  │
│  │  │ SQLite Store │ │ AI Detector  │ │ Settings Manager       │ │  │
│  │  │ (sqlx)       │ │ (optional)   │ │                        │ │  │
│  │  └──────────────┘ └──────────────┘ └────────────────────────┘ │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### 4.2 Component Responsibilities

**Frontend (Svelte 5)**

| Component | Responsibility |
|-----------|----------------|
| `Sidebar.svelte` | Collapsible navigation, repo/worktree tree view |
| `RepoList.svelte` | Display repositories with expand/collapse |
| `WorktreeList.svelte` | Display worktrees under each repo |
| `TerminalPanel.svelte` | xterm.js container, handles resize |
| `TerminalTabs.svelte` | Toggle between main and git sessions |
| `StatusIndicator.svelte` | Show idle/working status per session |
| `Settings.svelte` | Configuration UI |

**Backend (Rust)**

| Module | Responsibility |
|--------|----------------|
| `commands/repos.rs` | Repository CRUD operations |
| `commands/worktrees.rs` | Worktree create/delete operations |
| `commands/terminals.rs` | PTY lifecycle management |
| `commands/settings.rs` | Settings read/write |
| `pty/manager.rs` | PTY pool, spawn/close sessions |
| `pty/session.rs` | Single PTY session wrapper |
| `pty/detector.rs` | AI activity detection logic |
| `git/repository.rs` | Git repo operations via git2-rs |
| `git/worktree.rs` | Worktree operations |
| `devcontainer/launcher.rs` | Devcontainer CLI integration |
| `db/` | SQLite schema and models |

### 4.3 Data Flow

```
User Action (click "Open Terminal")
        │
        ▼
Svelte Component (TerminalPanel)
        │ invoke('open_terminal', { worktreeId, sessionType })
        ▼
Tauri Command (commands/terminals.rs)
        │ 1. Lookup worktree path from DB
        │ 2. Create session record
        │ 3. Call pty_manager.spawn_session()
        ▼
PTY Manager (pty/manager.rs)
        │ 1. Create PTY via portable-pty
        │ 2. Spawn shell process
        │ 3. Start output reader task
        │ 4. Return session_id
        ▼
Event Emitter
        │ emit('terminal-output-{session_id}', data)
        ▼
Frontend Listener
        │ listen('terminal-output-{session_id}')
        ▼
xterm.js
        │ term.write(data)
        ▼
User sees terminal output
```

---

## 5. Data Models

### 5.1 SQLite Schema

**File: `src-tauri/migrations/001_initial.sql`**

```sql
-- Repositories table
CREATE TABLE repositories (
    id TEXT PRIMARY KEY,                    -- UUID v4
    name TEXT NOT NULL,                     -- Display name
    path TEXT NOT NULL UNIQUE,              -- Absolute filesystem path
    created_at INTEGER NOT NULL,            -- Unix timestamp (seconds)
    updated_at INTEGER NOT NULL             -- Unix timestamp (seconds)
);

-- Worktrees table
CREATE TABLE worktrees (
    id TEXT PRIMARY KEY,                    -- UUID v4
    repo_id TEXT NOT NULL,                  -- Foreign key to repositories
    name TEXT NOT NULL,                     -- User-provided name
    branch TEXT NOT NULL,                   -- Git branch name
    path TEXT NOT NULL,                     -- Absolute path to worktree
    created_at INTEGER NOT NULL,            -- Unix timestamp (seconds)
    FOREIGN KEY (repo_id) REFERENCES repositories(id) ON DELETE CASCADE,
    UNIQUE(repo_id, name)
);

-- Sessions table (tracks terminal sessions)
CREATE TABLE sessions (
    id TEXT PRIMARY KEY,                    -- UUID v4
    worktree_id TEXT NOT NULL,              -- Foreign key to worktrees
    session_type TEXT NOT NULL,             -- 'main' | 'git'
    pid INTEGER,                            -- OS process ID (null when closed)
    status TEXT NOT NULL DEFAULT 'idle',    -- 'idle' | 'working'
    created_at INTEGER NOT NULL,            -- Unix timestamp (seconds)
    closed_at INTEGER,                      -- Unix timestamp (null if active)
    FOREIGN KEY (worktree_id) REFERENCES worktrees(id) ON DELETE CASCADE
);

-- Settings table (key-value store)
CREATE TABLE settings (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL                     -- JSON-encoded value
);

-- Insert default settings
INSERT INTO settings (key, value) VALUES 
    ('ai_detection_enabled', 'true'),
    ('default_shell', '"/bin/zsh"'),
    ('lazygit_path', '"lazygit"');

-- Indexes for common queries
CREATE INDEX idx_worktrees_repo_id ON worktrees(repo_id);
CREATE INDEX idx_sessions_worktree_id ON sessions(worktree_id);
CREATE INDEX idx_sessions_active ON sessions(closed_at) WHERE closed_at IS NULL;
```

### 5.2 Rust Models

**File: `src-tauri/src/db/models.rs`**

```rust
use serde::{Deserialize, Serialize};
use sqlx::FromRow;

#[derive(Debug, Clone, Serialize, Deserialize, FromRow)]
pub struct Repository {
    pub id: String,
    pub name: String,
    pub path: String,
    pub created_at: i64,
    pub updated_at: i64,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CreateRepository {
    pub name: String,
    pub path: String,
}

#[derive(Debug, Clone, Serialize, Deserialize, FromRow)]
pub struct Worktree {
    pub id: String,
    pub repo_id: String,
    pub name: String,
    pub branch: String,
    pub path: String,
    pub created_at: i64,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CreateWorktree {
    pub repo_id: String,
    pub name: String,
    pub branch: String,
}

#[derive(Debug, Clone, Serialize, Deserialize, FromRow)]
pub struct Session {
    pub id: String,
    pub worktree_id: String,
    pub session_type: String,  // "main" | "git"
    pub pid: Option<i32>,
    pub status: String,        // "idle" | "working"
    pub created_at: i64,
    pub closed_at: Option<i64>,
}

#[derive(Debug, Clone, Copy, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "lowercase")]
pub enum SessionType {
    Main,
    Git,
}

impl SessionType {
    pub fn as_str(&self) -> &'static str {
        match self {
            SessionType::Main => "main",
            SessionType::Git => "git",
        }
    }
}

impl std::fmt::Display for SessionType {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "{}", self.as_str())
    }
}

#[derive(Debug, Clone, Copy, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "lowercase")]
pub enum SessionStatus {
    Idle,
    Working,
}

impl SessionStatus {
    pub fn as_str(&self) -> &'static str {
        match self {
            SessionStatus::Idle => "idle",
            SessionStatus::Working => "working",
        }
    }
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Settings {
    pub ai_detection_enabled: bool,
    pub default_shell: String,
    pub lazygit_path: String,
}

impl Default for Settings {
    fn default() -> Self {
        Self {
            ai_detection_enabled: true,
            default_shell: "/bin/zsh".to_string(),
            lazygit_path: "lazygit".to_string(),
        }
    }
}

// View models for frontend (includes computed/joined data)

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct RepositoryWithWorktrees {
    #[serde(flatten)]
    pub repository: Repository,
    pub worktrees: Vec<WorktreeWithSessions>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct WorktreeWithSessions {
    #[serde(flatten)]
    pub worktree: Worktree,
    pub sessions: Vec<Session>,
    pub has_devcontainer: bool,
}
```

### 5.3 TypeScript Types

**File: `src/lib/types.ts`**

```typescript
// Database models

export interface Repository {
  id: string;
  name: string;
  path: string;
  createdAt: number;
  updatedAt: number;
}

export interface CreateRepository {
  name: string;
  path: string;
}

export interface Worktree {
  id: string;
  repoId: string;
  name: string;
  branch: string;
  path: string;
  createdAt: number;
}

export interface CreateWorktree {
  repoId: string;
  name: string;
  branch: string;
}

export interface Session {
  id: string;
  worktreeId: string;
  sessionType: SessionType;
  pid: number | null;
  status: SessionStatus;
  createdAt: number;
  closedAt: number | null;
}

export type SessionType = 'main' | 'git';
export type SessionStatus = 'idle' | 'working';

export interface Settings {
  aiDetectionEnabled: boolean;
  defaultShell: string;
  lazygitPath: string;
}

// View models (includes computed/joined data)

export interface RepositoryWithWorktrees extends Repository {
  worktrees: WorktreeWithSessions[];
}

export interface WorktreeWithSessions extends Worktree {
  sessions: Session[];
  hasDevcontainer: boolean;
}

// Frontend-only state

export interface TerminalState {
  sessionId: string;
  worktreeId: string;
  type: SessionType;
  isActive: boolean;
}

export interface UIState {
  sidebarCollapsed: boolean;
  selectedRepoId: string | null;
  selectedWorktreeId: string | null;
  activeSessionId: string | null;
  activeTab: SessionType;
}
```

---

## 6. Project Structure

```
grove/
├── src-tauri/
│   ├── Cargo.toml
│   ├── tauri.conf.json
│   ├── build.rs
│   ├── migrations/
│   │   └── 001_initial.sql
│   └── src/
│       ├── main.rs                 # Entry point, setup
│       ├── lib.rs                  # Command exports
│       ├── state.rs                # AppState definition
│       ├── error.rs                # Error types
│       ├── commands/
│       │   ├── mod.rs
│       │   ├── repos.rs            # add_repo, remove_repo, list_repos
│       │   ├── worktrees.rs        # create_worktree, delete_worktree
│       │   ├── terminals.rs        # open_terminal, close_terminal, write, resize
│       │   └── settings.rs         # get_settings, update_settings
│       ├── pty/
│       │   ├── mod.rs
│       │   ├── manager.rs          # PtyManager - pool management
│       │   ├── session.rs          # PtySession - single session
│       │   └── detector.rs         # AiDetector - status detection
│       ├── git/
│       │   ├── mod.rs
│       │   ├── repository.rs       # Git repo operations
│       │   └── worktree.rs         # Worktree operations
│       ├── devcontainer/
│       │   ├── mod.rs
│       │   └── launcher.rs         # Devcontainer CLI wrapper
│       └── db/
│           ├── mod.rs
│           ├── connection.rs       # SQLite pool setup
│           └── models.rs           # Data structs
├── src/
│   ├── app.html
│   ├── app.css                     # Global styles
│   └── lib/
│       ├── components/
│       │   ├── Sidebar.svelte
│       │   ├── RepoList.svelte
│       │   ├── WorktreeItem.svelte
│       │   ├── TerminalPanel.svelte
│       │   ├── TerminalTabs.svelte
│       │   ├── StatusIndicator.svelte
│       │   ├── AddRepoModal.svelte
│       │   ├── AddWorktreeModal.svelte
│       │   └── SettingsModal.svelte
│       ├── stores/
│       │   ├── repos.svelte.ts     # Repository state
│       │   ├── terminals.svelte.ts # Terminal session state
│       │   ├── ui.svelte.ts        # UI state (sidebar, selection)
│       │   └── settings.svelte.ts  # Settings state
│       ├── tauri/
│       │   ├── commands.ts         # Typed invoke wrappers
│       │   └── events.ts           # Event listeners
│       └── types.ts
├── static/
│   └── favicon.png
├── package.json
├── svelte.config.js
├── vite.config.ts
├── tsconfig.json
└── README.md
```

---

## 7. Core Features

### 7.1 Repository Management

**Commands:**

```rust
// src-tauri/src/commands/repos.rs

#[tauri::command]
pub async fn add_repository(
    state: State<'_, AppState>,
    path: String,
    name: Option<String>,
) -> Result<Repository, String>;

#[tauri::command]
pub async fn remove_repository(
    state: State<'_, AppState>,
    repo_id: String,
) -> Result<(), String>;

#[tauri::command]
pub async fn list_repositories(
    state: State<'_, AppState>,
) -> Result<Vec<RepositoryWithWorktrees>, String>;

#[tauri::command]
pub async fn refresh_repository(
    state: State<'_, AppState>,
    repo_id: String,
) -> Result<RepositoryWithWorktrees, String>;
```

**Behavior:**

- `add_repository`: Validates path is a git repo (via git2), extracts name from path if not provided, stores in DB
- `remove_repository`: Removes from DB (CASCADE deletes worktrees and sessions), does NOT delete filesystem
- `list_repositories`: Returns all repos with their worktrees and session states
- `refresh_repository`: Re-scans worktrees from filesystem, syncs with DB

### 7.2 Worktree Management

**Commands:**

```rust
// src-tauri/src/commands/worktrees.rs

#[tauri::command]
pub async fn create_worktree(
    state: State<'_, AppState>,
    repo_id: String,
    name: String,
    branch: String,
    create_branch: bool,  // true = -b flag
) -> Result<Worktree, String>;

#[tauri::command]
pub async fn delete_worktree(
    state: State<'_, AppState>,
    worktree_id: String,
    force: bool,
) -> Result<(), String>;

#[tauri::command]
pub async fn list_worktrees(
    state: State<'_, AppState>,
    repo_id: String,
) -> Result<Vec<WorktreeWithSessions>, String>;
```

**Behavior:**

- `create_worktree`: 
  - Runs `git worktree add ../<name> [-b] <branch>` via git2
  - Worktree created as sibling to main repo directory
  - Stores worktree metadata in DB
- `delete_worktree`:
  - Closes all active terminal sessions first
  - Runs `git worktree remove <path>` (or `--force` if specified)
  - Removes from DB
- `list_worktrees`:
  - Returns worktrees for a repo with session states
  - Includes `has_devcontainer` flag (checks for `.devcontainer/` dir)

### 7.3 Terminal Session Management

**Commands:**

```rust
// src-tauri/src/commands/terminals.rs

#[tauri::command]
pub async fn open_terminal(
    state: State<'_, AppState>,
    worktree_id: String,
    session_type: SessionType,
    use_devcontainer: bool,
) -> Result<String, String>;  // Returns session_id

#[tauri::command]
pub async fn close_terminal(
    state: State<'_, AppState>,
    session_id: String,
) -> Result<(), String>;

#[tauri::command]
pub async fn write_terminal(
    state: State<'_, AppState>,
    session_id: String,
    data: Vec<u8>,
) -> Result<(), String>;

#[tauri::command]
pub async fn resize_terminal(
    state: State<'_, AppState>,
    session_id: String,
    rows: u16,
    cols: u16,
) -> Result<(), String>;

#[tauri::command]
pub async fn get_active_sessions(
    state: State<'_, AppState>,
    worktree_id: String,
) -> Result<Vec<Session>, String>;
```

**Events:**

```rust
// Emitted by PTY manager when output is available
Event: "terminal-output-{session_id}"
Payload: Vec<u8>  // Raw terminal output bytes

// Emitted when AI status changes (if detection enabled)
Event: "session-status-changed"
Payload: { session_id: String, status: SessionStatus }
```

**Behavior:**

- `open_terminal`:
  1. Lookup worktree path from DB
  2. Create session record in DB
  3. Determine command:
     - `session_type == Main`: default shell
     - `session_type == Git`: lazygit
     - `use_devcontainer == true`: wrap with devcontainer exec
  4. Spawn PTY via PtyManager
  5. Start output reader task that emits events
  6. Return session_id
- `close_terminal`:
  1. Send SIGTERM to process
  2. Wait briefly, then SIGKILL if needed
  3. Update session record (set `closed_at`)
  4. Clean up resources

### 7.4 AI Activity Detection

**Implementation:**

```rust
// src-tauri/src/pty/detector.rs

use regex::Regex;
use std::time::{Duration, Instant};

pub struct AiDetector {
    patterns: Vec<Regex>,
    last_check: Instant,
    debounce: Duration,
    current_status: SessionStatus,
}

impl AiDetector {
    pub fn new() -> Self {
        Self {
            patterns: vec![
                // Claude Code patterns
                Regex::new(r"(?m)^>\s*$").unwrap(),           // Empty prompt
                Regex::new(r"(?m)^\s*\?\s").unwrap(),         // Question prompt (y/n)
                Regex::new(r"claude[>\$]\s*$").unwrap(),      // Claude prompt
                // Generic patterns
                Regex::new(r"(?m)^\$\s*$").unwrap(),          // Shell prompt
                Regex::new(r"(?m)^%\s*$").unwrap(),           // Zsh prompt
            ],
            last_check: Instant::now(),
            debounce: Duration::from_millis(200),
            current_status: SessionStatus::Idle,
        }
    }

    /// Analyze the last line of terminal output
    /// Returns Some(status) if status changed, None otherwise
    pub fn analyze(&mut self, output: &str) -> Option<SessionStatus> {
        if self.last_check.elapsed() < self.debounce {
            return None;
        }
        self.last_check = Instant::now();

        // Get last non-empty line
        let last_line = output
            .lines()
            .rev()
            .find(|l| !l.trim().is_empty())
            .unwrap_or("");

        let new_status = if self.is_idle_prompt(last_line) {
            SessionStatus::Idle
        } else {
            SessionStatus::Working
        };

        if new_status != self.current_status {
            self.current_status = new_status;
            Some(new_status)
        } else {
            None
        }
    }

    fn is_idle_prompt(&self, line: &str) -> bool {
        self.patterns.iter().any(|p| p.is_match(line))
    }
}
```

**Integration with PTY Manager:**

```rust
// In pty/manager.rs, during output processing:

if settings.ai_detection_enabled {
    if let Some(new_status) = detector.analyze(&output_string) {
        // Emit status change event
        app_handle.emit_all("session-status-changed", StatusChangePayload {
            session_id: session_id.clone(),
            status: new_status,
        })?;
        
        // Update DB
        update_session_status(&db, &session_id, new_status).await?;
    }
}
```

### 7.5 Devcontainer Integration

**Implementation:**

```rust
// src-tauri/src/devcontainer/launcher.rs

use std::path::Path;
use std::process::Command;

pub struct DevcontainerLauncher;

impl DevcontainerLauncher {
    /// Check if worktree has a devcontainer config
    pub fn has_config(worktree_path: &str) -> bool {
        let devcontainer_dir = Path::new(worktree_path).join(".devcontainer");
        devcontainer_dir.exists() && devcontainer_dir.is_dir()
    }

    /// Build the command to exec into a devcontainer
    /// Returns the command and args to pass to PTY spawn
    pub fn get_exec_command(worktree_path: &str, inner_command: &str) -> (String, Vec<String>) {
        (
            "devcontainer".to_string(),
            vec![
                "exec".to_string(),
                "--workspace-folder".to_string(),
                worktree_path.to_string(),
                inner_command.to_string(),
            ],
        )
    }

    /// Ensure devcontainer is running (call before exec)
    pub async fn ensure_running(worktree_path: &str) -> Result<(), Error> {
        let status = Command::new("devcontainer")
            .args(["up", "--workspace-folder", worktree_path])
            .status()?;

        if !status.success() {
            return Err(Error::DevcontainerFailed);
        }
        Ok(())
    }
}
```

**Usage in terminal open:**

```rust
// In commands/terminals.rs

if use_devcontainer {
    // Ensure container is running
    DevcontainerLauncher::ensure_running(&worktree_path).await?;
    
    // Get command to exec into container
    let inner_cmd = match session_type {
        SessionType::Main => settings.default_shell.as_str(),
        SessionType::Git => settings.lazygit_path.as_str(),
    };
    let (cmd, args) = DevcontainerLauncher::get_exec_command(&worktree_path, inner_cmd);
    
    // Spawn with devcontainer exec
    pty_manager.spawn_with_command(&session_id, &worktree_path, &cmd, &args).await?;
} else {
    // Normal spawn
    pty_manager.spawn_session(&session_id, &worktree_path, session_type).await?;
}
```

### 7.6 Settings Management

**Commands:**

```rust
// src-tauri/src/commands/settings.rs

#[tauri::command]
pub async fn get_settings(
    state: State<'_, AppState>,
) -> Result<Settings, String>;

#[tauri::command]
pub async fn update_settings(
    state: State<'_, AppState>,
    settings: Settings,
) -> Result<(), String>;
```

**Settings:**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `ai_detection_enabled` | bool | true | Enable AI idle/working detection |
| `default_shell` | string | "/bin/zsh" | Shell for main terminal sessions |
| `lazygit_path` | string | "lazygit" | Path to lazygit binary |

---

## 8. Implementation Guide

### 8.1 Phase 1: Project Setup

1. Initialize Tauri project with Svelte template
2. Configure Cargo.toml dependencies
3. Set up SQLite with sqlx (compile-time checked queries)
4. Create migration and run initial schema
5. Implement AppState with connection pool

**Key dependencies (Cargo.toml):**

```toml
[dependencies]
tauri = { version = "2", features = ["devtools"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
sqlx = { version = "0.7", features = ["runtime-tokio", "sqlite"] }
tokio = { version = "1", features = ["full"] }
portable-pty = "0.8"
git2 = "0.18"
uuid = { version = "1", features = ["v4", "serde"] }
regex = "1"
thiserror = "1"
```

**Key dependencies (package.json):**

```json
{
  "devDependencies": {
    "@sveltejs/kit": "^2",
    "@tauri-apps/api": "^2",
    "svelte": "^5",
    "typescript": "^5",
    "vite": "^5"
  },
  "dependencies": {
    "@xterm/xterm": "^5",
    "@xterm/addon-fit": "^0.10",
    "@xterm/addon-webgl": "^0.18"
  }
}
```

### 8.2 Phase 2: Core Backend

1. Implement PTY manager with portable-pty
2. Implement git operations with git2
3. Create Tauri commands for repos and worktrees
4. Set up event emission for terminal output

**PTY Manager skeleton:**

```rust
// src-tauri/src/pty/manager.rs

use portable_pty::{native_pty_system, CommandBuilder, PtyPair, PtySize, PtySystem};
use std::collections::HashMap;
use std::io::{Read, Write};
use std::sync::Arc;
use tauri::{AppHandle, Manager};
use tokio::sync::{mpsc, RwLock};

pub struct PtySession {
    pub pair: PtyPair,
    pub child: Box<dyn portable_pty::Child + Send + Sync>,
    pub writer: Box<dyn Write + Send>,
}

pub struct PtyManager {
    sessions: RwLock<HashMap<String, PtySession>>,
    app_handle: AppHandle,
}

impl PtyManager {
    pub fn new(app_handle: AppHandle) -> Self {
        Self {
            sessions: RwLock::new(HashMap::new()),
            app_handle,
        }
    }

    pub async fn spawn_session(
        &self,
        session_id: &str,
        cwd: &str,
        command: Option<&str>,
    ) -> Result<(), Error> {
        let pty_system = native_pty_system();
        let pair = pty_system.openpty(PtySize {
            rows: 24,
            cols: 80,
            pixel_width: 0,
            pixel_height: 0,
        })?;

        let mut cmd = match command {
            Some(c) => {
                let mut cmd = CommandBuilder::new(c);
                cmd
            }
            None => CommandBuilder::new_default_prog(),
        };
        cmd.cwd(cwd);

        let child = pair.slave.spawn_command(cmd)?;
        let reader = pair.master.try_clone_reader()?;
        let writer = pair.master.take_writer()?;

        // Store session
        {
            let mut sessions = self.sessions.write().await;
            sessions.insert(session_id.to_string(), PtySession {
                pair,
                child,
                writer,
            });
        }

        // Spawn reader task
        let session_id_clone = session_id.to_string();
        let app_handle = self.app_handle.clone();
        tokio::spawn(async move {
            Self::read_output(reader, &session_id_clone, app_handle).await;
        });

        Ok(())
    }

    async fn read_output(
        mut reader: Box<dyn Read + Send>,
        session_id: &str,
        app_handle: AppHandle,
    ) {
        let mut buf = [0u8; 4096];
        loop {
            match reader.read(&mut buf) {
                Ok(0) => break, // EOF
                Ok(n) => {
                    let data = buf[..n].to_vec();
                    let _ = app_handle.emit(
                        &format!("terminal-output-{}", session_id),
                        data,
                    );
                }
                Err(_) => break,
            }
        }
    }

    pub async fn write(&self, session_id: &str, data: &[u8]) -> Result<(), Error> {
        let mut sessions = self.sessions.write().await;
        if let Some(session) = sessions.get_mut(session_id) {
            session.writer.write_all(data)?;
            session.writer.flush()?;
        }
        Ok(())
    }

    pub async fn resize(&self, session_id: &str, rows: u16, cols: u16) -> Result<(), Error> {
        let sessions = self.sessions.read().await;
        if let Some(session) = sessions.get(session_id) {
            session.pair.master.resize(PtySize {
                rows,
                cols,
                pixel_width: 0,
                pixel_height: 0,
            })?;
        }
        Ok(())
    }

    pub async fn close(&self, session_id: &str) -> Result<(), Error> {
        let mut sessions = self.sessions.write().await;
        if let Some(mut session) = sessions.remove(session_id) {
            // Kill process
            let _ = session.child.kill();
            let _ = session.child.wait();
        }
        Ok(())
    }
}
```

### 8.3 Phase 3: Frontend

1. Create Svelte stores with runes
2. Build Sidebar component with repo/worktree tree
3. Implement TerminalPanel with xterm.js
4. Add terminal tabs toggle (main/git)
5. Wire up Tauri command invocations

**Store example:**

```typescript
// src/lib/stores/repos.svelte.ts

import { invoke } from '@tauri-apps/api/core';
import type { RepositoryWithWorktrees, CreateRepository } from '$lib/types';

class RepoStore {
  repositories = $state<RepositoryWithWorktrees[]>([]);
  loading = $state(false);
  error = $state<string | null>(null);

  async load() {
    this.loading = true;
    this.error = null;
    try {
      this.repositories = await invoke<RepositoryWithWorktrees[]>('list_repositories');
    } catch (e) {
      this.error = String(e);
    } finally {
      this.loading = false;
    }
  }

  async add(repo: CreateRepository) {
    await invoke('add_repository', { path: repo.path, name: repo.name });
    await this.load();
  }

  async remove(repoId: string) {
    await invoke('remove_repository', { repoId });
    await this.load();
  }
}

export const repoStore = new RepoStore();
```

**Terminal component skeleton:**

```svelte
<!-- src/lib/components/TerminalPanel.svelte -->
<script lang="ts">
  import { onMount, onDestroy } from 'svelte';
  import { Terminal } from '@xterm/xterm';
  import { FitAddon } from '@xterm/addon-fit';
  import { WebglAddon } from '@xterm/addon-webgl';
  import { listen } from '@tauri-apps/api/event';
  import { invoke } from '@tauri-apps/api/core';
  import '@xterm/xterm/css/xterm.css';

  interface Props {
    sessionId: string;
  }

  let { sessionId }: Props = $props();

  let terminalEl: HTMLDivElement;
  let term: Terminal;
  let fitAddon: FitAddon;
  let unlisten: (() => void) | undefined;
  let resizeObserver: ResizeObserver | undefined;

  onMount(async () => {
    // Initialize terminal
    term = new Terminal({
      cursorBlink: true,
      fontFamily: 'Menlo, Monaco, "Courier New", monospace',
      fontSize: 14,
      theme: {
        background: '#1e1e1e',
        foreground: '#d4d4d4',
      },
    });

    // Load addons
    fitAddon = new FitAddon();
    term.loadAddon(fitAddon);

    // Try WebGL for better performance
    try {
      const webglAddon = new WebglAddon();
      term.loadAddon(webglAddon);
    } catch {
      console.warn('WebGL addon not available');
    }

    // Open terminal in DOM
    term.open(terminalEl);
    fitAddon.fit();

    // Handle user input -> send to backend
    term.onData(async (data) => {
      const bytes = Array.from(new TextEncoder().encode(data));
      await invoke('write_terminal', { sessionId, data: bytes });
    });

    // Handle backend output -> write to terminal
    unlisten = await listen<number[]>(`terminal-output-${sessionId}`, (event) => {
      term.write(new Uint8Array(event.payload));
    });

    // Handle resize
    resizeObserver = new ResizeObserver(() => {
      fitAddon.fit();
      invoke('resize_terminal', {
        sessionId,
        rows: term.rows,
        cols: term.cols,
      });
    });
    resizeObserver.observe(terminalEl);
  });

  onDestroy(() => {
    unlisten?.();
    resizeObserver?.disconnect();
    term?.dispose();
  });
</script>

<div bind:this={terminalEl} class="terminal-container"></div>

<style>
  .terminal-container {
    width: 100%;
    height: 100%;
    background: #1e1e1e;
  }
</style>
```

### 8.4 Phase 4: Polish

1. Add AI detection with feature toggle
2. Implement devcontainer integration
3. Add settings UI
4. Error handling and loading states
5. Keyboard shortcuts

### 8.5 Implementation Order

```
Week 1:
├── Project scaffolding (Tauri + Svelte)
├── SQLite setup with migrations
├── Basic AppState
└── Repository CRUD commands

Week 2:
├── PTY manager implementation
├── Git worktree operations
├── Terminal commands (open, close, write, resize)
└── Event emission for terminal output

Week 3:
├── Frontend stores
├── Sidebar component
├── Terminal panel with xterm.js
├── Terminal tabs (main/git toggle)
└── Basic end-to-end flow working

Week 4:
├── AI detection (optional feature)
├── Devcontainer integration
├── Settings UI
├── Error handling
└── Polish and testing
```

---

## 9. Performance Requirements

| Metric | Target | Implementation |
|--------|--------|----------------|
| Baseline memory | < 200MB | Tauri + system webview (not Electron) |
| Per-session overhead | < 20MB | Minimal PTY state in memory |
| Terminal latency | < 16ms | Direct PTY → event → xterm.js |
| AI detection overhead | < 2% CPU per terminal | Debounced regex, single line only |
| Startup time | < 2s | SQLite local, lazy loading |
| Max concurrent sessions | 10 | Tested with Claude Code in each |

**Optimization strategies:**

1. **xterm.js WebGL renderer** - Use for 5+ terminals
2. **Debounced AI detection** - Check every 200ms, not every output chunk
3. **Lazy worktree loading** - Only load sessions when expanding repo
4. **Event batching** - Batch rapid terminal output events
5. **SQLite WAL mode** - Better concurrent read/write performance

---

## 10. Future Considerations

These are explicitly out of scope for v1 but worth tracking:

| Feature | Complexity | Notes |
|---------|------------|-------|
| Windows support | Medium | portable-pty supports Windows, UI needs testing |
| Session persistence | Medium | Reconnect to running PTY after app restart |
| Custom AI detection patterns | Low | User-configurable regex patterns |
| Tmux integration | Medium | Alternative to built-in session management |
| Multi-window | High | Multiple app windows with different sessions |
| Remote repositories | High | SSH to remote machines, run PTY there |
| Plugin system | High | User-defined actions, integrations |

---

## Appendix A: Tauri Configuration

**File: `src-tauri/tauri.conf.json`**

```json
{
  "$schema": "https://schema.tauri.app/config/2",
  "productName": "Grove",
  "version": "0.1.0",
  "identifier": "com.grove.app",
  "build": {
    "beforeDevCommand": "npm run dev",
    "devUrl": "http://localhost:5173",
    "beforeBuildCommand": "npm run build",
    "frontendDist": "../build"
  },
  "app": {
    "withGlobalTauri": true,
    "windows": [
      {
        "title": "Grove",
        "width": 1200,
        "height": 800,
        "minWidth": 800,
        "minHeight": 600,
        "resizable": true,
        "fullscreen": false
      }
    ],
    "security": {
      "csp": null
    }
  },
  "bundle": {
    "active": true,
    "targets": "all",
    "icon": [
      "icons/32x32.png",
      "icons/128x128.png",
      "icons/128x128@2x.png",
      "icons/icon.icns",
      "icons/icon.ico"
    ]
  }
}
```

---

## Appendix B: Key File Templates

### AppState

**File: `src-tauri/src/state.rs`**

```rust
use crate::pty::PtyManager;
use sqlx::SqlitePool;
use std::sync::Arc;
use tauri::AppHandle;

pub struct AppState {
    pub db: SqlitePool,
    pub pty_manager: Arc<PtyManager>,
}

impl AppState {
    pub async fn new(app_handle: AppHandle) -> Result<Self, Box<dyn std::error::Error>> {
        // Get app data directory
        let app_dir = app_handle
            .path()
            .app_data_dir()
            .expect("Failed to get app data dir");
        std::fs::create_dir_all(&app_dir)?;

        // Initialize SQLite
        let db_path = app_dir.join("grove.db");
        let db_url = format!("sqlite:{}?mode=rwc", db_path.display());
        let db = SqlitePool::connect(&db_url).await?;

        // Run migrations
        sqlx::migrate!("./migrations").run(&db).await?;

        // Initialize PTY manager
        let pty_manager = Arc::new(PtyManager::new(app_handle));

        Ok(Self { db, pty_manager })
    }
}
```

### Main Entry Point

**File: `src-tauri/src/main.rs`**

```rust
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]

mod commands;
mod db;
mod devcontainer;
mod error;
mod git;
mod pty;
mod state;

use state::AppState;
use tauri::Manager;

fn main() {
    tauri::Builder::default()
        .setup(|app| {
            let handle = app.handle().clone();
            tauri::async_runtime::block_on(async {
                let state = AppState::new(handle)
                    .await
                    .expect("Failed to initialize app state");
                app.manage(state);
            });
            Ok(())
        })
        .invoke_handler(tauri::generate_handler![
            commands::repos::add_repository,
            commands::repos::remove_repository,
            commands::repos::list_repositories,
            commands::repos::refresh_repository,
            commands::worktrees::create_worktree,
            commands::worktrees::delete_worktree,
            commands::worktrees::list_worktrees,
            commands::terminals::open_terminal,
            commands::terminals::close_terminal,
            commands::terminals::write_terminal,
            commands::terminals::resize_terminal,
            commands::terminals::get_active_sessions,
            commands::settings::get_settings,
            commands::settings::update_settings,
        ])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

---

## Appendix C: UI Wireframe

```
┌────────────────────────────────────────────────────────────────────────────┐
│  Grove                                                    [_] [□] [×]      │
├────────────────────────────────────────────────────────────────────────────┤
│ ┌──────────────────┐ ┌───────────────────────────────────────────────────┐ │
│ │ ≡ Repositories   │ │ ┌─────────────────────────────────────────────┐   │ │
│ │                  │ │ │  [Main Terminal]  [Git]                     │   │ │
│ │ ▼ my-project     │ │ ├─────────────────────────────────────────────┤   │ │
│ │   ├ feature-auth │ │ │ $ claude-code                               │   │ │
│ │   │  ● working   │ │ │                                             │   │ │
│ │   ├ feature-api  │ │ │ Claude Code v1.2.3                          │   │ │
│ │   │  ○ idle      │ │ │ Working directory: ~/projects/feature-auth  │   │ │
│ │   └ bugfix-login │ │ │                                             │   │ │
│ │      ○ idle      │ │ │ > What would you like to do?                │   │ │
│ │                  │ │ │ █                                           │   │ │
│ │ ▶ other-repo     │ │ │                                             │   │ │
│ │                  │ │ │                                             │   │ │
│ │                  │ │ │                                             │   │ │
│ │ ─────────────────│ │ │                                             │   │ │
│ │ [+ Add Repo]     │ │ │                                             │   │ │
│ │                  │ │ └─────────────────────────────────────────────┘   │ │
│ │ ⚙ Settings       │ │                                                   │ │
│ └──────────────────┘ └───────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────────────────┘

Legend:
● = working (AI actively processing)
○ = idle (waiting for input)
▼ = expanded repository
▶ = collapsed repository
```

---

## Appendix D: Error Handling

**File: `src-tauri/src/error.rs`**

```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum AppError {
    #[error("Database error: {0}")]
    Database(#[from] sqlx::Error),

    #[error("Git error: {0}")]
    Git(#[from] git2::Error),

    #[error("PTY error: {0}")]
    Pty(String),

    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),

    #[error("Repository not found: {0}")]
    RepoNotFound(String),

    #[error("Worktree not found: {0}")]
    WorktreeNotFound(String),

    #[error("Session not found: {0}")]
    SessionNotFound(String),

    #[error("Invalid path: {0}")]
    InvalidPath(String),

    #[error("Not a git repository: {0}")]
    NotGitRepo(String),

    #[error("Devcontainer failed: {0}")]
    DevcontainerFailed(String),

    #[error("Worktree has active sessions")]
    WorktreeHasActiveSessions,
}

// Convert to string for Tauri command returns
impl From<AppError> for String {
    fn from(error: AppError) -> Self {
        error.to_string()
    }
}
```

---

*End of PRD*
