# 🎯 BullsEye — Deployment Guide
## Deploy to Netlify in 10 Minutes (Free)

---

## STEP 1 — Get Your Anthropic API Key

1. Go to → https://console.anthropic.com
2. Sign up / Log in
3. Click **"API Keys"** in the left sidebar
4. Click **"Create Key"** → Copy it (starts with `sk-ant-...`)
5. Keep it safe — you'll paste it in Step 4

---

## STEP 2 — Create a GitHub Account & Upload Files

1. Go to → https://github.com and sign up (free)
2. Click the **"+"** button → **"New repository"**
3. Name it: `bullseye-trading`
4. Set to **Public**, click **"Create repository"**
5. Click **"uploading an existing file"**
6. Upload ALL files from this zip:
   - `index.html`
   - `netlify.toml`
   - `package.json`
   - `.gitignore`
   - `.env.example`
   - `netlify/functions/claude.js` (upload maintaining folder structure)
7. Click **"Commit changes"**

---

## STEP 3 — Connect to Netlify

1. Go to → https://netlify.com and sign up free (use GitHub login)
2. Click **"Add new site"** → **"Import an existing project"**
3. Choose **GitHub**
4. Select your **bullseye-trading** repository
5. Build settings (leave defaults):
   - Build command: *(leave empty)*
   - Publish directory: `.`
6. Click **"Deploy site"**
7. Wait ~30 seconds — Netlify gives you a URL like `bullseye-abc123.netlify.app` ✅

---

## STEP 4 — Add Your API Key (IMPORTANT — do this or Claude won't work)

1. In Netlify, go to your site dashboard
2. Click **"Site configuration"** → **"Environment variables"**
3. Click **"Add a variable"**
4. Key: `ANTHROPIC_API_KEY`
5. Value: paste your key from Step 1 (e.g. `sk-ant-api03-...`)
6. Click **"Save"**
7. Go to **"Deploys"** → Click **"Trigger deploy"** → **"Deploy site"**

Your API key is now stored securely on Netlify's servers — never exposed in your code. ✅

---

## STEP 5 — Add a Custom Domain (Optional)

1. Buy a domain on BigRock / GoDaddy / Namecheap (~₹800-1500/year)
   - Suggestions: `bullseye.in`, `bullseyetrade.in`, `getbullseye.in`
2. In Netlify → **"Domain management"** → **"Add a domain"**
3. Follow Netlify's instructions to point your domain's DNS to Netlify
4. Netlify auto-provides free HTTPS/SSL ✅

---

## STEP 6 — Test Your Live App

Open your Netlify URL and verify:
- [ ] Live NSE prices loading in ticker tape
- [ ] SENSEX & NIFTY showing real values
- [ ] Stock Lookup working (try searching RELIANCE)
- [ ] "Ask Claude" chat responding
- [ ] Claude's Market Brief appearing on Dashboard

---

## 🔒 Security Notes

- ✅ API key is stored in Netlify environment (never in your code)
- ✅ All Claude requests go through `/api/claude` → Netlify Function
- ✅ The frontend never touches your API key directly
- ✅ HTTPS enforced by Netlify automatically

---

## 🆘 Troubleshooting

**Claude not responding?**
→ Check your API key is set correctly in Netlify env vars
→ Trigger a fresh deploy after adding the key

**Stock prices not loading?**
→ Yahoo Finance may block requests. Try opening in a different browser.
→ This is a CORS issue — works best when served from Netlify (not locally)

**Site not building?**
→ Make sure `netlify.toml` is in the root of your repo
→ Make sure `netlify/functions/claude.js` is at that exact path

---

## 💰 Cost Breakdown

| Service | Cost |
|---------|------|
| Netlify hosting | FREE |
| Custom domain | ~₹800-1500/year (optional) |
| Claude API | ~$0.003 per message (very cheap) |
| Yahoo Finance data | FREE |

For light personal use (~100 Claude messages/day), expect API costs under $5/month.

---

*BullsEye — AI Trading Intelligence for NSE & BSE*
*Powered by Claude · Built for Indian Markets*
