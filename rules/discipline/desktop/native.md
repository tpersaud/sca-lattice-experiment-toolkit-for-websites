# Native Desktop Considerations

When and how to go fully native for desktop apps.

---

## When to Go Native

### ✅ Strong Cases

- **Maximum performance** — Video editing, 3D rendering, games
- **Deep OS integration** — System services, kernel extensions
- **Minimal footprint** — Embedded systems, utilities
- **Platform-specific features** — Accessibility APIs, system tray
- **Existing native codebase** — Incremental improvements

### ❌ Usually Overkill

- **CRUD applications** — Tauri/Electron sufficient
- **Cross-platform priority** — Separate codebases expensive
- **Rapid iteration needed** — Native development slower
- **Web team skills** — Leverage existing expertise

---

## Platform Overview

### Windows

| Technology | Language | Use Case                                      |
| ---------- | -------- | --------------------------------------------- |
| .NET MAUI  | C#       | Cross-platform (Windows, macOS, iOS, Android) |
| WPF        | C#       | Windows-only enterprise apps                  |
| WinUI 3    | C#, C++  | Modern Windows apps                           |
| Win32      | C, C++   | Low-level, legacy                             |

### macOS

| Technology | Language     | Use Case         |
| ---------- | ------------ | ---------------- |
| SwiftUI    | Swift        | Modern Mac apps  |
| AppKit     | Swift, Obj-C | Full control     |
| Catalyst   | Swift        | iPad apps on Mac |

### Linux

| Technology     | Language        | Use Case                 |
| -------------- | --------------- | ------------------------ |
| GTK            | C, Rust, Python | GNOME apps               |
| Qt             | C++, Python     | KDE apps, cross-platform |
| Electron/Tauri | JS/Rust         | Cross-platform           |

---

## Hybrid Approach

### Native Shell + Web Content

Use native for:

- Window chrome and menus
- System tray integration
- File system access
- Background services

Use web views for:

- Main UI content
- Cross-platform consistency
- Rapid UI iteration

```swift
// macOS: Native window with WKWebView
import WebKit

class ViewController: NSViewController {
    var webView: WKWebView!

    override func loadView() {
        let config = WKWebViewConfiguration()
        config.userContentController.add(self, name: "native")

        webView = WKWebView(frame: .zero, configuration: config)
        view = webView
    }

    override func viewDidLoad() {
        super.viewDidLoad()
        webView.loadFileURL(
            Bundle.main.url(forResource: "index", withExtension: "html")!,
            allowingReadAccessTo: Bundle.main.bundleURL
        )
    }
}

extension ViewController: WKScriptMessageHandler {
    func userContentController(_ controller: WKUserContentController,
                              didReceive message: WKScriptMessage) {
        // Handle messages from web content
        if message.name == "native" {
            handleNativeCall(message.body)
        }
    }
}
```

---

## Platform Conventions

### Windows

- **Title bar** — Minimize, maximize, close on right
- **Menus** — Alt key access, underlined accelerators
- **Settings** — Usually in a separate window or panel
- **Notifications** — System tray, action center
- **DPI** — Handle high-DPI displays

### macOS

- **Menu bar** — Always at top of screen
- **Window controls** — Close, minimize, zoom on left
- **Settings** — Preferences window (⌘,)
- **Dock** — App icon with badges, menus
- **Gestures** — Swipe, pinch, force touch

### Linux

- **Varies by desktop** — GNOME, KDE, etc.
- **System tray** — May or may not exist
- **Packaging** — AppImage, Flatpak, Snap, deb, rpm
- **Theming** — Respect system theme

---

## Cross-Platform Native

### .NET MAUI (Recommended for C# Teams)

.NET MAUI (Multi-platform App UI) is the evolution of Xamarin.Forms. One codebase for Windows, macOS, iOS, and Android.

```csharp
// MainPage.xaml.cs
public partial class MainPage : ContentPage
{
    private int count = 0;

    public MainPage()
    {
        InitializeComponent();
    }

    private void OnCounterClicked(object sender, EventArgs e)
    {
        count++;
        CounterBtn.Text = $"Clicked {count} times";
    }
}
```

```xml
<!-- MainPage.xaml -->
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui">
    <VerticalStackLayout Spacing="25" Padding="30">
        <Label Text="Hello, World!" FontSize="32" />
        <Button x:Name="CounterBtn" Text="Click me" Clicked="OnCounterClicked" />
    </VerticalStackLayout>
</ContentPage>
```

#### Platform-Specific Code

```csharp
// Conditional compilation
#if WINDOWS
    // Windows-specific
#elif MACCATALYST
    // macOS-specific
#elif IOS
    // iOS-specific
#elif ANDROID
    // Android-specific
#endif

// Or use dependency injection
public interface IPlatformService
{
    string GetPlatformInfo();
}

// Register platform-specific implementations in MauiProgram.cs
```

#### Why MAUI?

- **C# everywhere** — Same language for UI, business logic, and backend
- **Native controls** — Uses actual platform widgets
- **Hot reload** — Fast iteration
- **Enterprise ready** — Strong tooling, corporate support
- **Mobile + Desktop** — One codebase for all platforms

### Qt

```cpp
// Qt C++ - works on Windows, macOS, Linux
#include <QApplication>
#include <QMainWindow>
#include <QPushButton>

int main(int argc, char *argv[]) {
    QApplication app(argc, argv);

    QMainWindow window;
    QPushButton *button = new QPushButton("Click me", &window);

    QObject::connect(button, &QPushButton::clicked, []() {
        qDebug() << "Button clicked!";
    });

    window.setCentralWidget(button);
    window.show();

    return app.exec();
}
```

---

## Recommendation

```
Need maximum performance or deep OS integration?
├── Yes → Native (platform-specific)
└── No
    └── Cross-platform important?
        ├── Yes → Tauri (preferred) or Electron
        └── No → Native for that platform
```

For most applications, **Tauri or Electron is sufficient** and provides faster development with cross-platform support.

---

## See Also

- `tauri.md` — Recommended cross-platform approach
- `electron.md` — Alternative cross-platform
- `distribution.md` — Packaging for all platforms
