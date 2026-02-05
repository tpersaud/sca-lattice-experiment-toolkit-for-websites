# Mobile Navigation

Navigation patterns for mobile applications.

---

## Navigation Types

### Stack Navigation

Push/pop screens like a stack of cards.

```
[Home] → [List] → [Detail] → [Edit]
         ←back    ←back      ←back
```

Best for: Linear flows, drill-down content

### Tab Navigation

Persistent tabs at bottom/top.

```
┌─────────────────────────────────┐
│                                 │
│         Screen Content          │
│                                 │
├────────┬────────┬───────┬──────┤
│  Home  │ Search │ Cart  │ Profile
└────────┴────────┴───────┴──────┘
```

Best for: Top-level sections, quick switching

### Drawer Navigation

Hidden menu, revealed by gesture or button.

```
┌───────────────────────────────┐
│ ☰ App Title                   │
├───────────────────────────────┤
│                               │
│       Screen Content          │
│                               │
└───────────────────────────────┘
```

Best for: Many top-level items, secondary navigation

### Modal Navigation

Overlays current screen, requires dismissal.

```
┌─────────────────────────────────┐
│  ┌───────────────────────────┐  │
│  │                           │  │
│  │      Modal Content        │  │
│  │                           │  │
│  │          [Close]          │  │
│  └───────────────────────────┘  │
└─────────────────────────────────┘
```

Best for: Forms, alerts, confirmations

---

## React Native (React Navigation)

### Setup

```tsx
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';

type RootStackParamList = {
  Home: undefined;
  UserDetail: { userId: string };
  Settings: undefined;
};

const Stack = createNativeStackNavigator<RootStackParamList>();
const Tab = createBottomTabNavigator();
```

### Stack Navigator

```tsx
function AppNavigator() {
  return (
    <NavigationContainer>
      <Stack.Navigator initialRouteName="Home">
        <Stack.Screen 
          name="Home" 
          component={HomeScreen}
          options={{ title: 'Home' }}
        />
        <Stack.Screen 
          name="UserDetail" 
          component={UserDetailScreen}
          options={({ route }) => ({ title: `User ${route.params.userId}` })}
        />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

### Tab Navigator

```tsx
function TabNavigator() {
  return (
    <Tab.Navigator>
      <Tab.Screen 
        name="Home" 
        component={HomeStack}
        options={{
          tabBarIcon: ({ color, size }) => (
            <Icon name="home" color={color} size={size} />
          ),
        }}
      />
      <Tab.Screen 
        name="Search" 
        component={SearchScreen}
        options={{
          tabBarIcon: ({ color, size }) => (
            <Icon name="search" color={color} size={size} />
          ),
        }}
      />
      <Tab.Screen 
        name="Profile" 
        component={ProfileScreen}
        options={{
          tabBarIcon: ({ color, size }) => (
            <Icon name="person" color={color} size={size} />
          ),
        }}
      />
    </Tab.Navigator>
  );
}
```

### Navigation Actions

```tsx
import { useNavigation } from '@react-navigation/native';
import type { NativeStackNavigationProp } from '@react-navigation/native-stack';

type NavigationProp = NativeStackNavigationProp<RootStackParamList>;

function UserCard({ userId }: { userId: string }) {
  const navigation = useNavigation<NavigationProp>();

  return (
    <Pressable onPress={() => navigation.navigate('UserDetail', { userId })}>
      <Text>View User</Text>
    </Pressable>
  );
}

// Other navigation methods
navigation.goBack();
navigation.push('Screen');
navigation.replace('Screen');
navigation.reset({ index: 0, routes: [{ name: 'Home' }] });
```

---

## Deep Linking

### Configuration

```tsx
const linking = {
  prefixes: ['myapp://', 'https://myapp.com'],
  config: {
    screens: {
      Home: 'home',
      UserDetail: 'user/:userId',
      Settings: 'settings',
    },
  },
};

<NavigationContainer linking={linking}>
  {/* ... */}
</NavigationContainer>
```

### Universal Links (iOS) / App Links (Android)

```json
// apple-app-site-association (iOS)
{
  "applinks": {
    "apps": [],
    "details": [{
      "appID": "TEAM_ID.com.example.app",
      "paths": ["/user/*", "/settings"]
    }]
  }
}
```

```json
// assetlinks.json (Android)
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "com.example.app",
    "sha256_cert_fingerprints": ["..."]
  }
}]
```

---

## Navigation Patterns

### Authentication Flow

```tsx
function RootNavigator() {
  const { isAuthenticated } = useAuth();

  return (
    <Stack.Navigator screenOptions={{ headerShown: false }}>
      {isAuthenticated ? (
        <Stack.Screen name="Main" component={MainNavigator} />
      ) : (
        <Stack.Screen name="Auth" component={AuthNavigator} />
      )}
    </Stack.Navigator>
  );
}
```

### Nested Navigators

```tsx
// Tabs contain stacks
function MainNavigator() {
  return (
    <Tab.Navigator>
      <Tab.Screen name="HomeTab" component={HomeStack} />
      <Tab.Screen name="ProfileTab" component={ProfileStack} />
    </Tab.Navigator>
  );
}

function HomeStack() {
  return (
    <Stack.Navigator>
      <Stack.Screen name="Home" component={HomeScreen} />
      <Stack.Screen name="Detail" component={DetailScreen} />
    </Stack.Navigator>
  );
}
```

### Modal Screens

```tsx
<Stack.Navigator>
  <Stack.Group>
    <Stack.Screen name="Home" component={HomeScreen} />
    <Stack.Screen name="Detail" component={DetailScreen} />
  </Stack.Group>
  
  <Stack.Group screenOptions={{ presentation: 'modal' }}>
    <Stack.Screen name="CreatePost" component={CreatePostScreen} />
    <Stack.Screen name="EditProfile" component={EditProfileScreen} />
  </Stack.Group>
</Stack.Navigator>
```

---

## Best Practices

### Do

- **Preserve state** when switching tabs
- **Use deep links** for shareable screens
- **Animate transitions** appropriately
- **Show loading states** during navigation
- **Handle back button** on Android

### Don't

- **Nest too deeply** — Max 3-4 levels
- **Mix patterns randomly** — Be consistent
- **Block navigation** — Let users go back
- **Lose state** on rotation or background

---

## See Also

- `ios.md` — iOS NavigationStack
- `android.md` — Compose Navigation
- `cross-platform.md` — React Navigation setup
