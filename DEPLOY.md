# Deployment Guide

Your app is now ready to push to GitHub! Follow these steps:

## Step 1: Create a GitHub Repository

1. Go to https://github.com/new
2. Repository name: `speed-reading-app` (or whatever you prefer)
3. Description: "Speed reading app with AI-powered comprehension quizzes"
4. Make it **Public** (required for free GitHub Pages)
5. **DO NOT** initialize with README, .gitignore, or license (we already have these)
6. Click "Create repository"

## Step 2: Push to GitHub

Copy and run these commands in your terminal:

```bash
cd /Users/max/Documents/SpeedReadingApp

# Add your GitHub repository as remote (replace USERNAME and REPO-NAME)
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git

# Push your code
git branch -M main
git push -u origin main
```

**Example:**
If your GitHub username is `maxhum` and repo name is `speed-reading-app`:
```bash
git remote add origin https://github.com/maxhum/speed-reading-app.git
git branch -M main
git push -u origin main
```

## Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top menu)
3. Click **Pages** (left sidebar)
4. Under "Source", select **main** branch
5. Click **Save**
6. Wait 1-2 minutes for deployment
7. Your app will be live at: `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`

## Step 4: Test Your Live App

Once deployed:
1. Visit your GitHub Pages URL
2. Test the speed reader functionality
3. Test the quiz feature (you'll need your OpenAI API key)

## Making Updates Later

When you make changes to your app:

```bash
cd /Users/max/Documents/SpeedReadingApp

# See what changed
git status

# Stage all changes
git add .

# Commit with a descriptive message
git commit -m "Description of your changes"

# Push to GitHub
git push
```

GitHub Pages will automatically update your site within 1-2 minutes!

## Troubleshooting

### "Permission denied" when pushing
You need to authenticate with GitHub. Options:
- Use a Personal Access Token instead of password
- Set up SSH keys (recommended)

**Creating a Personal Access Token:**
1. Go to https://github.com/settings/tokens
2. Click "Generate new token (classic)"
3. Select scopes: `repo` (full control)
4. Generate and copy the token
5. Use this token as your password when pushing

### Page shows 404
- Wait 2-3 minutes after enabling GitHub Pages
- Check that you selected the correct branch in Settings → Pages
- Make sure repository is Public

### Quiz not working
- Users need their own OpenAI API keys
- Check browser console (F12) for errors
- Verify API key is valid

## Optional: Custom Domain

Want to use your own domain?

1. Buy a domain from Namecheap, Google Domains, etc.
2. In your repo, go to Settings → Pages
3. Enter your custom domain
4. Configure DNS records with your domain provider:
   - Add CNAME record pointing to `YOUR-USERNAME.github.io`

## Security Reminder

✅ Your code is safe to make public because:
- No API keys are hardcoded
- Users provide their own keys
- Keys are stored in browser localStorage only
- .gitignore prevents sensitive files from being committed

## Current Repository Status

✅ Git initialized  
✅ Initial commit created  
✅ All files committed  
✅ Ready to push!  

**What's committed:**
- index.html (main app)
- styles.css (styling)
- app.js (functionality)
- README.md (documentation)
- SECURITY.md (security guide)
- .gitignore (prevents committing sensitive files)

**Next step:** Create GitHub repo and push (see Step 1 above)
