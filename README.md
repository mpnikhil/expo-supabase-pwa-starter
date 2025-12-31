# Expo + Supabase PWA Starter Guide

A comprehensive guide for building production-ready PWA/mobile apps with Expo (React Native), Supabase, Vercel, and push notifications.

## Overview

This repository contains documentation and patterns learned from building production PWAs. It covers the full stack:

- **Frontend:** Expo (React Native) with Expo Router
- **Backend:** Supabase (Auth, Database, Edge Functions, Storage, Realtime)
- **Hosting:** Vercel
- **Domain:** Porkbun (or any registrar)
- **Push Notifications:** Web Push with VAPID

## Documentation

| Document | Description |
|----------|-------------|
| [SETUP.md](SETUP.md) | Project initialization, dependencies, folder structure |
| [GOTCHAS.md](GOTCHAS.md) | **Start here!** 23 critical gotchas and workarounds |
| [SUPABASE.md](SUPABASE.md) | Edge functions, RLS policies, storage, realtime, PostGIS |
| [PWA.md](PWA.md) | Push notifications, service worker, iOS install prompt |
| [SECURITY.md](SECURITY.md) | Security best practices, auth patterns |
| [DEPLOYMENT.md](DEPLOYMENT.md) | Vercel deployment, DNS setup, production checklist |

## Key Gotchas (Read First!)

Before starting, review these hard-won lessons:

### 1. Edge Functions: Always use `--no-verify-jwt`

```bash
# CORRECT
npx supabase functions deploy my-function --no-verify-jwt

# WRONG - causes 401 errors
npx supabase functions deploy my-function
```

### 2. Timezone: Never use `toISOString()` for local dates

```typescript
// WRONG - shifts dates by 1 day for PST users
const dateString = date.toISOString().split('T')[0];

// CORRECT
const dateString = `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}-${String(date.getDate()).padStart(2, '0')}`;
```

### 3. Mobile Auth: Handle app focus for token refresh

```typescript
// Supabase SDK can't detect app focus on mobile
supabase.auth.startAutoRefresh();  // When app becomes active
supabase.auth.stopAutoRefresh();   // When app goes to background
```

### 4. Push Notifications

- **Test in regular browser**, not incognito (push doesn't work in incognito)
- **iOS requires** PWA installed to home screen for push to work
- **VAPID keys must match** between client and server

See [GOTCHAS.md](GOTCHAS.md) for the full list of 23 gotchas.

## Tech Stack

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

## Use as Claude Code Skill

This documentation can be used as a Claude Code skill. Copy to your skills directory:

```bash
mkdir -p ~/.claude/skills/expo-supabase-pwa-starter
cp *.md ~/.claude/skills/expo-supabase-pwa-starter/
```

Claude will automatically discover and use this skill when you're working on projects with this stack.

## Contributing

Found a new gotcha or have a better pattern? PRs welcome!

## License

MIT
