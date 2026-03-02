# Clipboard Manager MVP — Solution Design Document

## 1. Executive Summary

This document outlines the solution design for a modern **Clipboard Manager** utility for Windows 11. The application will run as a background service, monitor clipboard activity, and provide rapid access to clipboard history via a global hotkey and popup interface. This MVP serves as the first module in a broader suite of Windows productivity utilities.

**Core Value Proposition:** Enable users to retain, search, and reuse recent clipboard content (text, images, file paths) without losing previous clipboard entries.

---

## 2. Architecture Overview

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     Clipboard Manager Application                 │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │  System Tray │  │ Global Hotkey │  │   Popup UI Layer     │   │
│  │   Icon &     │  │   Listener    │  │  (History Display,   │   │
│  │   Context    │  │ (Win32 APIs)  │  │   Search, Select)    │   │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘   │
│         │                 │                      │               │
│         └─────────────────┼──────────────────────┘               │
│                           │                                       │
│  ┌────────────────────────▼──────────────────────────────────┐   │
│  │              Application Coordinator (Mediator)             │   │
│  └────────────────────────┬──────────────────────────────────┘   │
│                           │                                       │
│  ┌────────────────────────▼──────────────────────────────────┐   │
│  │           Clipboard Monitoring Engine                       │   │
│  │  • Clipboard change detection (AddClipboardFormatListener)  │   │
│  │  • Content type detection (text, image, file paths)         │   │
│  │  • Snapshot & store logic                                   │   │
│  └────────────────────────┬──────────────────────────────────┘   │
│                           │                                       │
│  ┌────────────────────────▼──────────────────────────────────┐   │
│  │           Clipboard History Store                           │   │
│  │  • In-memory cache (bounded, LRU-style)                      │   │
│  │  • Optional persistence (SQLite / JSON)                     │   │
│  └────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌─────────────────────┐
                    │  Windows Clipboard  │
                    │      (Win32 API)    │
                    └─────────────────────┘
