# Design: Per-User / Per-Repo Quotas

## Problem

The existing `--max-size` flag enforces a single global size limit across the entire data directory. There is no way to limit how much space an individual user or repository can consume. A single user or repo can fill the entire allocation, starving others.

We need a simple, file-based quota system that allows operators to set per-user and/or per-repo size limits.

## Current Architecture

### How users and repos map to paths

The URL structure is: `/<folder1>/<folder2>/<objectType>/<objectID>`

Where `folder1/folder2` is the repo sub-path (up to `MaxFolderDepth = 2` levels). With `--private-repos`, `folder1` **must** match the authenticated username.

On disk, repos live at:
```
<data-dir>/<folder1>/<folder2>/data/
<data-dir>/<folder1>/<folder2>/locks/
<data-dir>/<folder1>/<folder2>/index/
...
```

Example with `--private-repos`:
```
/srv/restic/alice/laptop/data/...    ← user "alice", repo "laptop"
/srv/restic/alice/desktop/data/...   ← user "alice", repo "desktop"
/srv/restic/bob/data/...             ← user "bob", single repo
```

### Existing quota system

`quota.Manager` (in `quota/quota.go`) tracks a single `repoSize int64` counter for the **entire** data directory:

- Initialized via `tallySize()` — walks the whole tree.
- `WrapWriter()` wraps each write, checks `repoSize + writeLen > maxRepoSize`.
- `IncUsage()` atomically adjusts the counter.
- Passed through `repo.Options.QuotaManager` to every `repo.Handler`.

This is a good foundation but needs to be extended to track per-subject (user or repo) usage.

## Design Overview

```
 ┌──────────────────────────────────────────────────────┐
 │                   quota.toml                         │
 │                                                      │
 │  [users.alice]                                       │
 │  max_size = "50G"                                    │
 │                                                      │
 │  [users.bob]                                         │
 │  max_size = "100G"                                   │
 │                                                      │
 │  [repos."alice/laptop"]                              │
 │  max_size = "20G"                                    │
 │                                                      │
 │  [default]                                           │
 │  user_max_size = "10G"                               │
 │  repo_max_size = "5G"                                │
 └──────────────────────────────────────────────────────┘
           │
           │ parsed at startup, reloaded on SIGHUP
           ▼
 ┌──────────────────────────────────────────────────────┐
 │            quota.MultiManager                        │
 │                                                      │
 │  userUsage  map[string]*int64  (atomic counters)     │
 │  repoUsage  map[string]*int64  (atomic counters)     │
 │  userLimits map[string]int64                         │
 │  repoLimits map[string]int64                         │
 │  defaultUserLimit int64                              │
 │  defaultRepoLimit int64                              │
 │  globalLimit      int64   (existing --max-size)      │
 └──────────────────────────────────────────────────────┘
           │
           │ called per-request with (username, repoPath)
           ▼
 ┌──────────────────────────────────────────────────────┐
 │       AllowWrite(username, repoPath, size)           │
 │                                                      │
 │  1. Check global limit (existing behavior)           │
 │  2. Check user limit for username                    │
 │  3. Check repo limit for repoPath                   │
 │  All three must pass.                                │
 └──────────────────────────────────────────────────────┘
```

## Detailed Design

### 1. Quota configuration file format

Use a simple TOML file. TOML is already a reasonable choice for Go projects and requires only a lightweight dependency (or could use a simple custom parser). However, to keep dependencies minimal, we can use a simpler plain-text format instead.

**Option A: Simple line-based format** (recommended for simplicity)

File: `<data-dir>/.quota` (or specified via `--quota-file`)

```
# Per-user quotas (sum of all repos owned by this user)
user:alice    50G
user:bob      100G

# Per-repo quotas (specific repo path)
repo:alice/laptop   20G
repo:alice/desktop  30G

# Default limits (applied when no specific entry exists)
default:user  10G
default:repo  5G
```

Rules:
- Lines starting with `#` are comments.
- Empty lines are ignored.
- Format: `<type>:<key> <size>` separated by whitespace.
- Sizes support suffixes: `K`, `M`, `G`, `T` (powers of 1024).
- The file is re-read on `SIGHUP` (same pattern as htpasswd).

**Option B: TOML format** (more structured, needs dependency)

```toml
[default]
user_max_size = "10G"
repo_max_size = "5G"

[users.alice]
max_size = "50G"

[repos."alice/laptop"]
max_size = "20G"
```

**Recommendation:** Option A — a simple line-based format. It's trivial to parse, needs no dependencies, is easy to edit with `echo >>`, and follows the precedent of `.htpasswd` already used by the project.

