# PWA & Push Notifications

## PWA Setup

### manifest.json

Create `public/manifest.json`:

```json
{
  "name": "My App Name",
  "short_name": "MyApp",
  "description": "Description of your app",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#FAFAF9",
  "theme_color": "#1C1917",
  "orientation": "portrait",
  "icons": [
    { "src": "/icon-72.png", "sizes": "72x72", "type": "image/png" },
    { "src": "/icon-96.png", "sizes": "96x96", "type": "image/png" },
    { "src": "/icon-128.png", "sizes": "128x128", "type": "image/png" },
    { "src": "/icon-144.png", "sizes": "144x144", "type": "image/png" },
    { "src": "/icon-152.png", "sizes": "152x152", "type": "image/png" },
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icon-384.png", "sizes": "384x384", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" },
    { "src": "/icon-maskable-192.png", "sizes": "192x192", "type": "image/png", "purpose": "maskable" },
    { "src": "/icon-maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ],
  "shortcuts": [
    {
      "name": "Search",
      "url": "/search",
      "icons": [{ "src": "/icon-search.png", "sizes": "96x96" }]
    }
  ]
}
```

### Service Worker

Create `public/sw.js`:

```javascript
const CACHE_NAME = 'my-app-v1.0.0';

// Install event
self.addEventListener('install', (event) => {
  console.log('[SW] Installing...');
  self.skipWaiting();
});

// Activate event
self.addEventListener('activate', (event) => {
  console.log('[SW] Activating...');
  event.waitUntil(
    caches.keys().then((cacheNames) => {
      return Promise.all(
        cacheNames
          .filter((name) => name !== CACHE_NAME)
          .map((name) => caches.delete(name))
      );
    })
  );
  self.clients.claim();
});

// Push event - handle incoming push notifications
self.addEventListener('push', (event) => {
  console.log('[SW] Push received:', event);

  let data = { title: 'New Notification', body: '', data: {} };

  if (event.data) {
    try {
      data = event.data.json();
    } catch (e) {
      data.body = event.data.text();
    }
  }

  const options = {
    body: data.body || '',
    icon: '/icon-192.png',
    badge: '/icon-72.png',
    tag: data.data?.type || 'default',
    data: data.data || {},
    // iOS Safari doesn't support actions, vibrate, or requireInteraction
    ...(!/iPhone|iPad|iPod/.test(navigator.userAgent) && {
      actions: [{ action: 'open', title: 'Open' }],
      vibrate: [200, 100, 200],
      requireInteraction: true,
    }),
  };

  event.waitUntil(
    self.registration.showNotification(data.title, options)
  );
});

// Notification click - handle deep linking
self.addEventListener('notificationclick', (event) => {
  console.log('[SW] Notification clicked:', event);

  event.notification.close();

  const data = event.notification.data || {};
  let url = '/';

  // Map notification types to URLs
  switch (data.type) {
    case 'new_message':
      url = `/chat/${data.room_id}`;
      break;
    case 'booking_request':
      url = data.item_id ? `/items/${data.item_id}?viewRequest=true` : '/dashboard';
      break;
    case 'booking_accepted':
      url = data.item_id ? `/items/${data.item_id}` : '/dashboard';
      break;
    default:
      url = '/';
  }

  event.waitUntil(
    clients.matchAll({ type: 'window', includeUncontrolled: true })
      .then((clientList) => {
        // Focus existing window if available
        for (const client of clientList) {
          if (client.url.includes(self.location.origin) && 'focus' in client) {
            client.navigate(url);
            return client.focus();
          }
        }
        // Open new window
        if (clients.openWindow) {
          return clients.openWindow(url);
        }
      })
  );
});
```

## Push Notifications Setup

### 1. Generate VAPID Keys

Create `scripts/generate-vapid-keys.js`:

```javascript
const webpush = require('web-push');
const vapidKeys = webpush.generateVAPIDKeys();
console.log('VAPID_PUBLIC_KEY=' + vapidKeys.publicKey);
console.log('VAPID_PRIVATE_KEY=' + vapidKeys.privateKey);
```

Run:
```bash
npm install web-push
node scripts/generate-vapid-keys.js
```

### 2. Configure Environment

**Client (.env):**
```env
EXPO_PUBLIC_VAPID_PUBLIC_KEY=BNM84IvlzNbnFVp4HY...
```

**Supabase Secrets:**
```bash
npx supabase secrets set VAPID_PUBLIC_KEY="BNM84IvlzNbnFVp4HY..."
npx supabase secrets set VAPID_PRIVATE_KEY="private-key-here..."
npx supabase secrets set VAPID_SUBJECT="mailto:admin@yourapp.com"
```

### 3. Push Notification Service

Create `src/services/pushNotifications.ts`:

```typescript
import { supabase } from '../lib/supabase';

const VAPID_PUBLIC_KEY = process.env.EXPO_PUBLIC_VAPID_PUBLIC_KEY;

export function isPushSupported(): boolean {
  return typeof window !== 'undefined' &&
    'serviceWorker' in navigator &&
    'PushManager' in window &&
    'Notification' in window;
}

export async function subscribeToPush(userId: string): Promise<boolean> {
  if (!isPushSupported()) return false;

  try {
    // Get permission
    const permission = await Notification.requestPermission();
    if (permission !== 'granted') return false;

    // Register service worker
    const registration = await navigator.serviceWorker.ready;

    // Subscribe to push
    const subscription = await registration.pushManager.subscribe({
      userVisibleOnly: true,
      applicationServerKey: urlBase64ToUint8Array(VAPID_PUBLIC_KEY!),
    });

    const json = subscription.toJSON();

    // Save to database
    await supabase.from('push_subscriptions').upsert({
      user_id: userId,
      endpoint: json.endpoint!,
      keys: {
        p256dh: json.keys!.p256dh,
        auth: json.keys!.auth,
      },
    }, {
      onConflict: 'user_id,endpoint',
    });

    return true;
  } catch (error) {
    console.error('Push subscription failed:', error);
    return false;
  }
}

export async function unsubscribeFromPush(userId: string): Promise<boolean> {
  try {
    const registration = await navigator.serviceWorker.ready;
    const subscription = await registration.pushManager.getSubscription();

    if (subscription) {
      await subscription.unsubscribe();
      await supabase
        .from('push_subscriptions')
        .delete()
        .eq('user_id', userId)
        .eq('endpoint', subscription.endpoint);
    }

    return true;
  } catch (error) {
    console.error('Unsubscribe failed:', error);
    return false;
  }
}

function urlBase64ToUint8Array(base64String: string): Uint8Array {
  const padding = '='.repeat((4 - (base64String.length % 4)) % 4);
  const base64 = (base64String + padding).replace(/-/g, '+').replace(/_/g, '/');
  const rawData = window.atob(base64);
  const outputArray = new Uint8Array(rawData.length);
  for (let i = 0; i < rawData.length; ++i) {
    outputArray[i] = rawData.charCodeAt(i);
  }
  return outputArray;
}
```

### 4. Send Push Edge Function

Create `supabase/functions/send-push/index.ts`:

```typescript
import "jsr:@supabase/functions-js/edge-runtime.d.ts";
import { createClient } from 'jsr:@supabase/supabase-js@2';
import webpush from 'npm:web-push@3.6.7';

webpush.setVapidDetails(
  Deno.env.get('VAPID_SUBJECT')!,
  Deno.env.get('VAPID_PUBLIC_KEY')!,
  Deno.env.get('VAPID_PRIVATE_KEY')!
);

Deno.serve(async (req) => {
  try {
    const { user_id, title, body, data } = await req.json();

    if (!user_id || !title) {
      return new Response(
        JSON.stringify({ error: 'Missing user_id or title' }),
        { status: 400, headers: { 'Content-Type': 'application/json' } }
      );
    }

    const supabaseAdmin = createClient(
      Deno.env.get('SUPABASE_URL')!,
      Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
    );

    // Get user's push subscriptions
    const { data: subscriptions } = await supabaseAdmin
      .from('push_subscriptions')
      .select('*')
      .eq('user_id', user_id);

    if (!subscriptions?.length) {
      return new Response(
        JSON.stringify({ sent: 0, failed: 0, message: 'No subscriptions' }),
        { status: 200, headers: { 'Content-Type': 'application/json' } }
      );
    }

    let sent = 0;
    let failed = 0;

    const payload = JSON.stringify({ title, body, data });

    for (const sub of subscriptions) {
      try {
        await webpush.sendNotification(
          {
            endpoint: sub.endpoint,
            keys: sub.keys,
          },
          payload
        );
        sent++;
      } catch (error: any) {
        failed++;
        // Remove expired subscriptions (410 Gone)
        if (error.statusCode === 410) {
          await supabaseAdmin
            .from('push_subscriptions')
            .delete()
            .eq('id', sub.id);
        }
      }
    }

    return new Response(
      JSON.stringify({ sent, failed }),
      { status: 200, headers: { 'Content-Type': 'application/json' } }
    );
  } catch (error) {
    return new Response(
      JSON.stringify({ error: error.message }),
      { status: 500, headers: { 'Content-Type': 'application/json' } }
    );
  }
});
```

Deploy:
```bash
npx supabase functions deploy send-push --no-verify-jwt
```

## iOS Install Prompt

Create `src/components/IOSInstallPrompt.tsx`:

