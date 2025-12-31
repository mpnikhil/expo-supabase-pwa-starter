---
name: expo-supabase-pwa-starter
description: Create PWA/mobile CRUD apps with Expo (React Native), Supabase, Vercel hosting, and Porkbun domains. Use this when starting new mobile/web apps with auth, database, push notifications, and real-time features.
---

# Expo + Supabase PWA Starter

A comprehensive guide for building production-ready PWA/mobile apps with:
- **Frontend:** Expo (React Native) with Expo Router
- **Backend:** Supabase (Auth, Database, Edge Functions, Storage, Realtime)
- **Hosting:** Vercel
- **Domain:** Porkbun
- **Email:** Resend (optional)

## Quick Start

See [SETUP.md](SETUP.md) for project initialization.

## Key Documents

| Document | Contents |
|----------|----------|
| [SETUP.md](SETUP.md) | Project initialization, dependencies, folder structure |
| [GOTCHAS.md](GOTCHAS.md) | **Critical** - Common issues and workarounds discovered |
| [SUPABASE.md](SUPABASE.md) | Edge functions, RLS, storage, realtime patterns |
| [PWA.md](PWA.md) | Push notifications, service workers, iOS install |
| [SECURITY.md](SECURITY.md) | Security best practices for MVP |
| [DEPLOYMENT.md](DEPLOYMENT.md) | Vercel deployment, DNS, PWA meta tags |

## Tech Stack Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        FRONTEND                              │
│  Expo (React Native) + Expo Router                          │
│  - PWA support for web                                       │
│  - Native builds for iOS/Android                            │
│  - expo-secure-store for native session storage             │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                        SUPABASE                              │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │    Auth     │ │  Database   │ │   Storage   │           │
│  │  (Email OTP)│ │  (PostgreSQL│ │  (Avatars,  │           │
│  └─────────────┘ │   + PostGIS)│ │   files)    │           │
│                  └─────────────┘ └─────────────┘           │
│  ┌─────────────┐ ┌─────────────┐                           │
│  │   Realtime  │ │    Edge     │                           │
│  │  (postgres  │ │  Functions  │                           │
│  │   changes)  │ │  (Deno)     │                           │
│  └─────────────┘ └─────────────┘                           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      INFRASTRUCTURE                          │
│  Vercel (hosting) + Porkbun (domain) + Resend (email)       │
└─────────────────────────────────────────────────────────────┘
```

## Critical Gotchas (Read First!)

Before starting, review these hard-won lessons:

### 1. Edge Functions: Always use `verify_jwt: false`
```bash
# CORRECT - function handles its own auth
npx supabase functions deploy my-function --no-verify-jwt

# WRONG - causes 401 errors when functions call each other
npx supabase functions deploy my-function
```

### 2. Timezone: Never use `toISOString()` for local dates
```typescript
// WRONG - shifts dates by 1 day for PST users
const dateString = date.toISOString().split('T')[0];

// CORRECT - preserves local timezone
const dateString = `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}-${String(date.getDate()).padStart(2, '0')}`;
```

### 3. Mobile Auth: Call `startAutoRefresh()` on app focus
```typescript
// Supabase SDK cannot detect app focus/unfocus on mobile
supabase.auth.startAutoRefresh();  // When app becomes active
supabase.auth.stopAutoRefresh();   // When app goes to background
```

### 4. Photo Upload: Different encoding for web vs native
- **Web/PWA:** Base64 → Blob → upload
- **Native:** Base64 → decode() → ArrayBuffer → upload

### 5. Push Notifications: Test in regular browser, not incognito
- Incognito mode doesn't support push notifications
- iOS requires PWA installed to home screen

For complete list, see [GOTCHAS.md](GOTCHAS.md).

## Project Structure

```
my-app/
├── app/                    # Expo Router pages
│   ├── (tabs)/            # Tab navigation
│   ├── auth/              # Auth screens
│   └── onboarding/        # Onboarding flow
├── src/
│   ├── components/        # Reusable UI components
│   ├── contexts/          # React contexts (Auth, Theme)
│   ├── hooks/             # Custom hooks
│   ├── lib/               # Supabase client, utilities
│   ├── services/          # Push notifications, calendar, etc.
│   └── types/             # TypeScript types
├── public/                # PWA assets
│   ├── sw.js             # Service worker
│   └── manifest.json     # PWA manifest
├── supabase/
│   └── functions/        # Edge functions
├── scripts/
│   ├── generate-vapid-keys.js
│   └── build-web.sh      # Vercel build script
└── vercel.json           # Vercel config
```

## When to Use This Skill

Use this guide when:
- Building a new mobile/web app with user accounts
- Need push notifications (especially iOS PWA)
- Want realtime features (chat, live updates)
- Deploying to Vercel with custom domain
- Need offline-capable PWA

## Next Steps

1. Read [SETUP.md](SETUP.md) to initialize your project
2. Review [GOTCHAS.md](GOTCHAS.md) before writing code
3. Set up Supabase per [SUPABASE.md](SUPABASE.md)
4. Add push notifications per [PWA.md](PWA.md)
5. Deploy with [DEPLOYMENT.md](DEPLOYMENT.md)