```

### 2.2 Technology Stack Recommendation

| Layer              | Recommended Technology | Rationale                                                |
|--------------------|------------------------|----------------------------------------------------------|
| **Desktop Framework** | **C# / .NET 8 (WPF or WinUI 3)** | Native Windows support, robust clipboard APIs, modern UI capabilities, strong ecosystem |
| **Alternative**       | C++ with Win32/WinRT   | Maximum performance, smaller binary; higher development effort |
| **System Integration**| Win32 / Windows API    | Clipboard monitoring, global hotkeys, system tray       |
| **Storage**           | SQLite or JSON file    | Lightweight, no server; optional for MVP                 |
| **Installer**         | WiX Toolset or MSIX    | Industry-standard Windows packaging                      |

**Recommended: C# + .NET 8 + WPF** for the best balance of speed-to-market, maintainability, and Windows integration.

---

## 3. Core Components

### 3.1 Clipboard Monitoring Engine

**Responsibilities:**
- Detect clipboard changes in real time
- Classify content type (plain text, rich text, image, file list)
- Create snapshots for history storage
- Avoid duplicate consecutive entries
- Throttle rapid changes to reduce CPU usage

**Implementation Approach:**
```
• Use AddClipboardFormatListener / GetClipboardSequenceNumber for change detection
• Register window as clipboard viewer; handle WM_CLIPBOARDUPDATE
• On change: read formats (CF_TEXT, CF_UNICODETEXT, CF_HDROP, CF_DIB/CF_BITMAP)
• Hash or fingerprint content to skip duplicates
• Enqueue snapshot to history store (async preferred)
```

**Key APIs:**
- `AddClipboardFormatListener()`, `RemoveClipboardFormatListener()`
- `OpenClipboard()`, `GetClipboardData()`, `CloseClipboard()`
- `RegisterHotKey()` for global shortcut

---

### 3.2 Clipboard History Store

**Data Model:**

| Field          | Type       | Description                                      |
|----------------|------------|--------------------------------------------------|
| Id             | Guid       | Unique identifier                                |
| ContentType    | Enum       | Text, Image, FilePaths                           |
| Content        | byte[]/string | Raw content or serialized representation      |
| Preview        | string     | Short preview for UI (first N chars, filename)    |
| Timestamp      | DateTime   | When the item was captured                       |
| SizeBytes      | long       | For memory management and quotas                 |

**Storage Strategy:**
- **In-memory:** Circular buffer / bounded queue (e.g., max 100–200 items)
- **Persistence (optional MVP):** SQLite for last N items across restarts
- **Memory limits:** Configurable cap per item and total store size

**Duplicate Handling:**
- Normalize text (trim, compare hashes) before adding
- Skip if same content as previous entry

---

### 3.3 System Tray Integration

**Responsibilities:**
- Run application minimized to tray; no taskbar icon
- Tray icon with context menu: Show History, Settings, Exit
- Start with Windows (optional, user setting)
- Low resource usage when idle

**Implementation:**
- `NotifyIcon` (WinForms) or equivalent in WPF
- Minimize to tray on main window close
- Single-instance enforcement (mutex) to prevent multiple copies

---

### 3.4 Global Hotkey

**Requirements:**
- Single global shortcut (e.g., `Ctrl+Shift+V`) to toggle popup
- Must work across all applications when focus is elsewhere

**Implementation:**
- `RegisterHotKey()` with a dedicated window handle
- Handle `WM_HOTKEY` to show/focus popup
- Configurable shortcut in future iteration

---

### 3.5 Popup UI

**Responsibilities:**
- Display recent clipboard items in reverse chronological order
- Quick search/filter by text
- Keyboard navigation (arrow keys, Enter to select, Esc to close)
- Paste selected item into focused application

**UI Elements:**
1. **Search bar** — Filters items as user types
2. **Item list** — Scrollable list with preview (text snippet, thumbnail, filename)
3. **Item templates** — Different layouts for text vs. image vs. file list
4. **Status / empty state** — "No items" or "No matches" messaging

**Paste Behavior:**
- Simulate `Ctrl+V` after placing content on clipboard
- Or use `SendInput` / `keybd_event` for keyboard simulation
- Restore previous clipboard after paste (optional)

---

## 4. Technical Specifications

### 4.1 Supported Clipboard Formats

| Format        | CF_* Constant   | Handling                                              |
|---------------|-----------------|--------------------------------------------------------|
| Plain text    | CF_UNICODETEXT  | Store as string; preview first 100 chars               |
| Rich text     | CF_HTML         | Store as string or strip formatting for preview        |
| Images        | CF_DIB/CF_BITMAP| Store as byte array; generate thumbnail for preview     |
| File paths    | CF_HDROP        | Extract path list; store as string array               |

### 4.2 Performance Targets

| Metric                 | Target                         |
|------------------------|--------------------------------|
| Clipboard change latency | < 50ms to capture and store |
| Popup open time        | < 200ms                        |
| Memory usage (idle)     | < 50 MB                        |
| Memory usage (100 items)| < 100 MB                       |
| Search response        | < 100ms for 200 items          |

### 4.3 Configuration

Stored in user app data (e.g., `%APPDATA%\ClipboardManager\`):

- `config.json`: hotkey, max history count, startup with Windows, theme
- History DB or JSON (if persistence enabled)

---

## 5. Project Structure (Codebase)

```
ClipboardManager/
├── src/
│   ├── ClipboardManager.Core/           # Core logic
│   │   ├── ClipboardEngine.cs           # Monitoring engine
│   │   ├── ClipboardStore.cs            # History storage
│   │   ├── ClipboardItem.cs             # Data model
│   │   └── IClipboardService.cs         # Abstraction for DI
│   │
│   ├── ClipboardManager.UI/             # WPF/WinUI app
│   │   ├── App.xaml
│   │   ├── MainWindow.xaml              # Popup window
│   │   ├── TrayManager.cs
│   │   ├── HotkeyManager.cs
│   │   └── ViewModels/
│   │
│   └── ClipboardManager.Installer/      # WiX/MSIX project
│
├── tests/
│   └── ClipboardManager.Tests/
│
├── docs/                                 # Build & deployment docs
├── SOLUTION_DESIGN.md                    # This document
└── README.md
```

---

## 6. Milestone Breakdown

### Milestone 1: Clipboard Monitoring Engine

| Task | Description | Acceptance Criteria |
|------|-------------|---------------------|
| M1.1 | Clipboard listener setup | App detects clipboard changes via Win32 API |
| M1.2 | Content type detection | Correctly identify text, image, file paths |
| M1.3 | History storage | Store snapshots in bounded in-memory structure |
| M1.4 | Duplicate handling | Consecutive identical items not duplicated |
| M1.5 | Unit tests | Core logic covered by tests |

**Deliverable:** Console or minimal test app that prints clipboard changes and stores history.

---

### Milestone 2: Popup UI and Clipboard History Display

| Task | Description | Acceptance Criteria |
|------|-------------|---------------------|
| M2.1 | System tray integration | App runs in tray, no taskbar icon |
| M2.2 | Global hotkey | Shortcut opens popup from any app |
| M2.3 | Popup window design | List view with item previews |
| M2.4 | Item templates | Text, image thumbnail, file list display |
| M2.5 | Paste functionality | Selecting item pastes into active window |
| M2.6 | Keyboard navigation | Arrow keys, Enter, Esc work correctly |

**Deliverable:** Functional popup UI with paste-back capability.

---

### Milestone 3: Search, Polish, and Installer

| Task | Description | Acceptance Criteria |
|------|-------------|---------------------|
| M3.1 | Search/filter | Real-time filtering of history by text |
| M3.2 | Performance tuning | Meets memory and latency targets |
| M3.3 | Error handling | Graceful handling of clipboard access failures |
| M3.4 | Installer | .exe or .msi that installs and registers app |
| M3.5 | Documentation | Build and deployment instructions |

**Deliverable:** Production-ready app with installer and documentation.

---

## 7. Risk & Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| Clipboard API conflicts with other apps | Medium | Use standard listener pattern; handle OpenClipboard failures gracefully |
| Global hotkey conflicts | Low | Allow user to configure shortcut; document known conflicts |
| Large images causing memory bloat | Medium | Limit image size/resolution stored; configurable cap |
| Antivirus false positives | Low | Code signing certificate; submit to AV vendors |

---

## 8. Security & Privacy

- **Data locality:** Clipboard data stays on device; no cloud or telemetry in MVP
- **Elevation:** App runs as user; no admin required
- **Sensitive data:** Clipboard may contain passwords; consider future "secure vault" option
- **Persistence:** Encrypted storage optional for future; MVP can use plain SQLite/JSON

---

## 9. Future Work (Post-MVP)

| Feature | Description |
|---------|-------------|
| Cloud sync | Sync clipboard across devices |
| Pinned items | Keep important items at top |
| Folders/categories | Organize history |
| Snippets expansion | Short text → full template |
| Additional modules | Integrate with broader productivity suite |
| Multi-monitor | Position popup based on cursor |
| Custom themes | Dark/light and custom accents |

---

## 10. Deliverables Checklist

- [ ] Working Windows 11 application
- [ ] Installer (.exe or .msi)
- [ ] Full source code (clean, commented)
- [ ] README with build and deployment instructions
- [ ] This solution design document

---

## 11. Appendix

### A. Relevant Windows APIs

- `user32.dll`: `AddClipboardFormatListener`, `GetClipboardSequenceNumber`, `OpenClipboard`, `GetClipboardData`, `CloseClipboard`, `SetClipboardData`, `RegisterHotKey`, `UnregisterHotKey`
- `shell32.dll`: `DragQueryFile` for CF_HDROP

### B. References

- [Clipboard (Windows)](https://docs.microsoft.com/en-us/windows/win32/dataxchg/clipboard)
- [AddClipboardFormatListener](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-addclipboardformatlistener)
- [RegisterHotKey](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-registerhotkey)

---

*Document Version: 1.0*  
*Last Updated: March 2, 2025*
