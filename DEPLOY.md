# Deployment Guide

## ⚠️ Important: Vercel Compatibility

This application **cannot be directly deployed to Vercel** due to its architecture:

| Feature | Requirement | Vercel Support |
|---------|-------------|----------------|
| Backend Server | Long-running Express + WebSocket | ❌ Serverless only (10s timeout) |
| yt-dlp Binary | System binary required | ❌ No binary execution |
| File Downloads | Local filesystem storage | ❌ Read-only filesystem |
| WebSocket | Persistent connections | ⚠️ Limited support |

---

## Deployment Options

### Option 1: Vercel (Frontend Only) + External Backend

Deploy the **frontend** to Vercel and host the **backend** separately.

#### Step 1: Deploy Frontend to Vercel

1. **Create a `vercel.json`** in the `client/` folder:

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vite"
}
```

1. **Update the API URL** in your frontend code to point to your backend:

```javascript
// In your React components, update the API base URL
const API_URL = process.env.VITE_API_URL || 'https://your-backend.railway.app';
```

1. **Deploy to Vercel**:

```bash
cd client
npx vercel
```

1. **Set Environment Variable** on Vercel Dashboard:
   - Go to Project Settings → Environment Variables
   - Add `VITE_API_URL` = `https://your-backend-url.com`

#### Step 2: Deploy Backend to Railway/Render/Fly.io

**Railway (Recommended)**:

```bash
cd server
# Install Railway CLI
npm install -g @railway/cli

# Login and deploy
railway login
railway init
railway up
```

**Render**:

1. Create a new Web Service on [render.com](https://render.com)
2. Connect your GitHub repo
3. Set build command: `npm install`
4. Set start command: `npm start`
5. **Important**: Install yt-dlp via a `render.yaml` or Dockerfile

**Fly.io**:

```bash
cd server
flyctl launch
flyctl deploy
```

---

### Option 2: Full-Stack on Railway/Render/Fly.io

Deploy both frontend and backend to a platform that supports long-running processes.

#### Dockerfile Setup

Create a `Dockerfile` in the root:

```dockerfile
FROM node:20-slim

# Install yt-dlp and ffmpeg
RUN apt-get update && apt-get install -y \
    python3 \
    python3-pip \
    ffmpeg \
    && pip3 install --break-system-packages yt-dlp \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Copy and build client
COPY client/package*.json ./client/
RUN cd client && npm install

COPY client/ ./client/
RUN cd client && npm run build

# Copy and install server
COPY server/package*.json ./server/
RUN cd server && npm install

COPY server/ ./server/

# Serve static files from server
RUN cp -r client/dist server/public

WORKDIR /app/server

EXPOSE 3001

CMD ["node", "server.js"]
```

Update `server/server.js` to serve static files:

```javascript
// Add after middleware section
import { fileURLToPath } from 'url';
const __dirname = path.dirname(fileURLToPath(import.meta.url));

// Serve static frontend files
app.use(express.static(path.join(__dirname, 'public')));

// Fallback to index.html for SPA routing
app.get('*', (req, res, next) => {
  if (req.path.startsWith('/api')) return next();
  res.sendFile(path.join(__dirname, 'public', 'index.html'));
});
```

---

### Option 3: VPS/Cloud VM (Full Control)

For maximum reliability, deploy to a VPS:

**Providers**: DigitalOcean, Linode, AWS EC2, Hetzner

```bash
# On your VPS
# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install yt-dlp
sudo pip3 install yt-dlp

# Install ffmpeg
sudo apt-get install ffmpeg

# Clone your repo
git clone https://github.com/yourusername/ytd.git
cd ytd

# Build frontend
cd client && npm install && npm run build
cd ..

# Setup server
cd server && npm install
npm start
```

Use **PM2** for process management:

```bash
npm install -g pm2
pm2 start server.js --name ytd-server
pm2 save
pm2 startup
```

---

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | Server port | `3001` |
| `VITE_API_URL` | Backend URL (frontend) | `http://localhost:3001` |

---

## Recommended Architecture

```
┌─────────────────┐     ┌─────────────────┐
│   Vercel CDN    │     │  Railway/Render │
│   (Frontend)    │────▶│    (Backend)    │
│   React + Vite  │     │  Express + WS   │
└─────────────────┘     │    + yt-dlp     │
                        └─────────────────┘
```

---

## Quick Start Commands

### Local Development

```bash
# Terminal 1 - Backend
cd server
npm install
npm run dev

# Terminal 2 - Frontend
cd client
npm install
npm run dev
```

### Production Build

```bash
cd client && npm run build
cd ../server && npm start
```
