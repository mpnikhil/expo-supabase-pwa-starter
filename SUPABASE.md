# Supabase Patterns & Setup

## Initial Setup

### 1. Create Project

1. Go to [supabase.com](https://supabase.com)
2. Create new project
3. Note: Project ID, URL, anon key, service role key

### 2. Enable Extensions

```sql
-- PostGIS for geospatial queries
CREATE EXTENSION IF NOT EXISTS postgis;

-- pg_net for async HTTP calls from triggers
CREATE EXTENSION IF NOT EXISTS pg_net WITH SCHEMA extensions;

-- pg_cron for scheduled jobs
CREATE EXTENSION IF NOT EXISTS pg_cron WITH SCHEMA extensions;
```

## Common Table Patterns

### Users Table

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  email TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  photo_url TEXT,
  bio TEXT CHECK (char_length(bio) <= 200),
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Auto-update timestamp
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER users_updated_at
  BEFORE UPDATE ON users
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

### Push Subscriptions Table

```sql
CREATE TABLE push_subscriptions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  endpoint TEXT NOT NULL,
  keys JSONB NOT NULL,  -- { p256dh: string, auth: string }
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, endpoint)
);

CREATE INDEX idx_push_subscriptions_user_id ON push_subscriptions(user_id);
```

## RLS Policies

### Pattern: Public Read, Own Write

```sql
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

-- Anyone can read profiles
CREATE POLICY "Public profiles" ON users
  FOR SELECT USING (true);

-- Users can only update their own profile
CREATE POLICY "Update own profile" ON users
  FOR UPDATE USING (auth.uid() = id);

-- Users can only insert their own profile
CREATE POLICY "Insert own profile" ON users
  FOR INSERT WITH CHECK (auth.uid() = id);
```

### Pattern: Owner + Related Users Can Read

```sql
-- Example: bookings visible to rider AND ride driver
CREATE POLICY "Read own bookings" ON bookings
  FOR SELECT USING (
    rider_id = auth.uid() OR
    ride_id IN (SELECT id FROM rides WHERE driver_id = auth.uid())
  );
```

### Pattern: Partial Unique Index

```sql
-- Only one pending booking per user
CREATE UNIQUE INDEX one_pending_booking_per_user
ON bookings (user_id)
WHERE status = 'pending';
```

## Edge Functions

### Basic Pattern

```typescript
// supabase/functions/my-function/index.ts
import "jsr:@supabase/functions-js/edge-runtime.d.ts";
import { createClient } from 'jsr:@supabase/supabase-js@2';

Deno.serve(async (req) => {
  try {
    // 1. Validate auth
    const authHeader = req.headers.get('Authorization');
    if (!authHeader) {
      return new Response(
        JSON.stringify({ error: 'Missing authorization' }),
        { status: 401, headers: { 'Content-Type': 'application/json' } }
      );
    }

    // 2. Create Supabase client
    const supabase = createClient(
      Deno.env.get('SUPABASE_URL')!,
      Deno.env.get('SUPABASE_ANON_KEY')!,
      { global: { headers: { Authorization: authHeader } } }
    );

    // 3. Validate user
    const { data: { user }, error: authError } = await supabase.auth.getUser();
    if (authError || !user) {
      return new Response(
        JSON.stringify({ error: 'Invalid token' }),
        { status: 401, headers: { 'Content-Type': 'application/json' } }
      );
    }

    // 4. Parse request body
    const body = await req.json();

    // 5. Business logic here...

    return new Response(
      JSON.stringify({ success: true }),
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

### Deploy Command

```bash
# ALWAYS use --no-verify-jwt
npx supabase functions deploy my-function --no-verify-jwt
```

### Service-to-Service Calls

When one edge function calls another:

```typescript
// Use service role key for internal calls
const response = await fetch(
  `${Deno.env.get('SUPABASE_URL')}/functions/v1/send-push`,
  {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({ user_id, title, body }),
  }
);
```

## Storage

### Bucket Setup

```sql
-- Create bucket via SQL or Dashboard
INSERT INTO storage.buckets (id, name, public)
VALUES ('avatars', 'avatars', true);

-- File size limit (500KB)
UPDATE storage.buckets
SET file_size_limit = 512000
WHERE id = 'avatars';
```

### Storage RLS Policies

```sql
-- Users can upload to their own folder
CREATE POLICY "Avatar upload" ON storage.objects
  FOR INSERT WITH CHECK (
    bucket_id = 'avatars' AND
    auth.uid()::text = (storage.foldername(name))[1]
  );

-- Public read access
CREATE POLICY "Avatar public read" ON storage.objects
  FOR SELECT USING (bucket_id = 'avatars');

-- Users can update/delete their own files
CREATE POLICY "Avatar update" ON storage.objects
  FOR UPDATE USING (
    bucket_id = 'avatars' AND
    auth.uid()::text = (storage.foldername(name))[1]
  );

CREATE POLICY "Avatar delete" ON storage.objects
  FOR DELETE USING (
    bucket_id = 'avatars' AND
    auth.uid()::text = (storage.foldername(name))[1]
  );
```

## Realtime

### Subscribe to Changes

```typescript
const channel = supabase
  .channel(`messages:${roomId}`)
  .on(
    'postgres_changes',
    {
      event: 'INSERT',
      schema: 'public',
      table: 'messages',
      filter: `room_id=eq.${roomId}`
    },
    (payload) => {
      setMessages(prev => [...prev, payload.new]);
    }
  )
  .subscribe();

// Cleanup
return () => {
  supabase.removeChannel(channel);
};
```

## Database Triggers

### Pattern: Call Edge Function on Insert

```sql
-- Create trigger function
CREATE OR REPLACE FUNCTION notify_on_new_message()
RETURNS TRIGGER AS $$
BEGIN
  PERFORM net.http_post(
    url := 'https://your-project.supabase.co/functions/v1/send-notification',
    headers := jsonb_build_object(
      'Content-Type', 'application/json',
      'Authorization', 'Bearer ' || current_setting('app.settings.service_role_key', true)
    ),
    body := jsonb_build_object(
      'message_id', NEW.id,
      'room_id', NEW.room_id
    )
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Create trigger
CREATE TRIGGER on_new_message
  AFTER INSERT ON messages
  FOR EACH ROW EXECUTE FUNCTION notify_on_new_message();
```

### Set Service Role Key for Triggers

```sql
-- Store service role key (do this once)
ALTER DATABASE postgres SET app.settings.service_role_key = 'your-service-role-key';
```

## Scheduled Jobs (pg_cron)

```sql
-- Daily cleanup at midnight PST (8 AM UTC)
SELECT cron.schedule(
  'cleanup-expired',
  '0 8 * * *',
  $$
    UPDATE items SET status = 'expired'
    WHERE expires_at < NOW() AND status = 'active';
  $$
);

-- Daily reminder at 7 PM PST (3 AM UTC)
SELECT cron.schedule(
  'send-reminders',
  '0 3 * * *',
  $$
    SELECT net.http_post(
      url := 'https://your-project.supabase.co/functions/v1/send-reminders',
      headers := '{"Authorization": "Bearer your-service-role-key"}'::jsonb
    );
  $$
);

-- View scheduled jobs
SELECT * FROM cron.job;

-- Unschedule a job
SELECT cron.unschedule('cleanup-expired');
```

## PostGIS Queries

### Distance Calculation

```sql
-- Find items within 30 miles
SELECT *,
  ST_Distance(
    ST_MakePoint(lng, lat)::geography,
    ST_MakePoint($user_lng, $user_lat)::geography
  ) / 1609.34 AS distance_miles
FROM locations
WHERE ST_Distance(
  ST_MakePoint(lng, lat)::geography,
  ST_MakePoint($user_lng, $user_lat)::geography
) / 1609.34 < 30
ORDER BY distance_miles;
```

### Create Function for Reuse

```sql
CREATE OR REPLACE FUNCTION search_nearby(
  p_lat DECIMAL,
  p_lng DECIMAL,
  p_radius_miles INT DEFAULT 30
)
RETURNS TABLE (
  id UUID,
  name TEXT,
  distance_miles DECIMAL
) AS $$
BEGIN
  RETURN QUERY
  SELECT
    l.id,
    l.name,
    ST_Distance(
      ST_MakePoint(l.lng, l.lat)::geography,
      ST_MakePoint(p_lng, p_lat)::geography
    ) / 1609.34 AS distance_miles
  FROM locations l
  WHERE ST_Distance(
    ST_MakePoint(l.lng, l.lat)::geography,
    ST_MakePoint(p_lng, p_lat)::geography
  ) / 1609.34 < p_radius_miles
  ORDER BY distance_miles;
END;
$$ LANGUAGE plpgsql;
```

## Generate TypeScript Types

```bash
npx supabase gen types typescript --project-id your-project-id > src/types/database.ts
```

Usage:
```typescript
import { createClient } from '@supabase/supabase-js';
import type { Database } from './types/database';

const supabase = createClient<Database>(url, key);

// Now fully typed!
const { data } = await supabase.from('users').select('*');
// data is typed as Database['public']['Tables']['users']['Row'][]
```
