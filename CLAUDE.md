# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

tmuxwatch is a Charmbracelet-powered TUI dashboard that monitors all tmux sessions, windows, and panes in real time. It's built with Bubble Tea (v2), BubbleZone for mouse handling, and wraps the tmux binary for snapshot capture.

**Critical requirement**: tmuxwatch must always run inside a tmux session. The `gorunfresh` helper script enforces this by default unless `TMUXWATCH_FORCE_TMUX=0`.

## Build & Development Commands

### Building and Testing
```bash
# Compile all packages (catches type errors early)
go build ./...

# Run all tests (table-driven unit tests)
go test ./...

# Run tests with race detector (for concurrency-sensitive code)
go test -race ./...

# Format code with gofumpt
make fmt

# Lint with golangci-lint
make lint

# Combined format + lint check
make check
```

### Running the Application

**Always run inside tmux:**
```bash
# Start fresh build and run (preferred for development)
./gorunfresh

# Dump current tmux snapshot as JSON for debugging
./gorunfresh --dump

# Hot-reload development mode (uses poltergeist for auto-restart)
./gorunfresh --watch

# Alternative: single command hot-reload
./scripts/run-hot.sh

# Debug mouse interactions (trace BubbleZone hit testing)
./gorunfresh --trace-mouse

# Simulate mouse click at coordinates for debugging
./gorunfresh --debug-click 30,10 --trace-mouse

# Direct go run (from within tmux)
go run ./cmd/tmuxwatch
```

**Outside tmux (discouraged):**
```bash
# Spawn dedicated tmux session for tmuxwatch
tmux new-session -d -s watch './gorunfresh'
tmux attach -t watch
```

### Development Workflow

The `poltergeist.config.json` configures hot-reload watching:
- Watches: `cmd/**/*.go`, `internal/**/*.go`, `go.mod`, `go.sum`
- Output: `./dist/dev/tmuxwatch`
- Build: `go build -o ./dist/dev/tmuxwatch ./cmd/tmuxwatch`

Scripts:
- `./gorunfresh`: Main entry point; delegates to `scripts/run-fresh.sh` or `scripts/run-watch.sh`
- `./scripts/run-fresh.sh`: Clean build and single run
- `./scripts/run-watch.sh`: Poltergeist watch mode for hot reload
- `./scripts/run-hot.sh`: Combined daemon + watch launcher

## Architecture

### Package Structure
```
cmd/tmuxwatch/          CLI entry point, flag parsing, Bubble Tea program setup
  └── main.go           Wires flags and launches Bubble Tea with ui.Model

internal/tmux/          tmux binary wrapper (snapshot capture, pane interaction)
  ├── client.go         Client struct, Snapshot() method, CapturePane()
  ├── list.go           Parses tmux list-sessions/windows/panes output
  ├── options.go        Queries tmux show-environment and option variables
  ├── types.go          Session/Window/Pane/Snapshot data structures
  └── errors.go         tmux-specific error types (NoServerError, etc.)

internal/ui/            Bubble Tea model (split into focused files)
  ├── model.go          Core Model struct, constants, message types
  ├── update.go         Main Update() loop, message routing
  ├── view.go           Top-level View() and rendering pipeline
  ├── handlers.go       Keyboard/mouse input handlers
  ├── cards.go          Session card rendering (grid layout)
  ├── layout.go         Grid layout computation, card geometry
  ├── status.go         Status bar rendering (top header)
  ├── palette.go        Command palette (ctrl+P)
  ├── overlay.go        Search overlay and toast notifications
  ├── sessions.go       Session filtering, visibility, stale detection
  ├── stale.go          Stale session detection logic
  ├── state.go          State transitions (focus, collapse, hide)
  ├── commands.go       Bubble Tea Cmd helpers (snapshot fetch, etc.)
  ├── util.go           Helpers (truncation, text wrapping)
  └── *_test.go         Table-driven tests alongside implementation
```

### Key Architectural Patterns

**Two view modes:**
- `viewModeOverview`: Grid of session cards (default)
- `viewModeDetail`: Full-screen single session with tab switching

**BubbleZone integration:**
- All mouse interactions use BubbleZone for hit testing
- Cards, controls (`[x]`, `[^]`, `[-]`), and tab titles are zones
- `m.zonePrefix` provides unique zone ID namespace
- Mouse debugging available via `--trace-mouse` flag

**Session state tracking:**
- `m.previews`: viewport per session, stores last pane content
- `m.hidden`: sessions user explicitly closed with `[x]`
- `m.stale`: sessions inactive > 1 hour (configurable threshold)
- `m.collapsed`: sessions user collapsed with `[-]`

**tmux snapshot pipeline:**
1. `fetchSnapshotCmd()` calls `Client.Snapshot(ctx)`
2. `Client.Snapshot()` runs `list-sessions`, `list-windows`, `list-panes` in parallel
3. Stitches hierarchy: Session -> Windows -> Panes
4. Returns `Snapshot` with timestamp
5. UI receives `snapshotMsg` and updates model

## Code Style & Testing

### Follow `docs/idiomatic-go.md`
**Critical highlights:**
- Format with `gofumpt` (never `gofmt`)
- Lint with `golangci-lint run` before commits
- Use `log/slog` for structured logging (Go 1.21+)
- Prefer `slices`, `maps`, `cmp` from stdlib over third-party helpers
- Context-aware: pass `context.Context` as first param for I/O
- Fixed for-loop semantics (Go 1.22+): loop vars are per-iteration

