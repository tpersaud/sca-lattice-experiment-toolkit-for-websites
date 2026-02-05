# Cross-Platform Mobile Development

Patterns for React Native, Flutter, NativeScript, Capacitor, and .NET MAUI.

---

## Framework Comparison

| Feature        | React Native      | Flutter          | NativeScript      | Capacitor         | .NET MAUI         |
| -------------- | ----------------- | ---------------- | ----------------- | ----------------- | ----------------- |
| Language       | JavaScript/TS     | Dart             | JavaScript/TS     | JavaScript/TS     | C#                |
| UI             | Native components | Custom rendering | Native components | Web views         | Native components |
| Performance    | Good              | Excellent        | Good              | Good (web limits) | Good              |
| App size       | Medium            | Larger           | Medium            | Smaller           | Medium            |
| Hot reload     | ✅                | ✅               | ✅                | ✅                | ✅                |
| Web support    | Limited           | ✅               | Limited           | ✅                | ❌                |
| Desktop        | ❌                | ✅               | ❌                | ✅                | ✅                |
| Learning curve | Low (React)       | Medium (Dart)    | Low (Angular/Vue) | Low (Web)         | Medium (C#)       |

---

## React Native

### Project Structure

```
src/
├── components/        # Shared UI components
├── screens/           # Screen components
├── navigation/        # Navigation config
├── hooks/             # Custom hooks
├── services/          # API, storage, etc.
├── store/             # State management
├── utils/             # Helpers
└── types/             # TypeScript types
```

### Component Pattern

```tsx
import { StyleSheet, View, Text, Pressable } from 'react-native';

interface ButtonProps {
  title: string;
  onPress: () => void;
  variant?: 'primary' | 'secondary';
}

export function Button({ title, onPress, variant = 'primary' }: ButtonProps) {
  return (
    <Pressable
      style={({ pressed }) => [
        styles.button,
        styles[variant],
        pressed && styles.pressed,
      ]}
      onPress={onPress}
    >
      <Text style={[styles.text, styles[`${variant}Text`]]}>{title}</Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  button: {
    paddingVertical: 12,
    paddingHorizontal: 24,
    borderRadius: 8,
  },
  primary: {
    backgroundColor: '#3b82f6',
  },
  secondary: {
    backgroundColor: 'transparent',
    borderWidth: 1,
    borderColor: '#3b82f6',
  },
  pressed: {
    opacity: 0.8,
  },
  text: {
    fontSize: 16,
    fontWeight: '600',
    textAlign: 'center',
  },
  primaryText: {
    color: '#ffffff',
  },
  secondaryText: {
    color: '#3b82f6',
  },
});
```

### Platform-Specific Code

```tsx
import { Platform } from 'react-native';

// Inline
const styles = StyleSheet.create({
  shadow: Platform.select({
    ios: {
      shadowColor: '#000',
      shadowOffset: { width: 0, height: 2 },
      shadowOpacity: 0.1,
      shadowRadius: 4,
    },
    android: {
      elevation: 4,
    },
  }),
});

// File-based
// Button.ios.tsx
// Button.android.tsx
import { Button } from './Button'; // Auto-resolves
```

---

## Flutter

### Project Structure

```
lib/
├── main.dart
├── app/
│   ├── app.dart           # App widget
│   └── routes.dart        # Route definitions
├── features/
│   └── auth/
│       ├── screens/
│       ├── widgets/
│       └── providers/
├── shared/
│   ├── widgets/
│   ├── services/
│   └── models/
└── core/
    ├── theme/
    └── utils/
```

### Widget Pattern

```dart
import 'package:flutter/material.dart';

enum ButtonVariant { primary, secondary }

class AppButton extends StatelessWidget {
  final String title;
  final VoidCallback onPressed;
  final ButtonVariant variant;

  const AppButton({
    super.key,
    required this.title,
    required this.onPressed,
    this.variant = ButtonVariant.primary,
  });

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: onPressed,
      style: ElevatedButton.styleFrom(
        backgroundColor: variant == ButtonVariant.primary
            ? Theme.of(context).primaryColor
            : Colors.transparent,
        padding: const EdgeInsets.symmetric(vertical: 12, horizontal: 24),
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(8),
        ),
      ),
      child: Text(title),
    );
  }
}
```

---

## Capacitor

### Setup with Existing Web App

```bash
npm install @capacitor/core @capacitor/cli
npx cap init

npm install @capacitor/ios @capacitor/android
npx cap add ios
npx cap add android
```

### Native API Access

```typescript
import { Capacitor } from '@capacitor/core';
import { Camera, CameraResultType } from '@capacitor/camera';
import { Geolocation } from '@capacitor/geolocation';

// Check platform
if (Capacitor.isNativePlatform()) {
  // Native-only code
}

// Camera
const takePicture = async () => {
  const image = await Camera.getPhoto({
    quality: 90,
    resultType: CameraResultType.Uri,
  });
  return image.webPath;
};

// Geolocation
const getLocation = async () => {
  const position = await Geolocation.getCurrentPosition();
  return {
    lat: position.coords.latitude,
    lng: position.coords.longitude,
  };
};
```

### Build and Deploy

```bash
# Build web app
npm run build

# Sync to native projects
npx cap sync

# Open in Xcode/Android Studio
npx cap open ios
npx cap open android
```

---

## NativeScript

NativeScript provides direct access to native APIs with JavaScript/TypeScript. Works with Angular, Vue, React, or vanilla JS.

### Setup

```bash
npm install -g nativescript
ns create myapp --template @nativescript/template-blank-ts

# Or with Angular
ns create myapp --template @nativescript/template-hello-world-ng

# Or with Vue
ns create myapp --template @nativescript/template-blank-vue
```

### Component Example (Angular)

```typescript
// home.component.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-home',
  template: `
    <ActionBar title="My App"></ActionBar>
    <StackLayout>
      <Label text="Hello, NativeScript!" class="title"></Label>
      <Button text="Tap me" (tap)="onTap()"></Button>
      <Label [text]="message"></Label>
    </StackLayout>
  `,
})
export class HomeComponent {
  message = '';
  count = 0;

  onTap() {
    this.count++;
    this.message = `Tapped ${this.count} times`;
  }
}
```

### Native API Access

```typescript
import { Application, isIOS, isAndroid } from '@nativescript/core';

// Direct native API access
if (isIOS) {
  const device = UIDevice.currentDevice;
  console.log(device.systemVersion);
}

if (isAndroid) {
  const context = Application.android.context;
  const packageInfo = context
    .getPackageManager()
    .getPackageInfo(context.getPackageName(), 0);
  console.log(packageInfo.versionName);
}
```

### Why NativeScript?

- **True native** — Direct API access, no bridge overhead
- **Angular/Vue support** — Use familiar frameworks
- **Code sharing** — Share code with web apps
- **Native UI** — Platform-native components

---

## .NET MAUI (Mobile)

For C# teams, MAUI provides mobile + desktop from one codebase.

```csharp
// MainPage.xaml.cs
public partial class MainPage : ContentPage
{
    int count = 0;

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

See `../desktop/native.md` for full MAUI coverage.

---

## Shared Patterns

### State Management

```typescript
// React Native - Zustand
import { create } from 'zustand';

interface AuthStore {
  user: User | null;
  login: (user: User) => void;
  logout: () => void;
}

const useAuthStore = create<AuthStore>((set) => ({
  user: null,
  login: (user) => set({ user }),
  logout: () => set({ user: null }),
}));
```

### API Layer

```typescript
// Shared API client
class ApiClient {
  private baseUrl: string;
  private token: string | null = null;

  constructor(baseUrl: string) {
    this.baseUrl = baseUrl;
  }

  setToken(token: string) {
    this.token = token;
  }

  async request<T>(endpoint: string, options?: RequestInit): Promise<T> {
    const response = await fetch(`${this.baseUrl}${endpoint}`, {
      ...options,
      headers: {
        'Content-Type': 'application/json',
        ...(this.token && { Authorization: `Bearer ${this.token}` }),
        ...options?.headers,
      },
    });

    if (!response.ok) {
      throw new ApiError(response.status, await response.json());
    }

    return response.json();
  }
}
```

---

## Performance Tips

- **Lazy load screens** — Don't load everything upfront
- **Optimize images** — Use appropriate sizes, WebP format
- **Minimize re-renders** — Memoize components and callbacks
- **Use native drivers** — For animations
- **Profile regularly** — Use platform profilers

---

## See Also

- `navigation.md` — Navigation patterns
- `offline.md` — Offline support
- `../../lang/javascript/` — JS/TS patterns
