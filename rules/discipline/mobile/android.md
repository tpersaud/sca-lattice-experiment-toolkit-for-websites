# Android Development

Android-specific patterns for Kotlin and Jetpack Compose.

---

## When to Go Native Android

- **Google-specific features** — Wear OS, Auto, TV
- **Maximum performance** — Games, media apps
- **Deep OS integration** — Widgets, quick settings
- **Hardware access** — Specific sensors, NFC

---

## Jetpack Compose Basics

### Composable Functions

```kotlin
import androidx.compose.material3.*
import androidx.compose.runtime.*

@Composable
fun Counter() {
    var count by remember { mutableStateOf(0) }
    
    Column(
        modifier = Modifier.padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(
            text = "Count: $count",
            style = MaterialTheme.typography.headlineLarge
        )
        
        Spacer(modifier = Modifier.height(16.dp))
        
        Button(onClick = { count++ }) {
            Text("Increment")
        }
    }
}
```

### Custom Components

```kotlin
@Composable
fun PrimaryButton(
    text: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    enabled: Boolean = true
) {
    Button(
        onClick = onClick,
        modifier = modifier.fillMaxWidth(),
        enabled = enabled,
        shape = RoundedCornerShape(12.dp)
    ) {
        Text(
            text = text,
            style = MaterialTheme.typography.labelLarge
        )
    }
}
```

---

## State Management

### ViewModel with StateFlow

```kotlin
class UserViewModel(
    private val repository: UserRepository
) : ViewModel() {
    
    private val _uiState = MutableStateFlow(UserUiState())
    val uiState: StateFlow<UserUiState> = _uiState.asStateFlow()
    
    init {
        fetchUsers()
    }
    
    private fun fetchUsers() {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true) }
            
            try {
                val users = repository.getUsers()
                _uiState.update { it.copy(users = users, isLoading = false) }
            } catch (e: Exception) {
                _uiState.update { it.copy(error = e.message, isLoading = false) }
            }
        }
    }
}

data class UserUiState(
    val users: List<User> = emptyList(),
    val isLoading: Boolean = false,
    val error: String? = null
)

@Composable
fun UsersScreen(viewModel: UserViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsState()
    
    when {
        uiState.isLoading -> LoadingIndicator()
        uiState.error != null -> ErrorMessage(uiState.error!!)
        else -> UserList(uiState.users)
    }
}
```

---

## Navigation

### Compose Navigation

```kotlin
@Composable
fun AppNavigation() {
    val navController = rememberNavController()
    
    NavHost(navController = navController, startDestination = "home") {
        composable("home") {
            HomeScreen(
                onUserClick = { userId ->
                    navController.navigate("user/$userId")
                }
            )
        }
        
        composable(
            route = "user/{userId}",
            arguments = listOf(navArgument("userId") { type = NavType.StringType })
        ) { backStackEntry ->
            val userId = backStackEntry.arguments?.getString("userId")
            UserDetailScreen(userId = userId)
        }
        
        composable("settings") {
            SettingsScreen()
        }
    }
}
```

### Type-Safe Navigation (Compose 2.8+)

```kotlin
@Serializable
sealed class Route {
    @Serializable
    data object Home : Route()
    
    @Serializable
    data class UserDetail(val userId: String) : Route()
    
    @Serializable
    data object Settings : Route()
}

@Composable
fun AppNavigation() {
    val navController = rememberNavController()
    
    NavHost(navController = navController, startDestination = Route.Home) {
        composable<Route.Home> {
            HomeScreen(onUserClick = { navController.navigate(Route.UserDetail(it)) })
        }
        
        composable<Route.UserDetail> { backStackEntry ->
            val route = backStackEntry.toRoute<Route.UserDetail>()
            UserDetailScreen(userId = route.userId)
        }
    }
}
```

---

## Networking

### Retrofit + Coroutines

```kotlin
interface ApiService {
    @GET("users")
    suspend fun getUsers(): List<User>
    
    @GET("users/{id}")
    suspend fun getUser(@Path("id") id: String): User
    
    @POST("users")
    suspend fun createUser(@Body user: CreateUserRequest): User
}

class UserRepository(private val api: ApiService) {
    suspend fun getUsers(): Result<List<User>> = runCatching {
        api.getUsers()
    }
}
```

---

## Data Persistence

### DataStore (Preferences)

```kotlin
val Context.dataStore by preferencesDataStore(name = "settings")

object PreferencesKeys {
    val DARK_MODE = booleanPreferencesKey("dark_mode")
    val USER_TOKEN = stringPreferencesKey("user_token")
}

class SettingsRepository(private val dataStore: DataStore<Preferences>) {
    val darkMode: Flow<Boolean> = dataStore.data
        .map { it[PreferencesKeys.DARK_MODE] ?: false }
    
    suspend fun setDarkMode(enabled: Boolean) {
        dataStore.edit { it[PreferencesKeys.DARK_MODE] = enabled }
    }
}
```

### Room Database

```kotlin
@Entity
data class User(
    @PrimaryKey val id: String,
    val name: String,
    val email: String,
    val createdAt: Long
)

@Dao
interface UserDao {
    @Query("SELECT * FROM user")
    fun getAll(): Flow<List<User>>
    
    @Query("SELECT * FROM user WHERE id = :id")
    suspend fun getById(id: String): User?
    
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(user: User)
    
    @Delete
    suspend fun delete(user: User)
}

@Database(entities = [User::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao
}
```

---

## Material Design 3

### Theme Setup

```kotlin
@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit
) {
    val colorScheme = if (darkTheme) {
        dynamicDarkColorScheme(LocalContext.current)
    } else {
        dynamicLightColorScheme(LocalContext.current)
    }
    
    MaterialTheme(
        colorScheme = colorScheme,
        typography = Typography,
        content = content
    )
}
```

### Material Components

```kotlin
// Use semantic colors
MaterialTheme.colorScheme.primary
MaterialTheme.colorScheme.surface
MaterialTheme.colorScheme.onSurface

// Typography
MaterialTheme.typography.headlineLarge
MaterialTheme.typography.bodyMedium

// Material 3 components
Scaffold(
    topBar = { TopAppBar(title = { Text("Users") }) },
    floatingActionButton = {
        FloatingActionButton(onClick = { }) {
            Icon(Icons.Default.Add, contentDescription = "Add")
        }
    }
) { padding ->
    // Content
}
```

---

## See Also

- `navigation.md` — Navigation patterns
- `offline.md` — Offline storage with Room
- `cross-platform.md` — When to use cross-platform instead