### 2. Quota data structures

New file: `quota/multi_manager.go`

```go
package quota

import (
    "fmt"
    "sync"
    "sync/atomic"
)

// SubjectQuota tracks usage and limits for one subject (user or repo).
type SubjectQuota struct {
    Limit int64
    Used  int64 // accessed atomically
}

// MultiManager extends the existing quota system with per-user and per-repo limits.
type MultiManager struct {
    mu sync.RWMutex

    // Per-subject tracking
    userQuotas map[string]*SubjectQuota // key: username
    repoQuotas map[string]*SubjectQuota // key: repo path ("alice/laptop")

    // Defaults applied when no specific entry exists
    defaultUserLimit int64 // 0 = no default limit
    defaultRepoLimit int64 // 0 = no default limit

    // The existing global manager (may be nil if --max-size not set)
    globalManager *Manager

    // Base path for tallying on-disk usage
    basePath string

    // Path to config file for reloads
    configPath string
}
```

### 3. Initialization: tallying per-subject usage at startup

At startup, `MultiManager` walks the data directory **once** and attributes each file's size to both its user and its repo:

```go
func (mm *MultiManager) tallyUsage() error {
    // Walk the data directory. The directory structure is:
    //   <basePath>/<user>/<repo>/<objectType>/...
    //   <basePath>/<user>/<objectType>/...   (single-level repo)
    //
    // We identify repo roots by the presence of a "data" subdirectory.

    entries, err := os.ReadDir(mm.basePath)
    if err != nil {
        return err
    }

    for _, entry := range entries {
        if !entry.IsDir() || strings.HasPrefix(entry.Name(), ".") {
            continue // skip files and hidden dirs (.htpasswd, etc.)
        }
        username := entry.Name()
        userPath := filepath.Join(mm.basePath, username)

        // Is this itself a repo? (has "data" subdir)
        if isRepoDir(userPath) {
            size, _ := tallySize(userPath)
            mm.setUsage(username, username, size)
            continue
        }

        // Otherwise, look one level deeper for sub-repos
        subEntries, err := os.ReadDir(userPath)
        if err != nil {
            continue
        }
        for _, sub := range subEntries {
            if !sub.IsDir() {
                continue
            }
            repoPath := filepath.Join(userPath, sub.Name())
            repoKey := username + "/" + sub.Name()
            if isRepoDir(repoPath) {
                size, _ := tallySize(repoPath)
                mm.addUsage(username, repoKey, size)
            }
        }
    }
    return nil
}

// isRepoDir checks if a directory looks like a restic repo
// by checking for the presence of standard subdirectories.
func isRepoDir(path string) bool {
    for _, subdir := range []string{"data", "index", "keys", "locks", "snapshots"} {
        info, err := os.Stat(filepath.Join(path, subdir))
        if err == nil && info.IsDir() {
            return true
        }
    }
    return false
}
```

### 4. Checking quotas on write

The core check function:

```go
// AllowWrite checks whether a write of `size` bytes is permitted for the
// given user and repo. Returns (allowed, httpStatusCode).
// A size of -1 means "unknown" (check will rely on writer wrapper).
func (mm *MultiManager) AllowWrite(username, repoPath string, contentLength int64) (bool, int) {
    if mm == nil {
        return true, 0
    }

    mm.mu.RLock()
    defer mm.mu.RUnlock()

    // 1. Check per-repo limit
    if limit := mm.getRepoLimit(repoPath); limit > 0 && contentLength > 0 {
        used := mm.getRepoUsed(repoPath)
        if used+contentLength > limit {
            return false, http.StatusInsufficientStorage
        }
    }

    // 2. Check per-user limit
    if limit := mm.getUserLimit(username); limit > 0 && contentLength > 0 {
        used := mm.getUserUsed(username)
        if used+contentLength > limit {
            return false, http.StatusInsufficientStorage
        }
    }

    return true, 0
}

// getRepoLimit returns the limit for a specific repo, falling back to the default.
func (mm *MultiManager) getRepoLimit(repoPath string) int64 {
    if q, ok := mm.repoQuotas[repoPath]; ok {
        return q.Limit
    }
    return mm.defaultRepoLimit
}

// getUserLimit returns the limit for a specific user, falling back to the default.
func (mm *MultiManager) getUserLimit(username string) int64 {
    if q, ok := mm.userQuotas[username]; ok {
        return q.Limit
    }
    return mm.defaultUserLimit
}
```

### 5. Wrapping writers for streaming enforcement

Similar to the existing `maxSizeWriter`, but updating per-user and per-repo counters:

