# Tauri Development

Patterns for building Tauri desktop applications.

---

## Why Tauri?

| Advantage | Details |
|-----------|---------|
| **Small bundles** | ~5-10MB vs Electron's ~150MB+ |
| **Low memory** | Uses system webview, not bundled Chromium |
| **Secure by default** | Rust backend, permission system |
| **Fast startup** | No Chromium to load |
| **Cross-platform** | Windows, macOS, Linux |

---

## Architecture

```
┌─────────────────────────────────────────────┐
│              Tauri Core (Rust)              │
│  - Window management                         │
│  - System APIs                              │
│  - Commands (IPC)                           │
│  - Plugins                                  │
└───────────────┬─────────────────────────────┘
                │ Commands
┌───────────────┴─────────────────────────────┐
│            Frontend (Webview)               │
│  - Your web app (React, Vue, Svelte, etc.) │
│  - Uses system webview                      │
│  - Communicates via Tauri APIs              │
└─────────────────────────────────────────────┘
```

### Project Structure

```
src/
├── main.rs              # Rust entry point
├── commands/            # Tauri commands
│   ├── mod.rs
│   └── files.rs
└── lib.rs

src-tauri/
├── Cargo.toml           # Rust dependencies
├── tauri.conf.json      # Tauri configuration
├── capabilities/        # Permission capabilities
└── icons/               # App icons

ui/                      # Your frontend
├── src/
├── index.html
└── package.json
```

---

## Configuration

### tauri.conf.json

```json
{
  "$schema": "https://schema.tauri.app/config/2",
  "productName": "My App",
  "version": "1.0.0",
  "identifier": "com.example.myapp",
  "build": {
    "frontendDist": "../ui/dist"
  },
  "app": {
    "windows": [
      {
        "title": "My App",
        "width": 1200,
        "height": 800,
        "minWidth": 800,
        "minHeight": 600
      }
    ],
    "security": {
      "csp": "default-src 'self'; script-src 'self'"
    }
  },
  "bundle": {
    "active": true,
    "targets": "all",
    "icon": [
      "icons/32x32.png",
      "icons/128x128.png",
      "icons/icon.icns",
      "icons/icon.ico"
    ]
  }
}
```

---

## Commands (IPC)

### Rust Side

```rust
// src/commands/files.rs
use std::fs;
use tauri::command;

#[command]
pub fn read_file(path: String) -> Result<String, String> {
    fs::read_to_string(&path)
        .map_err(|e| format!("Failed to read file: {}", e))
}

#[command]
pub fn write_file(path: String, content: String) -> Result<(), String> {
    fs::write(&path, content)
        .map_err(|e| format!("Failed to write file: {}", e))
}

#[command]
pub async fn fetch_data(url: String) -> Result<String, String> {
    reqwest::get(&url)
        .await
        .map_err(|e| e.to_string())?
        .text()
        .await
        .map_err(|e| e.to_string())
}
```

```rust
// src/main.rs
mod commands;

fn main() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![
            commands::files::read_file,
            commands::files::write_file,
            commands::files::fetch_data,
        ])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

### Frontend Side

```typescript
// ui/src/lib/tauri.ts
import { invoke } from '@tauri-apps/api/core';

export async function readFile(path: string): Promise<string> {
  return invoke('read_file', { path });
}

export async function writeFile(path: string, content: string): Promise<void> {
  return invoke('write_file', { path, content });
}

export async function fetchData(url: string): Promise<string> {
  return invoke('fetch_data', { url });
}
```

```tsx
// ui/src/App.tsx
import { readFile, writeFile } from './lib/tauri';
import { open, save } from '@tauri-apps/plugin-dialog';

function App() {
  const handleOpen = async () => {
    const path = await open({
      filters: [{ name: 'Text', extensions: ['txt', 'md'] }],
    });
    
    if (path) {
      const content = await readFile(path as string);
      setContent(content);
    }
  };

  const handleSave = async () => {
    const path = await save({
      filters: [{ name: 'Text', extensions: ['txt'] }],
    });
    
    if (path) {
      await writeFile(path, content);
    }
  };

  return (
    <div>
      <button onClick={handleOpen}>Open</button>
      <button onClick={handleSave}>Save</button>
      <textarea value={content} onChange={(e) => setContent(e.target.value)} />
    </div>
  );
}
```

---

## Permissions (Capabilities)

### capabilities/default.json

```json
{
  "$schema": "https://schema.tauri.app/config/2",
  "identifier": "default",
  "description": "Default app capabilities",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "dialog:default",
    "fs:default",
    {
      "identifier": "fs:allow-read",
      "allow": [{ "path": "$HOME/**" }]
    },
    {
      "identifier": "fs:allow-write",
      "allow": [{ "path": "$APPDATA/**" }]
    }
  ]
}
```

---

## Plugins

### Common Plugins

```bash
# Dialog (file picker, alerts)
npm install @tauri-apps/plugin-dialog
cargo add tauri-plugin-dialog

# File system
npm install @tauri-apps/plugin-fs
cargo add tauri-plugin-fs

# Store (key-value persistence)
npm install @tauri-apps/plugin-store
cargo add tauri-plugin-store

# Shell (run external commands)
npm install @tauri-apps/plugin-shell
cargo add tauri-plugin-shell

# Updater
npm install @tauri-apps/plugin-updater
cargo add tauri-plugin-updater
```

### Register Plugins

```rust
// src/main.rs
fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_dialog::init())
        .plugin(tauri_plugin_fs::init())
        .plugin(tauri_plugin_store::Builder::default().build())
        .invoke_handler(tauri::generate_handler![/* ... */])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

---

## Window Management

```rust
use tauri::{Manager, WindowBuilder, WindowUrl};

#[command]
fn open_settings(app: tauri::AppHandle) -> Result<(), String> {
    let _settings_window = WindowBuilder::new(
        &app,
        "settings",
        WindowUrl::App("settings.html".into())
    )
    .title("Settings")
    .inner_size(600.0, 400.0)
    .resizable(false)
    .build()
    .map_err(|e| e.to_string())?;
    
    Ok(())
}
```

---

## See Also

- `electron.md` — Alternative framework
- `distribution.md` — Packaging and updates
- `../../general/core/security.md` — Security principles
