# Design: Disk Space Reservation for Lock Files

## Problem

When the rest-server's underlying filesystem fills up completely, restic clients can no longer create lock files. Lock files are essential for coordinating concurrent access — without them, backups hang or fail in confusing ways. We need to guarantee that lock file creation always succeeds, even when the disk is nearly full.

## Key Insight: Locks Are Identifiable by URL Path

Restic's REST API uses well-defined URL paths. The `BlobPathRE` in `repo/repo.go` matches:

```
/data/<64-hex-id>
/index/<64-hex-id>
/keys/<64-hex-id>
/locks/<64-hex-id>
/snapshots/<64-hex-id>
```

Even though the file **content** is encrypted, the object **type** (including `locks`) is encoded in the URL path and is always available in `repo.Handler.saveBlob()` as `objectType`. No content inspection is needed. This means we can selectively allow or deny writes based on whether the target is a lock file.

The existing append-only mode already exploits this — see `deleteBlob()` in `repo/repo.go`:

```go
if h.opt.AppendOnly && objectType != "locks" {
    httpDefaultError(w, http.StatusForbidden)
    return
}
```

## Design Overview

Introduce a **disk space reservation** system that:

1. Checks real filesystem free space (via `statfs`) before each write.
2. Maintains a configurable reserve threshold (default: 100 MiB).
3. Blocks non-lock writes when free space drops below the reserve.
4. Always allows lock file writes (they are small — typically 300-500 bytes encrypted).

```
                          ┌─────────────────────────┐
                          │  Incoming POST request   │
                          └────────────┬──────────────┘
                                       │
                                       ▼
                              ┌────────────────┐
                              │ Parse URL path  │
                              │ extract objType │
                              └───────┬────────┘
                                      │
                              ┌───────▼────────┐
                              │ objType == lock?│
                              └──┬──────────┬───┘
                              yes│          │no
                                 │          ▼
                                 │   ┌──────────────────┐
                                 │   │ freeSpace < reserve│
                                 │   └──┬────────────┬───┘
                                 │   yes│            │no
                                 │      ▼            │
                                 │  Return 507       │
                                 │  Insufficient     │
                                 │  Storage          │
                                 │                   │
                                 ▼                   ▼
                           ┌─────────────────────────────┐
                           │   Proceed with write         │
                           └─────────────────────────────┘
```

## Detailed Design

### 1. New type: `DiskReserve`

Located in a new file `quota/disk_reserve.go`:

```go
package quota

import (
    "fmt"
    "log"
    "net/http"
    "syscall"
    "sync/atomic"
    "time"
)

const (
    DefaultReserveBytes int64 = 100 * 1024 * 1024 // 100 MiB
    // How often we refresh the cached free-space value.
    // statfs is cheap, but we don't need per-request precision.
    diskCheckInterval = 5 * time.Second
)

// DiskReserve enforces a minimum free-space reservation on the filesystem.
// Non-lock writes are rejected when free space falls below the threshold.
type DiskReserve struct {
    path         string // any path on the target filesystem (e.g. the data dir)
    reserveBytes int64

    // Cached free space value, refreshed periodically.
    cachedFree int64 // accessed atomically
    lastCheck  atomic.Int64 // unix nano timestamp of last statfs call
}

// NewDiskReserve creates a DiskReserve for the filesystem containing path.
func NewDiskReserve(path string, reserveBytes int64) *DiskReserve {
    if reserveBytes <= 0 {
        reserveBytes = DefaultReserveBytes
    }
    dr := &DiskReserve{
        path:         path,
        reserveBytes: reserveBytes,
    }
    // Prime the cache
    dr.refreshFreeSpace()
    return dr
}
```

### 2. Checking filesystem free space

Use `syscall.Statfs` (Linux/macOS) or the `golang.org/x/sys` package. The relevant field is `Bavail * Bsize` (blocks available to unprivileged users × block size).

