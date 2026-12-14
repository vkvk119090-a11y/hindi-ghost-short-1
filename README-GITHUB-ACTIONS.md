# GitHub Actions Video Render — Hindi Ghost Short

Ye workflow automatically **GitHub ke servers par** video render karega — aapko kuch install nahi karna padega.

---

## 🚀 Kaise Use Karein

### 1. Repository Banayein
```bash
# GitHub pe naya repo banayein (public ya private)
# Phir ye files push karein:
git init
git add .github/workflows/render-hindi-ghost.yml film/ph_lines.json film/ph_words.json
git commit -m "Add Hindi ghost short render workflow"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

### 2. Workflow Run Karein
- GitHub repo kholein → **Actions** tab → **"Render Hindi Ghost Short"** select karein
- **"Run workflow"** button dabayein → **Run workflow** confirm karein
- 5-10 minute wait karein ✨

### 3. Video Download Karein
- Workflow complete hone ke baad **Artifacts** section mein jayein
- `hindi-ghost-video-raw` download karein (sirf video, bina awaaz)
- Agar ElevenLabs API key diya to `hindi-ghost-video-final` bhi milega (awaaz + captions ke saath)

---

## 🔑 ElevenLabs Voice (Optional)

Agar aap chahte hain ki **AI voice + word-by-word captions** bhi automatically bane:

1. ElevenLabs se **API key** lein (free tier mein 10k chars/month)
2. GitHub repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**
   - Name: `ELEVENLABS_API_KEY`
   - Value: `sk_xxxxxxxxxxxxx` (apna key paste karein)
3. Phir workflow dobara run karein — `final.mp4` mein voice + captions honge

---

## 📁 Files Structure
```
.
├── .github/workflows/render-hindi-ghost.yml   # GitHub Actions workflow
├── film/
│   ├── ph_lines.json      # 9 lines with timestamps (Hindi script)
│   └── ph_words.json      # Word-level timings for captions
└── README-GITHUB-ACTIONS.md
```

---

## ⚙️ Workflow Kya Karta Hai

| Step | Kya Hota Hai |
|------|--------------|
| 1 | Ubuntu latest runner start karta hai |
| 2 | Node.js 20 + npm cache setup |
| 3 | System deps install: ffmpeg, python3, Chrome libraries |
| 4 | Python Pillow install (captions ke liye) |
| 5 | `claude-3d-animated-shorts` skill clone + assets fetch |
| 6 | Engine + Hindi script files copy |
| 7 | `npm ci` — dependencies install |
| 8 | Puppeteer Chrome download |
| 9 | **Video render** (1080×1920, 30fps, vertical Shorts format) |
| 10 | (Optional) ElevenLabs voice + captions generate |
| 11 | (Optional) ffmpeg se final composite |
| 12 | Video artifacts upload (7 din tak available) |

---

## 🎬 Output Specs

| Property | Value |
|----------|-------|
| Resolution | 1080 × 1920 (9:16 vertical) |
| Frame Rate | 30 fps |
| Duration | ~40 seconds |
| Codec | H.264 (libx264), CRF 20 |
| Audio | -14 LUFS loudnorm (if voice added) |

---

## ❓ Troubleshooting

| Problem | Solution |
|---------|----------|
| Workflow stuck/timeout | Actions tab → workflow run → "Re-run jobs" |
| Chrome launch failed | Check runner logs — usually `libatk` etc. missing (workflow installs them) |
| Video corrupt | Re-run with fresh cache: Actions → "Run workflow" → "Run workflow" (cache clear hota hai) |
| ElevenLabs error | API key valid hai check karein, quota bacha hai check karein |

---

## 💰 Cost

**GitHub Actions free tier:**
- Public repos: **Unlimited** free minutes
- Private repos: 2,000 minutes/month free (ye workflow ~5-8 min leti hai)

---

## 🔄 Dubara Render Karna Ho To

Bas `film/ph_lines.json` ya `film/ph_words.json` edit karein → commit → push → workflow auto-run hoga (ya manually Actions tab se run karein).

---

**Ready hai!** Bas repo bana ke push karein aur GitHub kaam karega. 🎥