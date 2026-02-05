# Offline-First Mobile

Strategies for building apps that work without network connectivity.

---

## Why Offline-First?

- **Unreliable networks** — Mobile connections drop frequently
- **Better UX** — No loading spinners for cached data
- **Battery savings** — Fewer network requests
- **Global reach** — Works in low-connectivity areas

---

## Architecture

### Data Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│     UI      │ ←── │   Cache     │ ←── │    API      │
│             │     │  (Local DB) │ ──→ │   Server    │
└─────────────┘     └─────────────┘     └─────────────┘
                          ↑
                    Read from cache
                    Write to cache
                    Sync when online
```

### Principles

1. **Cache first** — Always read from local storage
2. **Background sync** — Update cache when online
3. **Optimistic updates** — Show changes immediately
4. **Conflict resolution** — Handle sync conflicts

---

## Local Storage Options

| Option | Best For | Platform |
|--------|----------|----------|
| AsyncStorage | Simple key-value | React Native |
| MMKV | Fast key-value | React Native |
| SQLite | Relational data | All |
| Realm | Complex objects | All |
| Room | Android relational | Android |
| Core Data | iOS relational | iOS |
| WatermelonDB | Large datasets, sync | React Native |

---

## Implementation

### React Native with WatermelonDB

```typescript
// schema.ts
import { appSchema, tableSchema } from '@nozbe/watermelondb';

export const schema = appSchema({
  version: 1,
  tables: [
    tableSchema({
      name: 'users',
      columns: [
        { name: 'name', type: 'string' },
        { name: 'email', type: 'string' },
        { name: 'synced_at', type: 'number', isOptional: true },
        { name: 'created_at', type: 'number' },
        { name: 'updated_at', type: 'number' },
      ],
    }),
  ],
});

// User.ts
import { Model } from '@nozbe/watermelondb';
import { field, date } from '@nozbe/watermelondb/decorators';

export class User extends Model {
  static table = 'users';

  @field('name') name!: string;
  @field('email') email!: string;
  @date('synced_at') syncedAt?: Date;
  @date('created_at') createdAt!: Date;
  @date('updated_at') updatedAt!: Date;
}
```

### Cache-First Pattern

```typescript
class UserRepository {
  constructor(
    private db: Database,
    private api: ApiClient
  ) {}

  // Always return cached data, refresh in background
  async getUsers(): Promise<User[]> {
    // Return cached immediately
    const cached = await this.db.get('users').query().fetch();
    
    // Refresh in background
    this.refreshUsers().catch(console.error);
    
    return cached;
  }

  private async refreshUsers(): Promise<void> {
    if (!navigator.onLine) return;
    
    try {
      const remote = await this.api.getUsers();
      
      await this.db.write(async () => {
        for (const user of remote) {
          await this.upsertUser(user);
        }
      });
    } catch (error) {
      console.error('Failed to refresh users:', error);
    }
  }

  private async upsertUser(data: UserData): Promise<void> {
    const existing = await this.db.get('users').find(data.id).catch(() => null);
    
    if (existing) {
      await existing.update((user) => {
        user.name = data.name;
        user.email = data.email;
        user.syncedAt = new Date();
      });
    } else {
      await this.db.get('users').create((user) => {
        user._raw.id = data.id;
        user.name = data.name;
        user.email = data.email;
        user.syncedAt = new Date();
      });
    }
  }
}
```

### Optimistic Updates

```typescript
async function updateUserName(userId: string, newName: string) {
  // 1. Update locally immediately
  const user = await db.get('users').find(userId);
  await db.write(async () => {
    await user.update((u) => {
      u.name = newName;
      u.syncedAt = null; // Mark as unsynced
    });
  });

  // 2. Try to sync with server
  try {
    await api.updateUser(userId, { name: newName });
    
    await db.write(async () => {
      await user.update((u) => {
        u.syncedAt = new Date();
      });
    });
  } catch (error) {
    // Keep local change, will retry on next sync
    queueForSync({ type: 'updateUser', userId, data: { name: newName } });
  }
}
```

---

## Sync Strategies

### Pull-Based (Simple)

```typescript
// Periodically fetch all data
async function syncAll() {
  const lastSync = await getLastSyncTime();
  const changes = await api.getChanges({ since: lastSync });
  
  await applyChanges(changes);
  await setLastSyncTime(Date.now());
}

// Run on app foreground and network reconnect
useEffect(() => {
  const unsubscribe = NetInfo.addEventListener((state) => {
    if (state.isConnected) {
      syncAll();
    }
  });
  return unsubscribe;
}, []);
```

### Push-Based (Real-time)

```typescript
// WebSocket for real-time updates
const socket = new WebSocket('wss://api.example.com/sync');

socket.onmessage = async (event) => {
  const change = JSON.parse(event.data);
  await applyChange(change);
};
```

### Conflict Resolution

```typescript
type ConflictStrategy = 'server-wins' | 'client-wins' | 'latest-wins' | 'manual';

async function resolveConflict(
  local: User,
  remote: User,
  strategy: ConflictStrategy
): Promise<User> {
  switch (strategy) {
    case 'server-wins':
      return remote;
    
    case 'client-wins':
      return local;
    
    case 'latest-wins':
      return local.updatedAt > remote.updatedAt ? local : remote;
    
    case 'manual':
      // Show UI for user to resolve
      return await showConflictResolutionUI(local, remote);
  }
}
```

---

## Network Status

### React Native

```typescript
import NetInfo from '@react-native-community/netinfo';

function useNetworkStatus() {
  const [isOnline, setIsOnline] = useState(true);

  useEffect(() => {
    const unsubscribe = NetInfo.addEventListener((state) => {
      setIsOnline(state.isConnected ?? false);
    });
    return unsubscribe;
  }, []);

  return isOnline;
}

// Usage
function App() {
  const isOnline = useNetworkStatus();
  
  return (
    <>
      {!isOnline && <OfflineBanner />}
      <MainContent />
    </>
  );
}
```

---

## Queue Operations

```typescript
interface QueuedOperation {
  id: string;
  type: string;
  data: unknown;
  createdAt: number;
  retries: number;
}

class OperationQueue {
  private queue: QueuedOperation[] = [];

  async add(type: string, data: unknown): Promise<void> {
    this.queue.push({
      id: uuid(),
      type,
      data,
      createdAt: Date.now(),
      retries: 0,
    });
    await this.persist();
  }

  async processQueue(): Promise<void> {
    while (this.queue.length > 0) {
      const op = this.queue[0];
      
      try {
        await this.execute(op);
        this.queue.shift();
        await this.persist();
      } catch (error) {
        op.retries++;
        if (op.retries >= 3) {
          this.queue.shift();
          await this.handleFailedOperation(op, error);
        }
        break; // Stop processing, retry later
      }
    }
  }

  private async execute(op: QueuedOperation): Promise<void> {
    switch (op.type) {
      case 'createUser':
        await api.createUser(op.data);
        break;
      case 'updateUser':
        await api.updateUser(op.data);
        break;
      // ...
    }
  }
}
```

---

## See Also

- `cross-platform.md` — Framework-specific storage
- `ios.md` — Core Data / SwiftData
- `android.md` — Room database
- `../api/` — API design for sync