```go
// refreshFreeSpace calls statfs and updates the cached value.
func (dr *DiskReserve) refreshFreeSpace() {
    var stat syscall.Statfs_t
    if err := syscall.Statfs(dr.path, &stat); err != nil {
        log.Printf("WARNING: statfs(%q) failed: %v", dr.path, err)
        return
    }
    free := int64(stat.Bavail) * int64(stat.Bsize)
    atomic.StoreInt64(&dr.cachedFree, free)
    dr.lastCheck.Store(time.Now().UnixNano())
}

// FreeSpace returns the (possibly cached) free space on the filesystem.
func (dr *DiskReserve) FreeSpace() int64 {
    // Refresh if stale
    last := dr.lastCheck.Load()
    if time.Since(time.Unix(0, last)) > diskCheckInterval {
        dr.refreshFreeSpace()
    }
    return atomic.LoadInt64(&dr.cachedFree)
}
```

### 3. Gate function for write requests

```go
// AllowWrite checks whether a write should be permitted.
// objectType is the restic object type from the URL path (e.g. "data", "locks").
// Returns (allowed bool, httpStatus int).
func (dr *DiskReserve) AllowWrite(objectType string) (bool, int) {
    if dr == nil {
        return true, 0 // feature disabled
    }

    // Lock writes are always allowed — that's the whole point of the reserve.
    if objectType == "locks" {
        return true, 0
    }

    free := dr.FreeSpace()
    if free < dr.reserveBytes {
        log.Printf("Disk reserve active: %d bytes free < %d reserve, rejecting %s write",
            free, dr.reserveBytes, objectType)
        return false, http.StatusInsufficientStorage
    }

    return true, 0
}
```

### 4. Integration point: `repo.Handler.saveBlob()`

The check is injected early in `saveBlob()` in `repo/repo.go`, right after the object type is determined and before any file I/O:

```go
func (h *Handler) saveBlob(w http.ResponseWriter, r *http.Request) {
    objectType, objectID := h.getObject(r.URL.Path)
    if objectType == "" || objectID == "" {
        // ... existing error handling ...
        return
    }

    // NEW: Check disk reserve before proceeding with write
    if h.opt.DiskReserve != nil {
        if allowed, code := h.opt.DiskReserve.AllowWrite(objectType); !allowed {
            httpDefaultError(w, code)
            return
        }
    }

    // ... rest of existing saveBlob logic ...
}
```

Similarly, `saveConfig()` should also check the reserve (config is not a lock):

```go
func (h *Handler) saveConfig(w http.ResponseWriter, r *http.Request) {
    // NEW: Check disk reserve
    if h.opt.DiskReserve != nil {
        if allowed, code := h.opt.DiskReserve.AllowWrite("config"); !allowed {
            httpDefaultError(w, code)
            return
        }
    }
    // ... existing logic ...
}
```

### 5. Passing `DiskReserve` through the stack

Add to `repo.Options`:

```go
type Options struct {
    // ... existing fields ...
    DiskReserve *quota.DiskReserve
}
```

Add to `restserver.Server` (in `handlers.go`):

```go
type Server struct {
    // ... existing fields ...
    DiskReserveSize int64 // CLI: --disk-reserve (bytes), 0 = disabled
    diskReserve     *quota.DiskReserve
}
```

Wire it up in `NewHandler()` in `mux.go`:

```go
func NewHandler(server *Server) (http.Handler, error) {
    // ... existing code ...

    if server.DiskReserveSize > 0 {
        server.diskReserve = quota.NewDiskReserve(server.Path, server.DiskReserveSize)
        log.Printf("Disk reserve enabled: %d MiB reserved for lock files",
            server.DiskReserveSize / (1024*1024))
    }

    // ... existing code ...
}
```

And pass it through in `Server.ServeHTTP()`:

```go
opt := repo.Options{
    // ... existing fields ...
    DiskReserve: s.diskReserve,
}
```

### 6. CLI flag

In `cmd/rest-server/main.go`:

```go
flags.Int64Var(&rv.Server.DiskReserveSize, "disk-reserve",
    100*1024*1024,
    "minimum free disk space (in bytes) to reserve for lock files; "+
        "non-lock writes are rejected when free space drops below this "+
        "(0 to disable, default 100 MiB)")
```

**Note:** The default is 100 MiB *enabled by default*. This is a safe default — 100 MiB is trivial on any real disk. Operators can set `--disk-reserve=0` to disable.

