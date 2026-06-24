# Aria — AI Chat Companion

A natural-feeling AI chat app powered by Claude, deployable to Vercel in minutes.

## Project structure

```
aria-chat/
├── index.html       ← Frontend (the chat UI)
├── api/
│   └── chat.js      ← Serverless function (keeps your API key safe)
└── vercel.json      ← Vercel routing config
```

## Deploy to Vercel (step by step)

### 1. Push to GitHub
Create a new repo on github.com, then:
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/aria-chat.git
git push -u origin main
```

### 2. Connect to Vercel
1. Go to https://vercel.com and sign up (free)
2. Click **Add New Project**
3. Import your GitHub repo
4. Click **Deploy** (leave all settings as default)

### 3. Add your Anthropic API key
1. In your Vercel project, go to **Settings → Environment Variables**
2. Add a new variable:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** your key from https://console.anthropic.com
3. Click **Save**
4. Go to **Deployments** and click **Redeploy** (so the key takes effect)

### 4. Done!
Vercel gives you a live URL like `https://aria-chat.vercel.app` — share it with anyone.

## Customising Aria

To change Aria's personality, edit the `SYSTEM_PROMPT` in `index.html`:
```js
const SYSTEM_PROMPT = `You are Aria, a warm and natural AI companion...`;
```

To change the model, edit `api/chat.js`:
```js
model: 'claude-sonnet-4-6',  // change this
```

## Getting an Anthropic API key
1. Go to https://console.anthropic.com
2. Sign up / log in
3. Go to **API Keys** → **Create Key**
4. Copy and save it somewhere safe — you won't see it again
