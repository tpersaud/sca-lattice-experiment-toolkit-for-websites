# Desktop App Distribution

Packaging, code signing, and auto-updates.

---

## Overview

Desktop distribution involves:

1. **Packaging** — Create installers for each platform
2. **Code signing** — Verify authenticity
3. **Notarization** — Apple's security check (macOS)
4. **Distribution** — App stores or direct download
5. **Updates** — Keep users on latest version

---

## Packaging

### Electron (electron-builder)

```json
// package.json
{
  "build": {
    "appId": "com.example.myapp",
    "productName": "My App",
    "directories": {
      "output": "dist"
    },
    "mac": {
      "category": "public.app-category.productivity",
      "target": ["dmg", "zip"],
      "hardenedRuntime": true,
      "gatekeeperAssess": false,
      "entitlements": "build/entitlements.mac.plist",
      "entitlementsInherit": "build/entitlements.mac.plist"
    },
    "win": {
      "target": ["nsis", "portable"],
      "signingHashAlgorithms": ["sha256"]
    },
    "linux": {
      "target": ["AppImage", "deb", "rpm"],
      "category": "Utility"
    }
  }
}
```

### Tauri

```json
// tauri.conf.json
{
  "bundle": {
    "active": true,
    "targets": "all",
    "identifier": "com.example.myapp",
    "icon": ["icons/icon.icns", "icons/icon.ico", "icons/icon.png"],
    "macOS": {
      "minimumSystemVersion": "10.15",
      "dmg": {
        "appPosition": { "x": 180, "y": 170 },
        "applicationFolderPosition": { "x": 480, "y": 170 }
      }
    },
    "windows": {
      "certificateThumbprint": null,
      "digestAlgorithm": "sha256",
      "nsis": {
        "oneClick": false,
        "allowToChangeInstallationDirectory": true
      }
    },
    "linux": {
      "appimage": { "bundleMediaFramework": true },
      "deb": { "depends": ["libwebkit2gtk-4.1-0"] }
    }
  }
}
```

---

## Code Signing

### Why Sign?

- **Trust** — Users know app is from you
- **Gatekeeper** — macOS blocks unsigned apps
- **SmartScreen** — Windows warns on unsigned
- **Updates** — Verify update authenticity

### macOS

1. **Get certificates** from Apple Developer Program ($99/year)
2. **Sign** the app

```bash
# Sign with Developer ID
codesign --deep --force --verify --verbose \
  --sign "Developer ID Application: Your Name (TEAM_ID)" \
  --options runtime \
  MyApp.app

# Verify signature
codesign --verify --deep --strict MyApp.app
```

3. **Notarize** with Apple

```bash
# Submit for notarization
xcrun notarytool submit MyApp.zip \
  --apple-id "you@example.com" \
  --team-id "TEAM_ID" \
  --password "app-specific-password" \
  --wait

# Staple the ticket
xcrun stapler staple MyApp.app
```

### Windows

1. **Get certificate** from CA (DigiCert, Sectigo, etc.) or Windows Dev Center
2. **Sign** with signtool

```powershell
# Sign with EV certificate
signtool sign /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 ^
  /sha1 CERTIFICATE_THUMBPRINT ^
  MyApp.exe

# Or with PFX file
signtool sign /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 ^
  /f certificate.pfx /p password ^
  MyApp.exe
```

### CI/CD Signing

```yaml
# GitHub Actions example
- name: Sign macOS
  env:
    APPLE_CERTIFICATE: ${{ secrets.APPLE_CERTIFICATE }}
    APPLE_CERTIFICATE_PASSWORD: ${{ secrets.APPLE_CERTIFICATE_PASSWORD }}
  run: |
    echo $APPLE_CERTIFICATE | base64 --decode > certificate.p12
    security create-keychain -p "" build.keychain
    security import certificate.p12 -k build.keychain -P $APPLE_CERTIFICATE_PASSWORD
    security set-key-partition-list -S apple-tool:,apple: -s -k "" build.keychain
```

---

## Auto-Updates

### Electron (electron-updater)

```typescript
// main.ts
import { autoUpdater } from 'electron-updater';

autoUpdater.checkForUpdatesAndNotify();

autoUpdater.on('update-available', () => {
  // Notify user
});

autoUpdater.on('update-downloaded', () => {
  // Prompt to install
  autoUpdater.quitAndInstall();
});
```

```json
// package.json
{
  "build": {
    "publish": {
      "provider": "github",
      "owner": "your-org",
      "repo": "your-app"
    }
  }
}
```

### Tauri

```rust
// src/main.rs
use tauri_plugin_updater::UpdaterExt;

fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_updater::Builder::new().build())
        .setup(|app| {
            let handle = app.handle().clone();
            tauri::async_runtime::spawn(async move {
                if let Some(update) = handle.updater()?.check().await? {
                    update.download_and_install().await?;
                }
                Ok::<_, tauri_plugin_updater::Error>(())
            });
            Ok(())
        })
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

```json
// tauri.conf.json
{
  "plugins": {
    "updater": {
      "endpoints": [
        "https://releases.example.com/{{target}}/{{arch}}/{{current_version}}"
      ],
      "pubkey": "YOUR_PUBLIC_KEY"
    }
  }
}
```

---

## Distribution Channels

### Direct Download

- Host installers on your website/CDN
- Provide checksums for verification
- Include update server for auto-updates

### App Stores

| Store | Platform | Notes |
|-------|----------|-------|
| Mac App Store | macOS | Sandboxing required, 30% cut |
| Microsoft Store | Windows | MSIX format, 15% cut |
| Snap Store | Linux | Snap format |
| Flathub | Linux | Flatpak format |

### GitHub Releases

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    tags: ['v*']

jobs:
  build:
    strategy:
      matrix:
        os: [macos-latest, windows-latest, ubuntu-latest]
    runs-on: ${{ matrix.os }}
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Build
        run: npm run build
      
      - name: Release
        uses: softprops/action-gh-release@v1
        with:
          files: |
            dist/*.dmg
            dist/*.exe
            dist/*.AppImage
```

---

## Checklist

### Before Release

- [ ] Version bumped
- [ ] Changelog updated
- [ ] All platforms tested
- [ ] Code signed (macOS, Windows)
- [ ] macOS notarized
- [ ] Update server configured
- [ ] Release notes written

### Release

- [ ] Build all platforms
- [ ] Upload to distribution channels
- [ ] Test download and install
- [ ] Test auto-update from previous version
- [ ] Announce release

---

## See Also

- `electron.md` — Electron-specific build
- `tauri.md` — Tauri-specific build
- `../../general/stage/` — Release gates