### Testing Guidelines
- **Table-driven tests**: See `internal/tmux/types_test.go`, `internal/ui/util_test.go`
- Name tests `Test<Subject>`; use `t.Run(tc.name, ...)` for subtests
- Fixtures go under `testdata/`
- Tests that spawn tmux sessions **must** clean up (`tmux kill-session`)
- Run `go test ./...` before committing
- Use race detector for concurrency: `go test -race ./...`

### Example Test Pattern
```go
func TestSessionLabel(t *testing.T) {
    cases := []struct {
        name string
        in   string
        want string
    }{
        {"with sigil", "$mysession", "mysession"},
        {"no sigil", "plain", "plain"},
    }
    for _, tc := range cases {
        t.Run(tc.name, func(t *testing.T) {
            got := sessionLabel(tc.in)
            if got != tc.want {
                t.Errorf("got %q want %q", got, tc.want)
            }
        })
    }
}
```

## Common Development Patterns

### Adding a New Keyboard Shortcut
1. Edit `internal/ui/handlers.go` in the appropriate handler (`handleOverviewKey` or `handleDetailKey`)
2. Add case for the key (e.g., `case "h":`)
3. Return appropriate `tea.Cmd` or update model state
4. Update `README.md` keyboard cheat sheet

### Adding a Command to Palette (ctrl+P)
1. Edit `internal/ui/palette.go`
2. Add `commandItem` to `buildPaletteCommands()`
3. Provide `label`, `enabled` condition, and `run` func
4. The command will automatically appear in palette

### Capturing Pane Content
```go
// In a Bubble Tea Cmd:
return func() tea.Msg {
    text, err := m.client.CapturePane(ctx, paneID, 300)
    if err != nil {
        return errMsg{err: err}
    }
    return paneContentMsg{sessionID: sid, paneID: pid, text: text}
}
```

### Querying tmux Variables
```go
// Get POLTERGEIST_ENABLED from pane environment
vars, err := m.client.ShowEnvironment(ctx, paneID)
if err != nil {
    return errMsg{err: err}
}
enabled := vars["POLTERGEIST_ENABLED"] == "1"
```

## Important Constants (internal/ui/model.go)

```go
staleThreshold    = time.Hour         // Sessions inactive > 1hr marked stale
minCaptureLines   = 120               // Minimum pane history to capture
maxCaptureLines   = 800               // Maximum pane history to capture
scrollStep        = 3                 // Lines per scroll step
quitChordWindow   = 600ms             // Double ctrl+c window
```

**Color scheme (256-color palette):**
- Focus border: `212` (pink)
- Cursor border: `111` (blue)
- Stale border: `95` (muted purple)
- Exit-OK: `36`/`37` (cyan)
- Exit-fail: `203` (red)

## Tmux Interaction Constraints

### Version Requirements
- Requires tmux ≥3.1 (tested with 3.x)
- Uses `-J` flag for `capture-pane` (join wrapped lines)
- Depends on stable output formats for `list-sessions/windows/panes`

### Error Handling
- `NoServerError`: tmux not running (display friendly message)
- `SessionNotFoundError`: stale session reference
- Timeout all tmux operations with `context.WithTimeout` (default 2s)

### Commands Used
```bash
tmux list-sessions -F "#{session_id}|#{session_name}|#{session_created}|..."
tmux list-windows -a -F "#{window_id}|#{session_id}|..."
tmux list-panes -a -F "#{pane_id}|#{window_id}|..."
tmux capture-pane -p -J -t <pane_id> -S -<lines>
tmux show-environment -t <pane_id>
tmux kill-session -t <session_id>
```

## Git & Release Workflow

### Commit Guidelines
- Use imperative mood ("Add feature" not "Added feature")
- No co-authored-by Claude footer (per user's CLAUDE.md)
- Reference issues in commit body when relevant
- Run `make check` before committing

### Releasing (see RELEASE.md)
1. Update version in `cmd/tmuxwatch/main.go`
2. Update `CHANGELOG.md`
3. Tag with `git tag v0.x.x`
4. Push tag to trigger release workflow
5. Update Homebrew tap in `~/Projects/homebrew-tap` (separate repo)

## Special Files

- `AGENTS.md`: Agent-specific guidelines (build commands, testing patterns, commit rules)
- `docs/idiomatic-go.md`: Required reading for Go style, stdlib usage, testing
- `poltergeist.config.json`: Hot-reload watch configuration
- `gorunfresh`: Entry point script (enforces tmux requirement)

## BubbleZone Mouse Debugging

When debugging mouse interactions:
```bash
# Enable trace logging to stderr
./gorunfresh --trace-mouse

# Simulate click at specific coordinates
./gorunfresh --debug-click 30,10 --trace-mouse
```

Traces show:
- Zone IDs at click coordinates
- Hit test results
- Control label matches (e.g., `[x]`, `[^]`)

## Dependencies

**Core TUI stack:**
- `github.com/charmbracelet/bubbletea/v2` (v2.0.0-beta.3+)
- `github.com/charmbracelet/lipgloss/v2` (v2.0.0-beta.1+)
- `github.com/charmbracelet/bubbles/v2` (viewport, textinput)
- `github.com/alexanderbh/bubblezone/v2` (mouse hit testing)

**Development tools (vendored in go.mod):**
- `mvdan.cc/gofumpt` (formatting)
- `github.com/golangci/golangci-lint` (linting)

**Note:** All Charmbracelet deps use v2 beta versions. Check version compatibility when upgrading.

## Environment Variables

- `TMUX`: Set by tmux; presence indicates running inside tmux
- `TMUXWATCH_FORCE_TMUX`: Set to `1` to require tmux (fail if not in session)
- `POLTERGEIST_ENABLED`: Checked in pane environment to detect hot-reload mode
