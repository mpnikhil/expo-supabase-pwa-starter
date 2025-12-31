# Deployment Guide

## Prerequisites

- Vercel account
- Porkbun account (or other domain registrar)
- Supabase project set up

## 1. Vercel Setup

### Install CLI

```bash
npm install -g vercel
vercel login
```

### Link Project

```bash
cd my-app
vercel link
```

### Configure Environment Variables

In Vercel Dashboard → Project → Settings → Environment Variables:

```
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
EXPO_PUBLIC_VAPID_PUBLIC_KEY=your-vapid-public-key
```

### vercel.json Configuration

```json
{
  "buildCommand": "chmod +x scripts/build-web.sh && ./scripts/build-web.sh",
  "outputDirectory": "dist",
  "rewrites": [
    {
      "source": "/((?!_expo|icon-|favicon|apple-touch|manifest|sw\\.js).*)",
      "destination": "/index.html"
    }
  ],
  "headers": [
    {
      "source": "/sw.js",
      "headers": [
        { "key": "Cache-Control", "value": "no-cache" },
        { "key": "Service-Worker-Allowed", "value": "/" }
      ]
    },
    {
      "source": "/manifest.json",
      "headers": [
        { "key": "Cache-Control", "value": "no-cache" }
      ]
    }
  ]
}
```

### Build Script

Create `scripts/build-web.sh`:

```bash
#!/bin/bash
set -e

echo "Building Expo web..."
npx expo export --platform web

echo "Copying public assets..."
cp -r public/* dist/ 2>/dev/null || true

echo "Injecting PWA meta tags..."
# Add manifest link
sed -i.bak 's|</head>|<link rel="manifest" href="/manifest.json"/></head>|' dist/index.html

# Add theme color
sed -i.bak 's|</head>|<meta name="theme-color" content="#1C1917"/></head>|' dist/index.html

# Add apple-touch-icon
sed -i.bak 's|</head>|<link rel="apple-touch-icon" href="/apple-touch-icon.png"/></head>|' dist/index.html

# Add apple-mobile-web-app meta tags
sed -i.bak 's|</head>|<meta name="apple-mobile-web-app-capable" content="yes"/></head>|' dist/index.html
sed -i.bak 's|</head>|<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent"/></head>|' dist/index.html

# Inject service worker registration
sed -i.bak "s|</body>|<script>if('serviceWorker' in navigator){window.addEventListener('load',function(){navigator.serviceWorker.register('/sw.js').then(function(r){console.log('SW registered:',r.scope)}).catch(function(e){console.log('SW registration failed:',e)})})}</script></body>|" dist/index.html

# Clean up backup files
rm -f dist/index.html.bak

echo "Build complete!"
```

Make executable:
```bash
chmod +x scripts/build-web.sh
```

## 2. Deploy to Vercel

### Initial Deploy

```bash
vercel
```

### Production Deploy

```bash
vercel --prod
```

## 3. Custom Domain (Porkbun)

### Vercel Domain Setup

1. Go to Vercel Dashboard → Project → Settings → Domains
2. Add your domain (e.g., `myapp.com`)
3. Note the Vercel IP address (usually `76.76.21.21`)

### Porkbun DNS Configuration

In Porkbun Dashboard → Domain → DNS:

| Type | Host | Answer |
|------|------|--------|
| A | @ | 76.76.21.21 |
| A | www | 76.76.21.21 |

Or use CNAME (if Vercel provides one):

| Type | Host | Answer |
|------|------|--------|
| CNAME | @ | cname.vercel-dns.com |
| CNAME | www | cname.vercel-dns.com |

### SSL Certificate

Vercel automatically provisions SSL. Wait 5-10 minutes after DNS propagation.

## 4. PWA Icons

Generate icons at various sizes. Place in `public/`:

```
public/
├── favicon.ico           # 16x16, 32x32, 48x48
├── favicon.svg           # Vector favicon
├── apple-touch-icon.png  # 180x180
├── icon-72.png
├── icon-96.png
├── icon-128.png
├── icon-144.png
├── icon-152.png
├── icon-192.png
├── icon-384.png
├── icon-512.png
├── icon-maskable-192.png # With safe zone padding
└── icon-maskable-512.png
```

### Generate Icons

Use a tool like [RealFaviconGenerator](https://realfavicongenerator.net/) or generate programmatically:

```bash
# Using ImageMagick
convert logo.png -resize 192x192 public/icon-192.png
convert logo.png -resize 512x512 public/icon-512.png
```

## 5. Supabase Production Config

### Environment Setup

Ensure Supabase secrets are set:

```bash
npx supabase secrets set VAPID_PUBLIC_KEY="..."
npx supabase secrets set VAPID_PRIVATE_KEY="..."
npx supabase secrets set VAPID_SUBJECT="mailto:admin@myapp.com"
```

### Deploy Edge Functions

```bash
npx supabase functions deploy verify-test-otp --no-verify-jwt
npx supabase functions deploy send-push --no-verify-jwt
npx supabase functions deploy my-other-function --no-verify-jwt
```

### Enable Extensions

In Supabase Dashboard → Database → Extensions:
- postgis (if using geospatial)
- pg_net (if using triggers that call edge functions)
- pg_cron (if using scheduled jobs)

## 6. Email Setup (Resend)

### Supabase Auth Email

1. Create Resend account at [resend.com](https://resend.com)
2. Verify domain
3. Get API key

In Supabase Dashboard → Authentication → Email Templates:
- Configure SMTP settings with Resend

Or use Supabase's built-in email (limited in free tier).

### Custom Email Templates

In Supabase Dashboard → Authentication → Email Templates, customize:
- Confirm signup
- Magic link
- Password reset

## 7. Production Checklist

### Pre-Launch

- [ ] All environment variables set in Vercel
- [ ] All Supabase secrets configured
- [ ] Edge functions deployed with `--no-verify-jwt`
- [ ] Database triggers have auth headers
- [ ] RLS policies tested
- [ ] PWA icons generated and deployed
- [ ] Service worker deployed
- [ ] manifest.json configured
- [ ] Custom domain configured
- [ ] SSL working

### Post-Launch

- [ ] Test auth flow (signup, login, logout)
- [ ] Test push notifications (iOS and Android PWA)
- [ ] Test deep links from notifications
- [ ] Monitor Supabase logs for errors
- [ ] Monitor Vercel logs for errors

## 8. Monitoring

### Vercel Analytics

Enable in Vercel Dashboard → Project → Analytics

Add to your app:
```bash
npm install @vercel/analytics
```

```typescript
import { Analytics } from '@vercel/analytics/react';

export default function App() {
  return (
    <>
      <YourApp />
      <Analytics />
    </>
  );
}
```

### Supabase Logs

- Dashboard → Logs → API for request logs
- Dashboard → Logs → Postgres for database logs
- Dashboard → Edge Functions for function logs

### Error Monitoring (Optional)

Consider adding Sentry:
```bash
npm install @sentry/react-native
```

## 9. Continuous Deployment

### GitHub Integration

1. Push code to GitHub
2. In Vercel, import from GitHub
3. Vercel auto-deploys on push to main

### Preview Deployments

Vercel creates preview URLs for pull requests automatically.

## 10. Rollback

### Vercel

In Dashboard → Deployments, click "..." on any previous deployment → "Promote to Production"

### Supabase Edge Functions

Redeploy previous version:
```bash
npx supabase functions deploy my-function --no-verify-jwt
```

### Database Migrations

Supabase doesn't have built-in rollback. Create a reverse migration manually if needed.
