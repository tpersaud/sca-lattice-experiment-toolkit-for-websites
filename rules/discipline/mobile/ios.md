# iOS Development

iOS-specific patterns for Swift and SwiftUI.

---

## When to Go Native iOS

- **Apple-exclusive features** — HealthKit, CarPlay, Widgets
- **Maximum performance** — Games, video editing
- **Deep OS integration** — Shortcuts, Spotlight
- **App Store optimization** — Better review chances

---

## SwiftUI Basics

### View Structure

```swift
import SwiftUI

struct ContentView: View {
    @State private var count = 0
    
    var body: some View {
        VStack(spacing: 20) {
            Text("Count: \(count)")
                .font(.largeTitle)
            
            Button("Increment") {
                count += 1
            }
            .buttonStyle(.borderedProminent)
        }
        .padding()
    }
}
```

### Custom Components

```swift
struct PrimaryButton: View {
    let title: String
    let action: () -> Void
    
    var body: some View {
        Button(action: action) {
            Text(title)
                .fontWeight(.semibold)
                .frame(maxWidth: .infinity)
                .padding()
                .background(Color.accentColor)
                .foregroundColor(.white)
                .cornerRadius(12)
        }
    }
}
```

---

## State Management

### Property Wrappers

```swift
// Local state
@State private var isLoading = false

// Observable object
@StateObject private var viewModel = UserViewModel()

// Environment
@Environment(\.colorScheme) var colorScheme

// Binding (two-way)
@Binding var text: String

// Published (in ObservableObject)
class UserViewModel: ObservableObject {
    @Published var user: User?
    @Published var error: Error?
}
```

### ViewModel Pattern

```swift
@MainActor
class UserViewModel: ObservableObject {
    @Published var users: [User] = []
    @Published var isLoading = false
    @Published var error: Error?
    
    private let apiService: APIService
    
    init(apiService: APIService = .shared) {
        self.apiService = apiService
    }
    
    func fetchUsers() async {
        isLoading = true
        defer { isLoading = false }
        
        do {
            users = try await apiService.getUsers()
        } catch {
            self.error = error
        }
    }
}

struct UsersView: View {
    @StateObject private var viewModel = UserViewModel()
    
    var body: some View {
        List(viewModel.users) { user in
            Text(user.name)
        }
        .task {
            await viewModel.fetchUsers()
        }
    }
}
```

---

## Navigation

### NavigationStack (iOS 16+)

```swift
struct ContentView: View {
    @State private var path = NavigationPath()
    
    var body: some View {
        NavigationStack(path: $path) {
            List {
                NavigationLink("Users", value: Route.users)
                NavigationLink("Settings", value: Route.settings)
            }
            .navigationDestination(for: Route.self) { route in
                switch route {
                case .users:
                    UsersView()
                case .settings:
                    SettingsView()
                case .userDetail(let id):
                    UserDetailView(userId: id)
                }
            }
        }
    }
}

enum Route: Hashable {
    case users
    case settings
    case userDetail(id: String)
}
```

---

## Networking

### Async/Await

```swift
class APIService {
    static let shared = APIService()
    
    private let baseURL = URL(string: "https://api.example.com")!
    
    func getUsers() async throws -> [User] {
        let url = baseURL.appendingPathComponent("users")
        let (data, response) = try await URLSession.shared.data(from: url)
        
        guard let httpResponse = response as? HTTPURLResponse,
              httpResponse.statusCode == 200 else {
            throw APIError.invalidResponse
        }
        
        return try JSONDecoder().decode([User].self, from: data)
    }
}

enum APIError: Error {
    case invalidResponse
    case decodingError
}
```

---

## Data Persistence

### UserDefaults

```swift
@propertyWrapper
struct UserDefault<T> {
    let key: String
    let defaultValue: T
    
    var wrappedValue: T {
        get { UserDefaults.standard.object(forKey: key) as? T ?? defaultValue }
        set { UserDefaults.standard.set(newValue, forKey: key) }
    }
}

class Settings {
    @UserDefault(key: "isDarkMode", defaultValue: false)
    static var isDarkMode: Bool
}
```

### SwiftData (iOS 17+)

```swift
import SwiftData

@Model
class User {
    var name: String
    var email: String
    var createdAt: Date
    
    init(name: String, email: String) {
        self.name = name
        self.email = email
        self.createdAt = Date()
    }
}

struct UsersView: View {
    @Query var users: [User]
    @Environment(\.modelContext) private var context
    
    var body: some View {
        List(users) { user in
            Text(user.name)
        }
    }
    
    func addUser() {
        let user = User(name: "John", email: "john@example.com")
        context.insert(user)
    }
}
```

---

## iOS Design Guidelines

### Human Interface Guidelines

- **Safe areas** — Respect notch and home indicator
- **Dynamic type** — Support accessibility text sizes
- **Dark mode** — Use semantic colors
- **Haptics** — Provide tactile feedback
- **SF Symbols** — Use system icons

```swift
// Semantic colors
Color.primary
Color.secondary
Color(.systemBackground)

// Dynamic type
Text("Title")
    .font(.title)
    .dynamicTypeSize(...DynamicTypeSize.xxxLarge)

// Haptics
let generator = UIImpactFeedbackGenerator(style: .medium)
generator.impactOccurred()

// SF Symbols
Image(systemName: "person.circle.fill")
```

---

## See Also

- `navigation.md` — Navigation patterns
- `offline.md` — Offline storage with Core Data/SwiftData
- `cross-platform.md` — When to use cross-platform instead