```go
type multiQuotaWriter struct {
    io.Writer
    mm       *MultiManager
    username string
    repoPath string
}

func (w *multiQuotaWriter) Write(p []byte) (n int, err error) {
    size := int64(len(p))

    // Check per-repo limit
    if limit := w.mm.getRepoLimit(w.repoPath); limit > 0 {
        used := w.mm.getRepoUsed(w.repoPath)
        if used+size > limit {
            return 0, fmt.Errorf("repo %q has reached its quota (%d bytes)",
                w.repoPath, limit)
        }
    }

    // Check per-user limit
    if limit := w.mm.getUserLimit(w.username); limit > 0 {
        used := w.mm.getUserUsed(w.username)
        if used+size > limit {
            return 0, fmt.Errorf("user %q has reached their quota (%d bytes)",
                w.username, limit)
        }
    }

    n, err = w.Writer.Write(p)
    if n > 0 {
        w.mm.IncUsage(w.username, w.repoPath, int64(n))
    }
    return n, err
}
```

### 6. Threading user/repo context into the write path

Currently, `repo.Handler` doesn't know the username or the repo's folder path. We need to pass this context through.

**Approach: Add fields to `repo.Options`**

```go
type Options struct {
    // ... existing fields ...

    // Per-request context for quota tracking
    // Set by Server.ServeHTTP before creating the Handler.
    Username string
    RepoPath string // e.g. "alice/laptop"
    MultiQuotaManager *quota.MultiManager
}
```

In `Server.ServeHTTP()` (in `handlers.go`), these are already available:

```go
func (s *Server) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    username, ok := s.checkAuth(r)
    // ...
    folderPath, remainder := splitURLPath(r.URL.Path, MaxFolderDepth)
    // ...

    opt := repo.Options{
        // ... existing ...
        Username:          username,
        RepoPath:          strings.Join(folderPath, "/"),
        MultiQuotaManager: s.multiQuotaManager,
    }
    // ...
}
```

In `repo.Handler.saveBlob()`, the quota check becomes:

```go
func (h *Handler) saveBlob(w http.ResponseWriter, r *http.Request) {
    // ... existing objectType/objectID parsing ...

    // Check per-user/per-repo quotas
    if h.opt.MultiQuotaManager != nil {
        contentLen, _ := strconv.ParseInt(r.Header.Get("Content-Length"), 10, 64)
        if allowed, code := h.opt.MultiQuotaManager.AllowWrite(
            h.opt.Username, h.opt.RepoPath, contentLen); !allowed {
            httpDefaultError(w, code)
            return
        }
    }

    // ... existing write logic ...

    // When wrapping the writer for streaming enforcement:
    outFile, errCode, err := h.wrapFileWriter(r, tf)
    // Also wrap for multi-quota if enabled:
    if h.opt.MultiQuotaManager != nil {
        outFile = h.opt.MultiQuotaManager.WrapWriter(
            outFile, h.opt.Username, h.opt.RepoPath)
    }

    // ... rest of existing logic ...
}
```

### 7. Adjusting counters on delete

In `deleteBlob()`, we already compute the size. Decrement the per-user/per-repo counters:

```go
func (h *Handler) deleteBlob(w http.ResponseWriter, r *http.Request) {
    // ... existing code that gets `size` ...

    if err := os.Remove(path); err != nil {
        // ... existing error handling ...
        return
    }

    // Decrement global quota (existing)
    h.incrementRepoSpaceUsage(-size)

    // Decrement per-user/per-repo quotas (new)
    if h.opt.MultiQuotaManager != nil && size > 0 {
        h.opt.MultiQuotaManager.IncUsage(h.opt.Username, h.opt.RepoPath, -size)
    }

    h.sendMetric(objectType, BlobDelete, uint64(size))
}
```

### 8. Parsing the quota configuration file

