# BARAKAHS — Setup Guide

## Stack
- **Frontend**: Pure HTML / CSS / JS (no framework)
- **Database**: Firebase Firestore (real-time)
- **Auth**: Firebase Custom Auth + Roblox OAuth 2.0
- **Discord**: OAuth2 link + Bot Webhook for role assignment

---

## 1. Firebase Setup

1. Go to https://console.firebase.google.com
2. Create a new project: `barakahs`
3. Enable **Firestore Database** (production mode)
4. Enable **Authentication** → Custom Token
5. Go to **Project Settings → Your Apps → Add Web App**
6. Copy the config into `js/firebase-config.js`

### Firestore Security Rules
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can only read/write their own doc
    match /users/{uid} {
      allow read: if request.auth != null;
      allow write: if request.auth.uid == uid;
    }
    // Game rooms - authenticated users
    match /games/{game}/active/{gameId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
      allow update, delete: if request.auth != null;
    }
    match /games/{game}/sessions/{sessionId} {
      allow read, write: if request.auth != null;
    }
    match /games/{game}/history/{histId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
    }
    // Chat - auth users only
    match /chat/{msgId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null
        && request.resource.data.uid == request.auth.uid;
    }
    // Site stats - read only
    match /site/{docId} {
      allow read: if request.auth != null;
      allow write: if false; // backend only
    }
    // Mod log - staff only
    match /modLog/{logId} {
      allow read, write: if request.auth != null
        && get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role in ['owner','manager','staff'];
    }
  }
}
```

---

## 2. Roblox OAuth Setup

1. Go to https://create.roblox.com/dashboard/credentials
2. Create an OAuth 2.0 app
3. Set redirect URI: `https://yourdomain.com/callback.html`
4. Scopes: `openid profile`
5. Copy Client ID into `js/auth.js` → `ROBLOX_CLIENT_ID`

### Backend (Node.js / Express needed)
You need a small backend to:
- Exchange Roblox auth code → access token (keeps client secret secure)
- Mint a Firebase Custom Token
- Return user info (robloxId, username, avatarUrl)

Recommended: Deploy to **Railway** or **Vercel** (serverless function)

```js
// POST /api/auth/roblox/callback
app.post('/api/auth/roblox/callback', async (req, res) => {
  const { code } = req.body;
  // Exchange code for token with Roblox
  // Get user info from Roblox API
  // Mint Firebase custom token
  // Return { firebaseToken, user }
});
```

---

## 3. Discord Setup

1. Go to https://discord.com/developers/applications
2. Create app → OAuth2 → Add redirect: `https://yourdomain.com/discord-callback.html`
3. Scopes: `identify guilds.members.read`
4. Copy Client ID into `js/auth.js` → `DISCORD_CLIENT_ID`

### Discord Bot (for role assignment)
1. Create a Bot in the same app
2. Add to your server with `Manage Roles` permission
3. Create an endpoint that the webhook calls to assign roles:
```js
// POST to your bot's webhook
{ discordId: "123456", role: "whale", guildId: "YOUR_GUILD" }
```

---

## 4. Pages

| File | Description |
|------|-------------|
| `index.html` | Login page with matrix rain |
| `pages/dashboard.html` | Main hub |
| `pages/coinflip.html` | 1v1 coinflip game |
| `pages/roulette.html` | Roulette with real wheel |
| `pages/chat.html` | Live chat + Discord link |
| `pages/profile.html` | User profile + history |
| `pages/admin.html` | Admin panel (owner/manager/staff only) |

---

## 5. Roles

| Role | How | Discord |
|------|-----|---------|
| Member | Default | — |
| Whale | 100+ wins (auto) | ✓ Auto-assigned |
| God | 500+ wins (auto) | ✓ Auto-assigned |
| Staff | Admin assigns | ✓ Admin assigns |
| Manager | Admin assigns | ✓ Admin assigns |
| Owner | Admin assigns | ✓ Admin assigns |

---

## 6. Deploy

Recommended: **Vercel** (frontend) + **Railway** (backend API)

```bash
# Frontend
vercel deploy

# Backend
railway up
```
