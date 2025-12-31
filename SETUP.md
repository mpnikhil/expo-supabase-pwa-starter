# Project Setup

## Prerequisites

- Node.js 18+
- Supabase CLI (`npm install -g supabase` or use `npx supabase`)
- Vercel CLI (`npm install -g vercel`)
- Porkbun account for domain

## 1. Initialize Expo Project

```bash
npx create-expo-app@latest my-app --template tabs
cd my-app
```

## 2. Install Dependencies

```bash
# Core
npm install @supabase/supabase-js expo-secure-store

# Navigation & UI
npm install expo-router expo-linking expo-constants

# Image handling
npm install expo-image-picker expo-image-manipulator

# Utilities
npm install base64-arraybuffer
```

## 3. Environment Setup

Create `.env` file:

```env
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
EXPO_PUBLIC_VAPID_PUBLIC_KEY=your-vapid-public-key
```

Add to `.gitignore`:
```
.env
.env.local
```

## 4. Supabase Client Setup

Create `src/lib/supabase.ts`:

```typescript
import { createClient } from '@supabase/supabase-js';
import { Platform } from 'react-native';
import type { Database } from '../types/database';

const supabaseUrl = process.env.EXPO_PUBLIC_SUPABASE_URL!;
const supabaseAnonKey = process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY!;

// In-memory fallback for incognito mode
const memoryStorage: Record<string, string> = {};

// Web storage with incognito fallback
const webStorageAdapter = {
  getItem: (key: string) => {
    try {
      return Promise.resolve(window.localStorage.getItem(key));
    } catch {
      return Promise.resolve(memoryStorage[key] || null);
    }
  },
  setItem: (key: string, value: string) => {
    try {
      window.localStorage.setItem(key, value);
    } catch {
      memoryStorage[key] = value;
    }
    return Promise.resolve();
  },
  removeItem: (key: string) => {
    try {
      window.localStorage.removeItem(key);
    } catch {
      delete memoryStorage[key];
    }
    return Promise.resolve();
  },
};

// Native secure storage
const createSecureStoreAdapter = () => {
  // Dynamic import to avoid web bundling issues
  const SecureStore = require('expo-secure-store');
  return {
    getItem: (key: string) => SecureStore.getItemAsync(key),
    setItem: (key: string, value: string) => SecureStore.setItemAsync(key, value),
    removeItem: (key: string) => SecureStore.deleteItemAsync(key),
  };
};

const storage = Platform.OS === 'web'
  ? webStorageAdapter
  : createSecureStoreAdapter();

export const supabase = createClient<Database>(supabaseUrl, supabaseAnonKey, {
  auth: {
    storage,
    autoRefreshToken: true,
    persistSession: true,
    detectSessionInUrl: Platform.OS === 'web',
    // Lock to prevent race conditions on native
    lock: Platform.OS === 'web' ? undefined : {
      acquire: () => Promise.resolve(),
      release: () => Promise.resolve(),
      update: () => Promise.resolve(),
      check: () => Promise.resolve(true),
    },
  },
});

// Utility: Wrap queries with timeout to prevent infinite spinners
export async function withTimeout<T>(
  promise: Promise<T>,
  label: string,
  timeoutMs: number = 20000
): Promise<T> {
  const start = Date.now();

  const timeoutPromise = new Promise<never>((_, reject) => {
    setTimeout(() => {
      reject(new Error(`${label} timed out after ${timeoutMs}ms`));
    }, timeoutMs);
  });

  try {
    const result = await Promise.race([promise, timeoutPromise]);
    console.log(`[${label}] completed in ${Date.now() - start}ms`);
    return result;
  } catch (error) {
    console.error(`[${label}] failed after ${Date.now() - start}ms:`, error);
    throw error;
  }
}
```

## 5. Auth Context Setup

Create `src/contexts/AuthContext.tsx`:

```typescript
import React, { createContext, useContext, useEffect, useState } from 'react';
import { AppState, Platform } from 'react-native';
import { Session, User } from '@supabase/supabase-js';
import { supabase, withTimeout } from '../lib/supabase';

interface AuthContextType {
  session: Session | null;
  user: User | null;
  profile: UserProfile | null;
  isLoading: boolean;
  signOut: () => Promise<void>;
  refreshProfile: () => Promise<void>;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const [session, setSession] = useState<Session | null>(null);
  const [profile, setProfile] = useState<UserProfile | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    // Initial session fetch
    const initAuth = async () => {
      try {
        const { data: { session } } = await withTimeout(
          supabase.auth.getSession(),
          'getSession',
          10000
        );
        setSession(session);
        if (session?.user) {
          await fetchProfile(session.user.id);
        }
      } catch (error) {
        console.error('Auth init error:', error);
      } finally {
        setIsLoading(false);
      }
    };

    initAuth();

    // Listen for auth changes
    const { data: { subscription } } = supabase.auth.onAuthStateChange(
      async (event, session) => {
        setSession(session);
        if (session?.user) {
          await fetchProfile(session.user.id);
        } else {
          setProfile(null);
        }
      }
    );

    // CRITICAL: Handle app state changes for mobile token refresh
    if (Platform.OS !== 'web') {
      const handleAppStateChange = (nextAppState: string) => {
        if (nextAppState === 'active') {
          supabase.auth.startAutoRefresh();
        } else {
          supabase.auth.stopAutoRefresh();
        }
      };

      const subscription = AppState.addEventListener('change', handleAppStateChange);

      // Start auto-refresh immediately if app is active
      if (AppState.currentState === 'active') {
        supabase.auth.startAutoRefresh();
      }

      return () => {
        subscription.remove();
        supabase.auth.stopAutoRefresh();
      };
    }

    return () => {
      subscription?.unsubscribe();
    };
  }, []);

  const fetchProfile = async (userId: string) => {
    try {
      const { data } = await withTimeout(
        supabase.from('users').select('*').eq('id', userId).single(),
        'fetchProfile',
        10000
      );
      setProfile(data);
    } catch (error) {
      console.error('Profile fetch error:', error);
    }
  };

  const signOut = async () => {
    await supabase.auth.signOut();
    setSession(null);
    setProfile(null);
  };

  const refreshProfile = async () => {
    if (session?.user) {
      await fetchProfile(session.user.id);
    }
  };

  return (
    <AuthContext.Provider value={{
      session,
      user: session?.user ?? null,
      profile,
      isLoading,
      signOut,
      refreshProfile,
    }}>
      {children}
    </AuthContext.Provider>
  );
}

export const useAuth = () => {
  const context = useContext(AuthContext);
  if (!context) throw new Error('useAuth must be used within AuthProvider');
  return context;
};
```

## 6. Folder Structure

Create this structure:

```bash
mkdir -p src/components src/contexts src/hooks src/lib src/services src/types
mkdir -p public scripts supabase/functions
```

## 7. Supabase Project Setup

```bash
# Login to Supabase
npx supabase login

# Link to your project
npx supabase link --project-ref your-project-id

# Initialize local development (optional)
npx supabase init
```

## 8. Generate TypeScript Types

```bash
npx supabase gen types typescript --project-id your-project-id > src/types/database.ts
```

## 9. PWA Setup

Create `public/manifest.json`:

```json
{
  "name": "My App",
  "short_name": "MyApp",
  "description": "My awesome PWA app",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#FAFAF9",
  "theme_color": "#1C1917",
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

Create `public/sw.js` (see PWA.md for full implementation).

## 10. Vercel Setup

Create `vercel.json`:

```json
{
  "buildCommand": "chmod +x scripts/build-web.sh && ./scripts/build-web.sh",
  "outputDirectory": "dist",
  "rewrites": [
    {
      "source": "/((?!_expo|icon-|favicon|apple-touch|manifest|sw\\.js).*)",
      "destination": "/index.html"
    }
  ]
}
```

Create `scripts/build-web.sh`:

```bash
#!/bin/bash
set -e

# Build Expo web
npx expo export --platform web

# Copy public assets
cp -r public/* dist/ 2>/dev/null || true

# Inject PWA meta tags into index.html
sed -i.bak 's|</head>|<link rel="manifest" href="/manifest.json"/><meta name="theme-color" content="#1C1917"/></head>|' dist/index.html
rm dist/index.html.bak

# Inject service worker registration
sed -i.bak "s|</body>|<script>if('serviceWorker' in navigator){navigator.serviceWorker.register('/sw.js');}</script></body>|" dist/index.html
rm dist/index.html.bak

echo "Build complete!"
```

## Next Steps

1. Set up database schema - see [SUPABASE.md](SUPABASE.md)
2. Review gotchas before coding - see [GOTCHAS.md](GOTCHAS.md)
3. Add push notifications - see [PWA.md](PWA.md)
4. Deploy to production - see [DEPLOYMENT.md](DEPLOYMENT.md)
