# Webhook Setup Guide

## Option 1: Using ngrok (Recommended for Local Development)

### Step 1: Install ngrok
1. Download ngrok from https://ngrok.com/download
2. Or install via Homebrew: `brew install ngrok` (if you have Homebrew)
3. Extract and add to your PATH

### Step 2: Sign up for ngrok (Free)
1. Go to https://dashboard.ngrok.com/signup
2. Get your authtoken from https://dashboard.ngrok.com/get-started/your-authtoken
3. Configure: `ngrok config add-authtoken YOUR_AUTH_TOKEN`

### Step 3: Start ngrok tunnel
```bash
ngrok http 5123
```

### Step 4: Get your webhook URL
- ngrok will display a URL like: `https://abc123.ngrok-free.app`
- Your webhook URL will be: `https://abc123.ngrok-free.app/webhook`

### Step 5: Configure in Towns
1. Open Towns app
2. Go to your bot settings
3. Set the webhook URL to: `https://YOUR-NGROK-URL.ngrok-free.app/webhook`

## Option 2: Using Cloudflare Tunnel (Alternative)

If you prefer Cloudflare Tunnel:
```bash
# Install cloudflared
brew install cloudflared

# Start tunnel
cloudflared tunnel --url http://localhost:5123
```

## Option 3: Deploy to a Public Server

If you have a VPS or cloud server:
1. Deploy your bot to the server
2. Point your webhook URL to: `http://YOUR-SERVER-IP:5123/webhook`
3. Make sure port 5123 is open in your firewall

## Testing Your Bot

Once the webhook is configured:

1. **Test Slash Commands:**
   - Type `/help` in a channel
   - Type `/time` in a channel

2. **Test Message Triggers:**
   - Type "hello" in a channel
   - Type "ping" in a channel
   - Type "react" in a channel

3. **Test Reactions:**
   - React with 👋 to any message

## Verify Bot is Running

Your bot is currently running on port 5123. Check with:
```bash
curl http://localhost:5123/webhook -X POST
```

The bot should respond (even if with an error about missing JWT, that's expected - it means the server is running).

