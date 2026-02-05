# Electron Development

Patterns for building Electron desktop applications.

---

## When to Use Electron

- **Existing Electron app** — Migration not feasible
- **Heavy Node.js dependencies** — npm ecosystem needed
- **Complex backend logic** — Node.js in main process
- **Team expertise** — Already know Electron well

**For new projects, consider Tauri instead.**

---

## Architecture

### Process Model

```
┌─────────────────────────────────────────────┐
│                Main Process                  │
│  (Node.js - one per app)                    │
│  - Window management                         │
│  - System APIs (file, menu, tray)           │
│  - IPC handling                             │
└───────────────┬─────────────────────────────┘
                │ IPC
┌───────────────┴─────────────────────────────┐
│             Renderer Process(es)             │
│  (Chromium - one per window)                │
│  - UI (HTML/CSS/JS)                         │
│  - React/Vue/etc.                           │
│  - Limited Node.js access (if enabled)      │
└─────────────────────────────────────────────┘
```

### Project Structure

```
src/
├── main/
│   ├── index.ts          # Main process entry
│   ├── windows.ts        # Window management
│   ├── ipc.ts            # IPC handlers
│   └── menu.ts           # Application menu
├── preload/
│   └── index.ts          # Preload scripts
├── renderer/
│   ├── index.html
│   ├── index.tsx         # React entry
│   └── components/
└── shared/
    └── types.ts          # Shared types
```

---

## Security

### ⚠️ Critical Security Rules

```javascript
// main.js
const win = new BrowserWindow({
  webPreferences: {
    // REQUIRED security settings
    nodeIntegration: false,        // Never enable in renderer
    contextIsolation: true,        // Always enable
    sandbox: true,                 // Enable sandboxing
    webSecurity: true,             // Never disable
    
    // Use preload for safe API exposure
    preload: path.join(__dirname, 'preload.js'),
  },
});

// Never load remote content without validation
win.loadFile('index.html');  // ✅ Local file
// win.loadURL(userInput);   // ❌ Dangerous!
```

### Preload Script Pattern

```typescript
// preload.ts
import { contextBridge, ipcRenderer } from 'electron';

// Expose safe APIs to renderer
contextBridge.exposeInMainWorld('electronAPI', {
  // One-way: renderer → main
  saveFile: (content: string) => ipcRenderer.send('save-file', content),
  
  // Two-way: renderer → main → renderer
  openFile: () => ipcRenderer.invoke('open-file'),
  
  // One-way: main → renderer
  onMenuAction: (callback: (action: string) => void) => {
    ipcRenderer.on('menu-action', (_, action) => callback(action));
  },
});

// Type declaration for renderer
declare global {
  interface Window {
    electronAPI: {
      saveFile: (content: string) => void;
      openFile: () => Promise<string | null>;
      onMenuAction: (callback: (action: string) => void) => void;
    };
  }
}
```

### IPC Handlers

```typescript
// main/ipc.ts
import { ipcMain, dialog } from 'electron';
import fs from 'fs/promises';

// Handle invoke (returns promise)
ipcMain.handle('open-file', async () => {
  const { canceled, filePaths } = await dialog.showOpenDialog({
    properties: ['openFile'],
    filters: [{ name: 'Text', extensions: ['txt', 'md'] }],
  });
  
  if (canceled || filePaths.length === 0) {
    return null;
  }
  
  return fs.readFile(filePaths[0], 'utf-8');
});

// Handle send (fire and forget)
ipcMain.on('save-file', async (event, content: string) => {
  const { canceled, filePath } = await dialog.showSaveDialog({
    filters: [{ name: 'Text', extensions: ['txt'] }],
  });
  
  if (!canceled && filePath) {
    await fs.writeFile(filePath, content, 'utf-8');
  }
});
```

---

## Window Management

```typescript
// main/windows.ts
import { BrowserWindow, screen } from 'electron';
import path from 'path';

let mainWindow: BrowserWindow | null = null;

export function createMainWindow(): BrowserWindow {
  const { width, height } = screen.getPrimaryDisplay().workAreaSize;
  
  mainWindow = new BrowserWindow({
    width: Math.min(1200, width * 0.8),
    height: Math.min(800, height * 0.8),
    minWidth: 800,
    minHeight: 600,
    show: false, // Show when ready
    webPreferences: {
      nodeIntegration: false,
      contextIsolation: true,
      preload: path.join(__dirname, '../preload/index.js'),
    },
  });

  // Show when ready to prevent flash
  mainWindow.once('ready-to-show', () => {
    mainWindow?.show();
  });

  // Handle close
  mainWindow.on('closed', () => {
    mainWindow = null;
  });

  if (process.env.NODE_ENV === 'development') {
    mainWindow.loadURL('http://localhost:5173');
    mainWindow.webContents.openDevTools();
  } else {
    mainWindow.loadFile(path.join(__dirname, '../renderer/index.html'));
  }

  return mainWindow;
}
```

---

## Application Menu

```typescript
// main/menu.ts
import { Menu, app, shell } from 'electron';

export function createMenu(mainWindow: BrowserWindow): void {
  const template: Electron.MenuItemConstructorOptions[] = [
    {
      label: 'File',
      submenu: [
        {
          label: 'Open',
          accelerator: 'CmdOrCtrl+O',
          click: () => mainWindow.webContents.send('menu-action', 'open'),
        },
        {
          label: 'Save',
          accelerator: 'CmdOrCtrl+S',
          click: () => mainWindow.webContents.send('menu-action', 'save'),
        },
        { type: 'separator' },
        { role: 'quit' },
      ],
    },
    {
      label: 'Edit',
      submenu: [
        { role: 'undo' },
        { role: 'redo' },
        { type: 'separator' },
        { role: 'cut' },
        { role: 'copy' },
        { role: 'paste' },
      ],
    },
    {
      label: 'Help',
      submenu: [
        {
          label: 'Documentation',
          click: () => shell.openExternal('https://docs.example.com'),
        },
      ],
    },
  ];

  // macOS app menu
  if (process.platform === 'darwin') {
    template.unshift({
      label: app.name,
      submenu: [
        { role: 'about' },
        { type: 'separator' },
        { role: 'services' },
        { type: 'separator' },
        { role: 'hide' },
        { role: 'hideOthers' },
        { role: 'unhide' },
        { type: 'separator' },
        { role: 'quit' },
      ],
    });
  }

  const menu = Menu.buildFromTemplate(template);
  Menu.setApplicationMenu(menu);
}
```

---

## Performance Tips

- **Lazy load windows** — Don't create all windows at startup
- **Use web workers** — Offload heavy computation
- **Minimize IPC** — Batch messages when possible
- **Profile memory** — Electron apps can be memory-hungry

---

## See Also

- `tauri.md` — Lighter alternative
- `distribution.md` — Packaging and updates
- `../../general/core/security.md` — Security principles