```go
// ParseQuotaFile reads and parses a quota configuration file.
func ParseQuotaFile(path string) (*QuotaConfig, error) {
    f, err := os.Open(path)
    if err != nil {
        return nil, err
    }
    defer f.Close()

    cfg := &QuotaConfig{
        UserLimits: make(map[string]int64),
        RepoLimits: make(map[string]int64),
    }

    scanner := bufio.NewScanner(f)
    lineNo := 0
    for scanner.Scan() {
        lineNo++
        line := strings.TrimSpace(scanner.Text())
        if line == "" || strings.HasPrefix(line, "#") {
            continue
        }

        fields := strings.Fields(line)
        if len(fields) != 2 {
            return nil, fmt.Errorf("line %d: expected '<type>:<key> <size>', got %q", lineNo, line)
        }

        size, err := parseSize(fields[1])
        if err != nil {
            return nil, fmt.Errorf("line %d: invalid size %q: %v", lineNo, fields[1], err)
        }

        typeParts := strings.SplitN(fields[0], ":", 2)
        if len(typeParts) != 2 {
            return nil, fmt.Errorf("line %d: expected '<type>:<key>', got %q", lineNo, fields[0])
        }

        switch typeParts[0] {
        case "user":
            cfg.UserLimits[typeParts[1]] = size
        case "repo":
            cfg.RepoLimits[typeParts[1]] = size
        case "default":
            switch typeParts[1] {
            case "user":
                cfg.DefaultUserLimit = size
            case "repo":
                cfg.DefaultRepoLimit = size
            default:
                return nil, fmt.Errorf("line %d: unknown default type %q", lineNo, typeParts[1])
            }
        default:
            return nil, fmt.Errorf("line %d: unknown quota type %q", lineNo, typeParts[0])
        }
    }

    return cfg, scanner.Err()
}

// parseSize parses a human-readable size string like "50G", "100M", "1T".
func parseSize(s string) (int64, error) {
    s = strings.TrimSpace(s)
    if len(s) == 0 {
        return 0, fmt.Errorf("empty size")
    }

    multiplier := int64(1)
    suffix := s[len(s)-1]
    switch suffix {
    case 'K', 'k':
        multiplier = 1024
        s = s[:len(s)-1]
    case 'M', 'm':
        multiplier = 1024 * 1024
        s = s[:len(s)-1]
    case 'G', 'g':
        multiplier = 1024 * 1024 * 1024
        s = s[:len(s)-1]
    case 'T', 't':
        multiplier = 1024 * 1024 * 1024 * 1024
        s = s[:len(s)-1]
    }

    n, err := strconv.ParseInt(s, 10, 64)
    if err != nil {
        return 0, err
    }
    return n * multiplier, nil
}
```

### 9. Hot-reloading on SIGHUP

Follow the same pattern as `htpasswd.go` — reload on SIGHUP:

```go
func (mm *MultiManager) watchForReload() {
    c := make(chan os.Signal, 1)
    signal.Notify(c, syscall.SIGHUP)
    for range c {
        if err := mm.Reload(); err != nil {
            log.Printf("ERROR: failed to reload quota config: %v", err)
        } else {
            log.Printf("Reloaded quota config from %s", mm.configPath)
        }
    }
}

func (mm *MultiManager) Reload() error {
    cfg, err := ParseQuotaFile(mm.configPath)
    if err != nil {
        return err
    }

    mm.mu.Lock()
    defer mm.mu.Unlock()

    // Update limits (usage counters are preserved)
    mm.defaultUserLimit = cfg.DefaultUserLimit
    mm.defaultRepoLimit = cfg.DefaultRepoLimit

    // Update/add user limits
    for user, limit := range cfg.UserLimits {
        if q, exists := mm.userQuotas[user]; exists {
            q.Limit = limit
        } else {
            mm.userQuotas[user] = &SubjectQuota{Limit: limit}
        }
    }

    // Update/add repo limits
    for repo, limit := range cfg.RepoLimits {
        if q, exists := mm.repoQuotas[repo]; exists {
            q.Limit = limit
        } else {
            mm.repoQuotas[repo] = &SubjectQuota{Limit: limit}
        }
    }

    return nil
}
```

### 10. CLI integration

In `cmd/rest-server/main.go`:

```go
flags.StringVar(&rv.Server.QuotaFile, "quota-file", "",
    "path to quota configuration file for per-user/per-repo limits "+
        "(default: disabled)")
```

In `Server` struct:

```go
type Server struct {
    // ... existing fields ...
    QuotaFile         string
    multiQuotaManager *quota.MultiManager
}
```

In `NewHandler()`:

```go
if server.QuotaFile != "" {
    log.Printf("Loading quota configuration from %s", server.QuotaFile)
    mm, err := quota.NewMultiManager(server.Path, server.QuotaFile)
    if err != nil {
        return nil, fmt.Errorf("failed to load quota config: %v", err)
    }
    server.multiQuotaManager = mm
    log.Printf("Per-user/per-repo quotas enabled")
}
```

### 11. Interaction with existing `--max-size` and disk reservation

All three quota mechanisms are **independent layers**. A write must pass all active checks:

```
Write request
    │
    ├── 1. Disk reserve check (Issue 1)     → 507 if disk too full (except locks)
    │
    ├── 2. Global --max-size check          → 507 if global quota exceeded
    │
    ├── 3. Per-user quota check             → 507 if user quota exceeded
    │
    └── 4. Per-repo quota check             → 507 if repo quota exceeded
    │
    ▼
  Allowed → proceed with write
```

