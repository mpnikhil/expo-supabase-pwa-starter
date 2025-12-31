# Security Best Practices

## Edge Function Authentication

### User-Facing Functions

Functions called from the client with user's JWT:

```typescript
Deno.serve(async (req) => {
  // Validate auth header exists
  const authHeader = req.headers.get('Authorization');
  if (!authHeader) {
    return new Response(JSON.stringify({ error: 'Unauthorized' }), { status: 401 });
  }

  // Create client with user's token
  const supabase = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_ANON_KEY')!,
    { global: { headers: { Authorization: authHeader } } }
  );

  // Validate the user
  const { data: { user }, error } = await supabase.auth.getUser();
  if (error || !user) {
    return new Response(JSON.stringify({ error: 'Invalid token' }), { status: 401 });
  }

  // User is authenticated, proceed...
  // All queries through this client respect RLS
});
```

### Internal/Service Functions

Functions called by triggers, cron jobs, or other edge functions:

```typescript
Deno.serve(async (req) => {
  // Check for service role key
  const authHeader = req.headers.get('Authorization');
  const expectedKey = `Bearer ${Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')}`;

  if (authHeader !== expectedKey) {
    return new Response(JSON.stringify({ error: 'Unauthorized' }), { status: 401 });
  }

  // Create admin client (bypasses RLS)
  const supabaseAdmin = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
  );

  // Proceed with admin operations...
});
```

### Database Triggers Calling Edge Functions

```sql
CREATE OR REPLACE FUNCTION call_edge_function()
RETURNS TRIGGER AS $$
BEGIN
  PERFORM net.http_post(
    url := 'https://your-project.supabase.co/functions/v1/my-function',
    headers := jsonb_build_object(
      'Content-Type', 'application/json',
      'Authorization', 'Bearer ' || current_setting('app.settings.service_role_key', true)
    ),
    body := jsonb_build_object('id', NEW.id)
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

## Session Storage Security

### Native Apps (iOS/Android)

Use `expo-secure-store` for encrypted session storage:

```typescript
import * as SecureStore from 'expo-secure-store';

const secureStoreAdapter = {
  getItem: (key: string) => SecureStore.getItemAsync(key),
  setItem: (key: string, value: string) => SecureStore.setItemAsync(key, value),
  removeItem: (key: string) => SecureStore.deleteItemAsync(key),
};

const supabase = createClient(url, key, {
  auth: { storage: secureStoreAdapter }
});
```

### Web Apps

Use localStorage with incognito fallback. Session persists but is cleared when browser storage is cleared:

```typescript
const webStorageAdapter = {
  getItem: (key: string) => {
    try {
      return Promise.resolve(localStorage.getItem(key));
    } catch {
      return Promise.resolve(memoryStorage[key] || null);
    }
  },
  // ...
};
```

## RLS Policy Patterns

### Never Expose Sensitive Data

```sql
-- BAD: Exposes all columns including email
CREATE POLICY "Public profiles" ON users FOR SELECT USING (true);

-- BETTER: Use view to limit columns
CREATE VIEW public_profiles AS
SELECT id, name, photo_url, bio, created_at
FROM users;

-- Grant access to view instead of table
GRANT SELECT ON public_profiles TO anon, authenticated;
```

### Prevent Self-Actions Where Inappropriate

```sql
-- Prevent users from booking their own items
CREATE POLICY "Create booking" ON bookings
  FOR INSERT WITH CHECK (
    auth.uid() = requester_id AND
    auth.uid() != (SELECT owner_id FROM items WHERE id = item_id)
  );
```

### Limit Destructive Actions

```sql
-- Only allow deletion if no active relationships
CREATE POLICY "Delete item" ON items
  FOR DELETE USING (
    auth.uid() = owner_id AND
    NOT EXISTS (SELECT 1 FROM bookings WHERE item_id = items.id AND status = 'active')
  );
```

## Input Validation

### Edge Function Input Validation

```typescript
// Validate and sanitize input
const body = await req.json();

// Required fields
if (!body.title || typeof body.title !== 'string') {
  return new Response(JSON.stringify({ error: 'Title is required' }), { status: 400 });
}

// Length limits
if (body.title.length > 100) {
  return new Response(JSON.stringify({ error: 'Title too long' }), { status: 400 });
}

// Enum validation
const validStatuses = ['open', 'closed', 'pending'];
if (body.status && !validStatuses.includes(body.status)) {
  return new Response(JSON.stringify({ error: 'Invalid status' }), { status: 400 });
}
```

### Database Constraints

```sql
-- Use CHECK constraints for validation
CREATE TABLE items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL CHECK (char_length(title) <= 100),
  status TEXT NOT NULL CHECK (status IN ('open', 'closed', 'pending')),
  price DECIMAL CHECK (price >= 0),
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

## Environment Variables

### Never Expose in Client

**Safe for client (.env):**
```env
EXPO_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=eyJ...  # Anon key is safe
EXPO_PUBLIC_VAPID_PUBLIC_KEY=BNM...   # Public key is safe
```

**Server-only (Supabase secrets):**
```bash
npx supabase secrets set SUPABASE_SERVICE_ROLE_KEY="eyJ..."
npx supabase secrets set VAPID_PRIVATE_KEY="..."
npx supabase secrets set RESEND_API_KEY="re_..."
```

## Storage Security

### Public Buckets

Only for truly public content (avatars, public images):

```sql
-- Public read, authenticated upload to own folder
CREATE POLICY "Public read" ON storage.objects
  FOR SELECT USING (bucket_id = 'avatars');

CREATE POLICY "User upload" ON storage.objects
  FOR INSERT WITH CHECK (
    bucket_id = 'avatars' AND
    auth.uid()::text = (storage.foldername(name))[1]
  );
```

### Private Buckets

For sensitive files (documents, private uploads):

```sql
-- Only owner can access
CREATE POLICY "Owner access" ON storage.objects
  FOR ALL USING (
    bucket_id = 'documents' AND
    auth.uid()::text = (storage.foldername(name))[1]
  );
```

## Account Deletion

Properly cascade delete all user data:

```typescript
// delete-account edge function
async function deleteAccount(userId: string) {
  // 1. Cancel active bookings (notify affected users)
  await supabaseAdmin.from('bookings')
    .update({ status: 'cancelled_by_deletion' })
    .eq('requester_id', userId)
    .in('status', ['pending', 'accepted']);

  // 2. Delete push subscriptions
  await supabaseAdmin.from('push_subscriptions')
    .delete()
    .eq('user_id', userId);

  // 3. Anonymize messages (keep content but remove sender reference)
  await supabaseAdmin.from('messages')
    .update({ sender_id: null })
    .eq('sender_id', userId);

  // 4. Delete user profile (cascades to owned items via FK)
  await supabaseAdmin.from('users')
    .delete()
    .eq('id', userId);

  // 5. Delete auth user
  await supabaseAdmin.auth.admin.deleteUser(userId);
}
```

## Security Checklist

Before launch:

- [ ] All edge functions deployed with `--no-verify-jwt` and handle auth internally
- [ ] Service-to-service calls use service role key
- [ ] Database triggers include authorization headers
- [ ] RLS enabled on all tables
- [ ] No service role key exposed to client
- [ ] Input validation on all edge functions
- [ ] Database CHECK constraints for enum values
- [ ] Storage buckets have appropriate policies
- [ ] Account deletion properly cascades
- [ ] No sensitive data in public RLS policies
