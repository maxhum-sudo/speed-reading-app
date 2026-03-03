# Upload to GitHub - Quick Start

Your app is ready to upload! Follow these steps:

## ✅ Current Status

- Git repository initialized ✓
- All files committed ✓
- PDF upload feature added ✓
- Documentation complete ✓

## 🚀 Upload Steps

### Step 1: Create GitHub Repository

1. Go to: https://github.com/new
2. Fill in:
   - **Repository name**: `speed-reading-app` (or your choice)
   - **Description**: "Speed reading app with AI-powered quizzes and PDF support"
   - **Public** (required for free GitHub Pages)
   - **DO NOT** check any initialization options
3. Click **Create repository**

### Step 2: Push Your Code

GitHub will show you commands. Use these instead (already configured for your setup):

```bash
# Navigate to your project
cd /Users/max/Documents/SpeedReadingApp

# Add GitHub as remote (replace YOUR-USERNAME and YOUR-REPO-NAME)
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git

# Push to GitHub
git push -u origin main
```

**Example** (if your username is `maxhum` and repo is `speed-reading-app`):
```bash
git remote add origin https://github.com/maxhum/speed-reading-app.git
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. On GitHub, go to your repository
2. Click **Settings** (top menu)
3. Click **Pages** (left sidebar)
4. Under "Build and deployment":
   - Source: **Deploy from a branch**
   - Branch: **main** / **(root)**
5. Click **Save**
6. Wait 1-2 minutes

Your app will be live at:
```
https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/
```

### Step 4: Share Your App

Once live, share your URL with anyone! They can:
- Use the speed reader immediately
- Upload PDFs to extract text
- Take quizzes (with their own OpenAI API key)

## 📝 What's Included

Files in your repository:
- `index.html` - Main app
- `styles.css` - All styling
- `app.js` - Core functionality
- `README.md` - User documentation
- `SECURITY.md` - Security guide
- `DEPLOY.md` - Deployment details
- `TESTING.md` - Testing guide
- `.gitignore` - Protects sensitive files

## 🔐 Security Notes

✅ Safe to make public:
- No API keys in code
- No sensitive data
- Users provide their own OpenAI keys
- PDF processing happens in browser

## 🆘 Troubleshooting

**"Permission denied" when pushing:**
- You need to authenticate with GitHub
- Use a Personal Access Token (https://github.com/settings/tokens)
- Or set up SSH keys

**Page shows 404:**
- Wait 2-3 minutes after enabling GitHub Pages
- Check Settings → Pages to see deployment status
- Make sure repository is Public

**Need to update after pushing:**
```bash
cd /Users/max/Documents/SpeedReadingApp
git add .
git commit -m "Your update message"
git push
```

## 🎉 You're Ready!

Everything is committed and ready to push. Just follow Steps 1-3 above!
