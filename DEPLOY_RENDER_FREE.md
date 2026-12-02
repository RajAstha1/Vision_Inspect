# Deploy VisionInspect Pro to Render (Free Tier)

This guide deploys the **web app** to Render's free tier while the **AI service** runs on your Mac.

## ⚠️ Important Limitations

- **Free tier sleeps** after 15 minutes idle (~1 min to wake up)
- **All data deleted** on sleep/restart (history, images)
- **AI only works** when your Mac, the inference service, and tunnel are running
- **Good for:** Demos and testing only

---

## Step 1: Prepare Your Mac

### 1.1 Generate a secure API token

```bash
openssl rand -hex 32
```

**Save this token** - you'll need it twice (in `.env.local` and on Render).

### 1.2 Generate login credentials

```bash
# Username (or use your own)
echo "admin"

# Strong password
openssl rand -base64 24
```

**Save both** - you'll need them to log into the deployed site.

### 1.3 Edit `.env.local`

```bash
cd "/Users/chitranshraj/Documents/vision inspect/visionpro-fresh"
nano .env.local
```

Add these lines (use the token from step 1.1):

```env
VI_API_TOKEN=your_token_from_step_1.1_here
VI_CORS_ALLOWED_ORIGINS=https://visioninspect-web.onrender.com
```

**Replace `visioninspect-web`** with your actual Render service name if different.

Save with `Ctrl+O`, `Enter`, `Ctrl+X`.

---

## Step 2: Deploy to Render

### 2.1 Create Render account

1. Go to https://render.com/
2. Click **"Get Started"**
3. Sign up with your GitHub account (RajAstha1)

### 2.2 Deploy from Blueprint

1. In Render dashboard, click **"New +"** → **"Blueprint"**
2. Connect your GitHub: **RajAstha1/Vision_Inspect**
3. Grant Render access to the repository
4. Render will detect `render.yaml` automatically
5. Click **"Apply"**

### 2.3 Set environment variables

After deployment starts, click on **"visioninspect-web"** service, then **"Environment"**:

Add these **4 secret variables**:

| Variable | Value | Where to get it |
|----------|-------|-----------------|
| `INFERENCE_URL` | Leave empty for now | Will be set in Step 3 |
| `INFERENCE_API_TOKEN` | Your token from Step 1.1 | Same value as in `.env.local` |
| `VI_BASIC_AUTH_USER` | `admin` (or your choice) | Username for site login |
| `VI_BASIC_AUTH_PASSWORD` | Your password from Step 1.2 | Strong password |

Click **"Save Changes"** after adding each one.

**Note:** `INFERENCE_URL` will be set after we start the tunnel in Step 3.

---

## Step 3: Start the Tunnel

### 3.1 Start the inference service

```bash
cd "/Users/chitranshraj/Documents/vision inspect/visionpro-fresh"
npm run inference
```

Keep this terminal open. Wait for "Model ready" message.

### 3.2 Start the tunnel (in a new terminal)

```bash
cloudflared tunnel --url http://localhost:8000
```

You'll see output like:

```
2026-11-19T22:30:45Z INF +--------------------------------------------------------------------------------------------+
2026-11-19T22:30:45Z INF |  Your quick Tunnel has been created! Visit it at (it may take some time to be reachable):  |
2026-11-19T22:30:45Z INF |  https://abc-def-123.trycloudflare.com                                                     |
2026-11-19T22:30:45Z INF +--------------------------------------------------------------------------------------------+
```

**Copy the `https://` URL** (e.g., `https://abc-def-123.trycloudflare.com`).

### 3.3 Add tunnel URL to Render

1. Go back to Render dashboard
2. Click **"visioninspect-web"** → **"Environment"**
3. Find `INFERENCE_URL` and paste your tunnel URL
4. Click **"Save Changes"**
5. Render will restart the service automatically

---

## Step 4: Access Your Deployed App

### 4.1 Find your app URL

In Render dashboard, click **"visioninspect-web"**. The URL is at the top, like:

```
https://visioninspect-web.onrender.com
```

### 4.2 Test it

1. Open the URL in your browser
2. Enter the username and password from Step 1.2
3. Try uploading a test image on the Inspection page

**Note:** First request after sleep takes ~1 minute to wake up.

---

## Daily Usage

### To run the app:

**Terminal 1 - Inference service:**
```bash
cd "/Users/chitranshraj/Documents/vision inspect/visionpro-fresh"
npm run inference
```

**Terminal 2 - Tunnel:**
```bash
cloudflared tunnel --url http://localhost:8000
```

Then open: `https://visioninspect-web.onrender.com`

### To stop:

Press `Ctrl+C` in both terminals.

---

## Troubleshooting

### "Model unavailable" error
- Check inference service is running (`npm run inference`)
- Check tunnel is running (`cloudflared tunnel --url http://localhost:8000`)
- Check `INFERENCE_URL` in Render matches your current tunnel URL
- Tunnel URLs change each time you restart - update in Render if needed

### "Authentication failed" 
- Check `VI_BASIC_AUTH_USER` and `VI_BASIC_AUTH_PASSWORD` in Render
- Try the credentials from Step 1.2

### "API token mismatch"
- Check `INFERENCE_API_TOKEN` in Render matches `VI_API_TOKEN` in your `.env.local`

### Render shows "Service Unavailable"
- Free tier is waking up (wait 1 minute)
- Or deployment failed (check "Logs" in Render dashboard)

### Lost inspection records
- Expected on free tier - data is lost on every sleep/restart
- Upgrade to paid tier with PostgreSQL for persistence

---

## Next Steps

### Make the tunnel permanent

The free `cloudflared tunnel --url` changes URL every restart. To get a permanent URL:

1. Go to https://one.dash.cloudflare.com/
2. Create a free Cloudflare account
3. Set up a named tunnel following: https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/
4. Update `INFERENCE_URL` in Render to your permanent tunnel URL

### Upgrade to paid tier

For 24/7 uptime and persistent data:
- Render: Upgrade web service to $7/month
- Add PostgreSQL database: $7/month
- Deploy inference service to Render: $7/month (2 GB instance)

Total: ~$21/month with no Mac dependency.

---

**Questions?** Check the main README.md or Render documentation.