### 7. Platform considerations

`syscall.Statfs` works on Linux and macOS. For Windows, `syscall.Statfs_t` does not exist. Create platform-specific files:

- `quota/disk_reserve_unix.go` (build tag `!windows`) — uses `syscall.Statfs`
- `quota/disk_reserve_windows.go` — uses `golang.org/x/sys/windows.GetDiskFreeSpaceEx`

```go
// disk_reserve_unix.go
//go:build !windows

package quota

import "syscall"

func getFreeDiskSpace(path string) (int64, error) {
    var stat syscall.Statfs_t
    if err := syscall.Statfs(path, &stat); err != nil {
        return 0, err
    }
    return int64(stat.Bavail) * int64(stat.Bsize), nil
}
```

```go
// disk_reserve_windows.go
//go:build windows

package quota

import "golang.org/x/sys/windows"

func getFreeDiskSpace(path string) (int64, error) {
    var free, total, totalFree uint64
    pathPtr, err := windows.UTF16PtrFromString(path)
    if err != nil {
        return 0, err
    }
    err = windows.GetDiskFreeSpaceEx(pathPtr, &free, &total, &totalFree)
    if err != nil {
        return 0, err
    }
    return int64(free), nil
}
```

Then `DiskReserve.refreshFreeSpace()` simply calls `getFreeDiskSpace(dr.path)`.

### 8. Interaction with existing `--max-size` quota

The disk reserve and `--max-size` are independent, complementary mechanisms:

| Mechanism | What it checks | Protects against |
|-----------|---------------|-----------------|
| `--max-size` | Tracked repo size in memory | One repo consuming all space |
| `--disk-reserve` | Real filesystem free space | Disk filling from any cause |

Both checks run. A write must pass **both** to proceed. The disk reserve is a safety net — it catches situations that `--max-size` cannot (e.g., other processes writing to the same filesystem, size tracking drift, multiple repos).

### 9. Observability

Add a Prometheus gauge for visibility:

```go
var metricDiskFreeBytes = prometheus.NewGauge(prometheus.GaugeOpts{
    Name: "rest_server_disk_free_bytes",
    Help: "Free disk space in bytes on the data volume",
})

var metricDiskReserveActive = prometheus.NewGauge(prometheus.GaugeOpts{
    Name: "rest_server_disk_reserve_active",
    Help: "1 if disk reserve is currently blocking non-lock writes, 0 otherwise",
})
```

Update these in `refreshFreeSpace()`.

### 10. Testing strategy

1. **Unit tests** for `DiskReserve.AllowWrite()` with mocked free space values:
   - Free space above reserve → all writes allowed
   - Free space below reserve → only lock writes allowed
   - Nil receiver → all writes allowed (feature disabled)

2. **Integration test** using a tmpfs with a small size limit:
   ```bash
   mount -t tmpfs -o size=10M tmpfs /tmp/test-reserve
   ```
   Fill it up, verify that lock writes succeed while data writes return 507.

3. **Existing tests** should continue to pass unchanged (disk reserve is opt-in and defaults to off in tests).

### 11. Summary of files changed/created

| File | Change |
|------|--------|
| `quota/disk_reserve.go` | **New** — `DiskReserve` type, `AllowWrite()`, caching |
| `quota/disk_reserve_unix.go` | **New** — `getFreeDiskSpace()` via `syscall.Statfs` |
| `quota/disk_reserve_windows.go` | **New** — `getFreeDiskSpace()` via Windows API |
| `quota/disk_reserve_test.go` | **New** — Unit tests |
| `repo/repo.go` | **Modified** — Add `DiskReserve` to `Options`, check in `saveBlob()` and `saveConfig()` |
| `handlers.go` | **Modified** — Add `DiskReserveSize` field to `Server`, pass through to `repo.Options` |
| `mux.go` | **Modified** — Initialize `DiskReserve` in `NewHandler()` |
| `cmd/rest-server/main.go` | **Modified** — Add `--disk-reserve` flag |
| `metrics.go` | **Modified** — Add free-space and reserve-active gauges |
