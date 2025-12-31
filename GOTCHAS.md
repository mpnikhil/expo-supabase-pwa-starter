# Critical Gotchas & Workarounds

This document contains hard-won lessons from production deployments. Read before starting development.

## Edge Functions

### 1. Always Deploy with `--no-verify-jwt`

**Problem:** Edge functions return 401 "Invalid JWT" even with valid tokens.

**Cause:** When `verify_jwt: true` (default), the Supabase gateway validates the JWT *before* your function code runs. This breaks:
- Service-role calls between functions
- Some valid user tokens (gateway is stricter than function auth)

**Solution:**
```bash
# ALWAYS deploy like this
npx supabase functions deploy my-function --no-verify-jwt
```

**Is this secure?** Yes, because:
1. Your function still checks the Authorization header
2. You validate with `supabase.auth.getUser()` in your code
3. All DB queries respect RLS policies

**Affected Pattern:**
```typescript
// In your edge function
import { createClient } from 'jsr:@supabase/supabase-js@2';

Deno.serve(async (req) => {
  // Manually validate auth
  const authHeader = req.headers.get('Authorization');
  if (!authHeader) {
    return new Response(JSON.stringify({ error: 'Unauthorized' }), { status: 401 });
  }

  const supabase = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_ANON_KEY')!,
    { global: { headers: { Authorization: authHeader } } }
  );

  const { data: { user }, error } = await supabase.auth.getUser();
  if (error || !user) {
    return new Response(JSON.stringify({ error: 'Invalid token' }), { status: 401 });
  }

  // Proceed with function logic...
});
```

### 2. Use JSR Imports, Not NPM

**Wrong:**
```typescript
import { createClient } from 'npm:@supabase/supabase-js@2';
```

**Correct:**
```typescript
import { createClient } from 'jsr:@supabase/supabase-js@2';
```

---

## Timezone Handling

### 3. Never Use `toISOString()` for Local Dates

**Problem:** Dates shift by 1 day for users in PST/other timezones.

**Cause:** `toISOString()` converts to UTC before extracting the date string.

```typescript
// Dec 28, 11 PM PST = Dec 29 UTC
const date = new Date('2025-12-28T23:00:00-08:00');
date.toISOString().split('T')[0];  // Returns "2025-12-29" - WRONG!
```

**Solution:**
```typescript
// Use local date components
function formatLocalDate(date: Date): string {
  return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}-${String(date.getDate()).padStart(2, '0')}`;
}
```

### 4. PST Conversion in Edge Functions

```typescript
function getPSTDate(): string {
  const now = new Date();
  const pstDate = new Date(now.toLocaleString("en-US", { timeZone: "America/Los_Angeles" }));
  return formatLocalDate(pstDate);
}
```

---

## Mobile Auth Performance

### 5. Call `startAutoRefresh()` on App Focus

**Problem:** `getSession()` blocks for 5-15+ seconds on mobile.

**Cause:** When access token expires, SDK makes a network call to refresh. On slow mobile networks, this blocks UI.

**Solution:**
```typescript
import { AppState, Platform } from 'react-native';

// In AuthContext
useEffect(() => {
  if (Platform.OS !== 'web') {
    const handleAppStateChange = (nextAppState: string) => {
      if (nextAppState === 'active') {
        supabase.auth.startAutoRefresh();  // Refresh proactively
      } else {
        supabase.auth.stopAutoRefresh();
      }
    };

    const sub = AppState.addEventListener('change', handleAppStateChange);

    // Start immediately if active
    if (AppState.currentState === 'active') {
      supabase.auth.startAutoRefresh();
    }

    return () => sub.remove();
  }
}, []);
```

### 6. Use Session from Context, Don't Call `getSession()` in Hooks

**Problem:** Multiple `getSession()` calls create redundant network requests.

**Solution:** Get session from AuthContext, not by calling `getSession()` in every hook.

---

## Photo Upload

### 7. Platform-Specific Encoding

Web and native require different upload formats:

```typescript
import { Platform } from 'react-native';
import { decode } from 'base64-arraybuffer';