If `--max-size` is set **and** `--quota-file` is set, both apply. The global limit acts as a ceiling; per-user/per-repo limits subdivide within it.

### 12. Relationship between user quotas and repo quotas

- **User quota** = total of **all** repos owned by that user.
- **Repo quota** = limit for a **single** repo.
- A user with a 50G quota who has three repos (20G + 15G + 10G = 45G used) has 5G remaining across all repos combined.
- An individual repo can have its own lower limit — e.g., repo `alice/laptop` capped at 20G even though user `alice` has 50G total.

Both can apply simultaneously. If user `alice` has 49G used overall but `alice/desktop` only has 5G of a 30G repo limit, a 2G write to `alice/desktop` would fail the user check (49+2 > 50) despite passing the repo check.

### 13. Example configuration

```
# /srv/restic/.quota
#
# Default limits for users/repos without specific entries
default:user  50G
default:repo  25G

# Power users with higher limits
user:alice    200G
user:ci-bot   500G

# Specific repo overrides
repo:alice/photos     100G
repo:ci-bot/nightly   50G

# Restrict a user to less than the default
user:intern   5G
```

### 14. Prometheus metrics

```go
var metricUserQuotaUsedBytes = prometheus.NewGaugeVec(
    prometheus.GaugeOpts{
        Name: "rest_server_user_quota_used_bytes",
        Help: "Current space used by user",
    },
    []string{"user"},
)

var metricUserQuotaLimitBytes = prometheus.NewGaugeVec(
    prometheus.GaugeOpts{
        Name: "rest_server_user_quota_limit_bytes",
        Help: "Quota limit for user",
    },
    []string{"user"},
)

var metricRepoQuotaUsedBytes = prometheus.NewGaugeVec(
    prometheus.GaugeOpts{
        Name: "rest_server_repo_quota_used_bytes",
        Help: "Current space used by repo",
    },
    []string{"repo"},
)

var metricRepoQuotaLimitBytes = prometheus.NewGaugeVec(
    prometheus.GaugeOpts{
        Name: "rest_server_repo_quota_limit_bytes",
        Help: "Quota limit for repo",
    },
    []string{"repo"},
)
```

These can be updated periodically or on each write, enabling Grafana dashboards and alerting on quota usage.

### 15. Testing strategy

1. **Unit tests for `ParseQuotaFile()`**: valid files, edge cases (empty, comments only, bad syntax, unknown types, invalid sizes).

2. **Unit tests for `MultiManager.AllowWrite()`**:
   - No limits configured → always allow
   - User at limit → reject
   - Repo at limit → reject
   - User below limit but repo at limit → reject
   - Default limits applied when no specific entry
   - Zero-length writes always allowed

3. **Unit tests for `parseSize()`**: all suffixes, plain bytes, edge cases.

4. **Integration tests**: extend `createTestHandler` to accept a quota config, verify that writes are rejected when limits are reached and that counters update correctly on write and delete.

5. **SIGHUP reload test**: write config, create manager, modify config, send SIGHUP, verify new limits are active.

### 16. Summary of files changed/created

| File | Change |
|------|--------|
| `quota/multi_manager.go` | **New** — `MultiManager`, `SubjectQuota`, `AllowWrite()`, `WrapWriter()`, `IncUsage()`, tallying |
| `quota/config.go` | **New** — `ParseQuotaFile()`, `parseSize()`, `QuotaConfig` |
| `quota/config_test.go` | **New** — Tests for parsing |
| `quota/multi_manager_test.go` | **New** — Tests for quota enforcement |
| `repo/repo.go` | **Modified** — Add `Username`, `RepoPath`, `MultiQuotaManager` to `Options`; check in `saveBlob()`, `saveConfig()`, `deleteBlob()` |
| `handlers.go` | **Modified** — Add `QuotaFile` to `Server`, pass `Username`/`RepoPath`/`MultiQuotaManager` through to `repo.Options` |
| `mux.go` | **Modified** — Initialize `MultiManager` in `NewHandler()` |
| `cmd/rest-server/main.go` | **Modified** — Add `--quota-file` flag |
| `metrics.go` | **Modified** — Add per-user/per-repo gauge metrics |

### 17. Migration path from `--max-size`

The existing `--max-size` flag and `quota.Manager` remain fully functional and unchanged. The new `--quota-file` is purely additive. Operators can:

1. Use `--max-size` alone (existing behavior, unchanged).
2. Use `--quota-file` alone (per-user/per-repo only, no global cap).
3. Use both (global cap + per-user/per-repo subdivisions).

No breaking changes. No migration required.
