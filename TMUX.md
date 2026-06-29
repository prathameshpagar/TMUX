### Summary of Team UX Terminal Multiplexer Introduction and Usage


---

### Key Concepts and Features of Team UX

- **What is Team UX (tmux)?**
  - A terminal multiplexer that runs inside your terminal, allowing multiple terminal programs to run simultaneously.
  - Enables detaching from a session and reattaching from anywhere without interrupting running processes.
  - Facilitates multitasking, session persistence, and remote work flexibility.

- **Primary Use Case Demonstrated:**
  - Logging into a Linux cloud virtual machine (VM) via SSH.
  - Launching tmux session to run commands.
  - Detaching from the session (keeping all processes running).
  - Reattaching to the same session later from any device.


---

### tmux Structure: Three Layers

| Layer   | Description                                                      | Example/Notes                                           |
|---------|------------------------------------------------------------------|---------------------------------------------------------|
| Session | Top-level container for one or more windows.                     | Created with `tmux` or `tmux new -s session_name`       |
| Window  | Each session contains windows; each window holds one or more panes. | Create new window with `Ctrl+B` then `c` (default shell)|
| Pane    | Split terminal within a window into multiple resizable areas.    | Split horizontally (`Ctrl+B` `%`), vertically (`Ctrl+B` `"`)|

---

### Essential tmux Commands and Shortcuts

- **Session Management**
  - Start new session: `tmux` or `tmux new -s name`
  - List sessions: `tmux ls`
  - Attach to last session: `tmux attach` or `tmux a`
  - Attach to specific session: `tmux attach -t session_name`
  - Detach from session: `Ctrl+B` then `d`
  - Kill session: `tmux kill-session -t session_name`
  - Kill all sessions: `tmux kill-server`

- **Window Management**
  - New window: `Ctrl+B` then `c`
  - Switch windows sequentially: `Ctrl+B` then `n`
  - List and select windows: `Ctrl+B` then `w`
  - Rename window: `Ctrl+B` then `,`

- **Pane Management**
  - Split pane vertically (hamburger): `Ctrl+B` then `"`
  - Split pane horizontally (hot dog): `Ctrl+B` then `%`
  - Navigate panes: `Ctrl+B` then arrow keys (up, down, left, right)
  - Show pane indexes: `Ctrl+B` then `q` (use number to jump)
  - Resize panes: `Ctrl+B` + `Ctrl` + arrow keys (small steps); `Ctrl+B` + `Alt` + arrow keys (larger steps)
  - Kill pane: `Ctrl+B` then `x`

- **Copy Mode (for easy text selection)**
  - Enable copy mode: `Ctrl+B` then `[`
  - Move cursor with arrow keys or Vim-style keys (H, J, K, L)
  - Start selection: `Space`
  - End selection and copy: `Enter`
  - Paste copied text: `Ctrl+B` then `]`

---

### Configuration Tips

- Create or edit tmux config file: `~/.tmux.conf`
- Recommended settings:
  - `set -g mouse on` — enables mouse support for easier pane/window resizing and selection.
  - `set -g mode-keys vi` — enables Vim-style navigation in copy mode for efficiency.

---

### Highlights and Key Insights

- **Detach and reattach sessions** enable long-running processes (e.g., network scans, pings, server tasks) to continue uninterrupted, accessible from any location.
- **Multiple sessions, windows, and panes** allow users to organize workflows logically and multitask efficiently within a single SSH connection.
- **Hotkeys** (prefix key `Ctrl+B` followed by commands) provide quick control but require practice to become second nature.
- **Pane resizing and pre-set layouts** help manage screen real estate without manual adjustment.
- **Session/window/pane naming and listing** improve navigation and session management clarity.
- **Copy mode** is a powerful feature for text selection without leaving the keyboard, enhancing productivity.

---

### Workflow Example Timeline

| Step                          | Command or Action                           | Description                                   |
|-------------------------------|--------------------------------------------|-----------------------------------------------|
| Launch tmux session            | `tmux` or `tmux new -s session_name`       | Creates a new session                          |
| Run long-running command       | `ping networkchuck.com`                      | Start continuous task inside tmux session     |
| Detach session                 | `Ctrl+B` then `d`                           | Detach without stopping running commands      |
| Reattach session              | `tmux attach` or `tmux attach -t session`  | Resume session from any terminal               |
| Split pane horizontally        | `Ctrl+B` then `%`                           | Divide terminal window into horizontal panes  |
| Split pane vertically          | `Ctrl+B` then `"`                           | Divide terminal window into vertical panes    |
| List sessions                 | `tmux ls`                                   | Display active sessions                        |
| Kill specific session          | `tmux kill-session -t session_name`        | Terminate unwanted sessions                    |
| Enter copy mode                | `Ctrl+B` then `[`                           | Navigate and select text within tmux          |
| Paste copied content           | `Ctrl+B` then `]`                           | Insert copied text back into terminal          |

---