async function uploadPhoto(photoBase64: string, userId: string): Promise<string> {
  const fileName = `${userId}/${Date.now()}.jpg`;

  let uploadBody: Blob | ArrayBuffer;

  if (Platform.OS === 'web') {
    // Web: Convert base64 to Blob
    const byteCharacters = atob(photoBase64);
    const byteNumbers = new Array(byteCharacters.length);
    for (let i = 0; i < byteCharacters.length; i++) {
      byteNumbers[i] = byteCharacters.charCodeAt(i);
    }
    const byteArray = new Uint8Array(byteNumbers);
    uploadBody = new Blob([byteArray], { type: 'image/jpeg' });
  } else {
    // Native: Decode base64 to ArrayBuffer
    uploadBody = decode(photoBase64);
  }

  const { error } = await supabase.storage
    .from('avatars')
    .upload(fileName, uploadBody, {
      contentType: 'image/jpeg',
      upsert: true,
    });

  if (error) throw error;

  const { data } = supabase.storage.from('avatars').getPublicUrl(fileName);
  return data.publicUrl;
}
```

### 8. Image Compression Settings

```typescript
// Compress to ~200KB to save storage
const result = await ImagePicker.launchImageLibraryAsync({
  mediaTypes: ImagePicker.MediaTypeOptions.Images,
  allowsEditing: true,
  aspect: [1, 1],  // Square for avatars
  quality: 0.3,    // Aggressive compression
  base64: true,
});
```

---

## Push Notifications

### 9. Test in Regular Browser, Not Incognito

**Problem:** Push notifications fail silently in incognito mode.

**Why:** Incognito doesn't support:
- Persistent service workers
- Push subscriptions
- Saved notification permissions

**Solution:** Always test push in regular browser window.

### 10. iOS PWA Requirements

For push to work on iOS:
1. User must use Safari
2. Must add app to home screen
3. Must open from home screen (not Safari)
4. iOS 16.4+ required
5. Must enable "Show Previews" in Settings → Notifications → YourApp

### 11. VAPID Keys Must Match

Both must use the same key pair:
- Client: `EXPO_PUBLIC_VAPID_PUBLIC_KEY` in `.env`
- Server: `VAPID_PUBLIC_KEY` and `VAPID_PRIVATE_KEY` in Supabase secrets

Generate keys:
```javascript
// scripts/generate-vapid-keys.js
const webpush = require('web-push');
const vapidKeys = webpush.generateVAPIDKeys();
console.log('Public Key:', vapidKeys.publicKey);
console.log('Private Key:', vapidKeys.privateKey);
```

### 12. Use `web-push` Library, Not Manual Encryption

Manual Web Push encryption has subtle bugs. Use the library:

```typescript
// In edge function
import webpush from 'npm:web-push@3.6.7';

webpush.setVapidDetails(
  Deno.env.get('VAPID_SUBJECT')!,
  Deno.env.get('VAPID_PUBLIC_KEY')!,
  Deno.env.get('VAPID_PRIVATE_KEY')!
);

await webpush.sendNotification(subscription, JSON.stringify(payload));
```

---

## Web Platform Compatibility

### 13. `Alert.alert()` Doesn't Work on Web

```typescript
import { Platform, Alert } from 'react-native';

function showConfirm(message: string, onConfirm: () => void) {
  if (Platform.OS === 'web') {
    if (window.confirm(message)) {
      onConfirm();
    }
  } else {
    Alert.alert('Confirm', message, [
      { text: 'Cancel', style: 'cancel' },
      { text: 'OK', onPress: onConfirm },
    ]);
  }
}
```

### 14. iOS Typography LineHeight

React Native Web interprets relative lineHeight differently than native.

**Problem:** Garbled/overlapping text on iOS Safari.

**Solution:** Use explicit pixel values:
```typescript
// WRONG
{ lineHeight: 1.5 }

// CORRECT
{ lineHeight: 24 }  // Explicit pixel value
```

---

## Database

### 15. Add Indexes on Foreign Keys

Supabase doesn't auto-create indexes on FK columns. Add them:

```sql
CREATE INDEX idx_rides_driver_id ON public.rides(driver_id);
CREATE INDEX idx_bookings_ride_id ON public.bookings(ride_id);
CREATE INDEX idx_bookings_rider_id ON public.bookings(rider_id);
```

### 16. RLS Performance: Use `(select auth.uid())`

Wrapping in subquery can improve performance:
```sql
-- More efficient
WHERE user_id = (select auth.uid())
```

---

## Session Storage

### 17. Incognito Mode Fallback

`localStorage` fails in incognito. Use fallback:

```typescript
const memoryStorage: Record<string, string> = {};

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
```

### 18. Native: Use expo-secure-store

Sessions are encrypted at rest:
```typescript
const storage = Platform.OS === 'web'
  ? webStorageAdapter
  : createSecureStoreAdapter();  // Uses expo-secure-store
```

---

## Misc

### 19. iOS Location Permission Denied

Show specific instructions when location denied on iOS:
- Safari: Settings → Safari → Location → Ask or Allow
- PWA: Settings → Privacy → Location Services → YourApp → Allow

### 20. Service Worker Deep Links

Include query params in deep links for context:
```javascript
// In sw.js
case 'booking_request':
  return `/my-rides?viewRequests=${rideId}`;
```

### 21. Supabase CLI Tip

Use `npx supabase` instead of global install:
```bash
npx supabase functions deploy my-function --no-verify-jwt
npx supabase gen types typescript --project-id xxx > src/types/database.ts
```

### 22. Booking Status Flow

`none` → `requested` → `accepted`

Only unlock chat at `accepted` stage (after driver agrees).

### 23. Query Timeout Wrapper

Prevent infinite spinners:
```typescript
const { data } = await withTimeout(
  supabase.from('users').select('*'),
  'fetchUsers',
  10000  // 10 second timeout
);
```