```typescript
import React, { useState, useEffect } from 'react';
import { View, Text, TouchableOpacity, Modal, Platform, StyleSheet } from 'react-native';

export function IOSInstallPrompt() {
  const [showPrompt, setShowPrompt] = useState(false);

  useEffect(() => {
    if (Platform.OS !== 'web') return;

    const isIOS = /iPhone|iPad|iPod/.test(navigator.userAgent);
    const isStandalone = window.matchMedia('(display-mode: standalone)').matches ||
      (navigator as any).standalone === true;
    const dismissed = localStorage.getItem('ios-install-dismissed');

    if (isIOS && !isStandalone && !dismissed) {
      setShowPrompt(true);
    }
  }, []);

  const dismiss = () => {
    setShowPrompt(false);
    localStorage.setItem('ios-install-dismissed', 'true');
  };

  if (!showPrompt) return null;

  return (
    <Modal transparent animationType="fade" visible={showPrompt}>
      <View style={styles.overlay}>
        <View style={styles.modal}>
          <Text style={styles.title}>Install App</Text>
          <Text style={styles.body}>
            To receive notifications and get the best experience:
          </Text>
          <View style={styles.steps}>
            <Text style={styles.step}>1. Tap the Share button (box with arrow)</Text>
            <Text style={styles.step}>2. Scroll down and tap "Add to Home Screen"</Text>
            <Text style={styles.step}>3. Tap "Add" in the top right</Text>
          </View>
          <TouchableOpacity style={styles.button} onPress={dismiss}>
            <Text style={styles.buttonText}>Got it</Text>
          </TouchableOpacity>
        </View>
      </View>
    </Modal>
  );
}

const styles = StyleSheet.create({
  overlay: {
    flex: 1,
    backgroundColor: 'rgba(0,0,0,0.5)',
    justifyContent: 'center',
    alignItems: 'center',
    padding: 20,
  },
  modal: {
    backgroundColor: 'white',
    borderRadius: 12,
    padding: 24,
    width: '100%',
    maxWidth: 340,
  },
  title: {
    fontSize: 20,
    fontWeight: '600',
    marginBottom: 12,
    lineHeight: 28,
  },
  body: {
    fontSize: 16,
    color: '#666',
    marginBottom: 16,
    lineHeight: 24,
  },
  steps: {
    marginBottom: 20,
  },
  step: {
    fontSize: 15,
    marginBottom: 8,
    lineHeight: 22,
  },
  button: {
    backgroundColor: '#1C1917',
    padding: 14,
    borderRadius: 8,
    alignItems: 'center',
  },
  buttonText: {
    color: 'white',
    fontSize: 16,
    fontWeight: '600',
    lineHeight: 22,
  },
});
```

## Push Notifications Hook

Create `src/hooks/usePushNotifications.ts`:

```typescript
import { useState, useEffect, useCallback } from 'react';
import { Platform } from 'react-native';
import { useAuth } from '../contexts/AuthContext';
import {
  isPushSupported,
  subscribeToPush,
  unsubscribeFromPush,
} from '../services/pushNotifications';

export function usePushNotifications() {
  const { user } = useAuth();
  const [isSupported, setIsSupported] = useState(false);
  const [isSubscribed, setIsSubscribed] = useState(false);
  const [isLoading, setIsLoading] = useState(true);
  const [permission, setPermission] = useState<NotificationPermission | 'unsupported'>('unsupported');

  useEffect(() => {
    if (Platform.OS !== 'web') {
      setIsSupported(false);
      setIsLoading(false);
      return;
    }

    const supported = isPushSupported();
    setIsSupported(supported);

    if (supported) {
      setPermission(Notification.permission);
      checkSubscription();
    } else {
      setIsLoading(false);
    }
  }, []);

  const checkSubscription = async () => {
    try {
      const registration = await navigator.serviceWorker.ready;
      const subscription = await registration.pushManager.getSubscription();
      setIsSubscribed(!!subscription);
    } catch (error) {
      console.error('Check subscription error:', error);
    } finally {
      setIsLoading(false);
    }
  };

  const subscribe = useCallback(async () => {
    if (!user) return;
    setIsLoading(true);
    const success = await subscribeToPush(user.id);
    setIsSubscribed(success);
    if (success) setPermission('granted');
    setIsLoading(false);
  }, [user]);

  const unsubscribe = useCallback(async () => {
    if (!user) return;
    setIsLoading(true);
    await unsubscribeFromPush(user.id);
    setIsSubscribed(false);
    setIsLoading(false);
  }, [user]);

  return {
    isSupported,
    isSubscribed,
    isLoading,
    permission,
    subscribe,
    unsubscribe,
  };
}
```

## Troubleshooting

### Push Not Working on iOS
1. Must be installed to home screen (not Safari tab)
2. Must open from home screen
3. iOS 16.4+ required
4. Check Settings → Notifications → YourApp → Show Previews = Always

### Push Not Working in Browser
1. Don't test in incognito mode
2. Check browser allows notifications
3. Check macOS/Windows system allows browser notifications
4. Verify VAPID keys match between client and server

### Service Worker Not Registering
1. Must be served over HTTPS (or localhost)
2. sw.js must be in public root
3. Check browser DevTools → Application → Service Workers
