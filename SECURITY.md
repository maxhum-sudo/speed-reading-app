# Security Guide for Speed Reading App

## API Key Management

### For Local Development

1. **Using the App Locally:**
   - Open `index.html` in your browser
   - Click the 📝 quiz button during reading
   - Enter your OpenAI API key in the input field
   - The key is automatically saved in your browser's localStorage
   - You only need to enter it once per browser

2. **Getting an API Key:**
   - Go to https://platform.openai.com/api-keys
   - Create an account or sign in
   - Click "Create new secret key"
   - Copy and save it immediately (you won't see it again!)

### For GitHub Pages Deployment

**Current Implementation (Recommended):**

This app uses a **user-provided API key** model, which is the most secure approach for static sites:

✅ **Safe to Deploy As-Is**
- No API keys are embedded in the code
- Each user provides their own key
- Keys are stored only in the user's browser
- No server-side storage or exposure risk

**Before Deploying:**

1. **Review `.gitignore`** - Ensure you never commit:
   - API keys
   - Environment files
   - Any test keys you used

2. **Add a `.gitignore` file** if you don't have one:
   ```
   .env
   .env.local
   config.local.js
   *.key
   ```

3. **Clear Browser Storage** - Before committing, make sure you don't accidentally include localStorage dumps or browser caches

## Alternative Architectures

### Option A: User-Provided Keys (Current - Best for Static Sites)

**Implementation:** ✅ Already implemented

**Use when:**
- Deploying to GitHub Pages or static hosting
- Users are tech-savvy enough to get API keys
- You want zero infrastructure costs
- Maximum security (no key exposure risk)

### Option B: Backend Proxy Server

**Implementation:** Requires additional setup

If you want to provide API access without users needing their own keys:

```
[Frontend] → [Your Backend API] → [OpenAI API]
              (Stores API key)
```

**Setup Steps:**

1. Create a backend service (Node.js example):

```javascript
// server.js
const express = require('express');
const cors = require('cors');
require('dotenv').config();

const app = express();
app.use(cors());
app.use(express.json());

app.post('/api/generate-quiz', async (req, res) => {
  const { text, numQuestions, difficulty } = req.body;
  
  // Rate limiting and validation here
  
  const response = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${process.env.OPENAI_API_KEY}`
    },
    body: JSON.stringify({
      // ... OpenAI request
    })
  });
  
  const data = await response.json();
  res.json(data);
});

app.listen(3000);
```

2. Deploy backend to:
   - **Vercel**: Serverless functions (free tier available)
   - **Railway**: Easy deployment (free tier)
   - **Heroku**: Classic option (paid)
   - **AWS Lambda**: Serverless (pay per use)

3. Set environment variable:
   ```
   OPENAI_API_KEY=sk-your-actual-key-here
   ```

4. Update frontend to call your backend instead of OpenAI directly

**Pros:**
- Users don't need their own API keys
- You control costs (add rate limiting)
- More user-friendly

**Cons:**
- Infrastructure costs (hosting + OpenAI usage)
- Need to implement rate limiting
- More complex to maintain
- API key is now YOUR responsibility

## Best Practices

### 1. Never Commit API Keys
- Don't hardcode keys in JavaScript files
- Don't commit `.env` files
- Use `.gitignore` properly

### 2. Client-Side Storage (Current Approach)
- localStorage is appropriate for this use case
- Keys never leave the user's browser
- Each user manages their own security

### 3. If Using Backend Proxy
- Store keys in environment variables only
- Use rate limiting to prevent abuse
- Implement authentication if needed
- Monitor API usage and costs
- Consider usage quotas per user

### 4. OpenAI API Security
- Set usage limits on your OpenAI account
- Monitor usage regularly at https://platform.openai.com/usage
- Rotate keys periodically
- Disable keys if compromised immediately

## Deployment Checklist

Before pushing to GitHub:

- [ ] Remove any test API keys from code
- [ ] Add `.gitignore` with sensitive file patterns
- [ ] Review all files for hardcoded credentials
- [ ] Test with a fresh browser (no localStorage)
- [ ] Document that users need their own API keys in README

For GitHub Pages:

- [ ] Push to `gh-pages` branch or configure in repo settings
- [ ] Update README with deployment URL
- [ ] Add instructions for getting OpenAI API keys
- [ ] Consider adding a demo video/GIF

## User Instructions

Add this to your README:

```markdown
## Using the Quiz Feature

1. Sign up for an OpenAI API key at https://platform.openai.com/api-keys
2. Open the app and paste text to read
3. Click the 📝 quiz button
4. Enter your API key (stored locally in your browser only)
5. Configure quiz settings and generate questions

**Note:** Your API key is stored only in your browser and is never sent anywhere except directly to OpenAI's API. You are responsible for any OpenAI API usage costs.
```

## Cost Management

For users of your app:

- Quiz generation typically costs $0.001 - $0.01 per quiz (depending on text length)
- Recommend setting spending limits on OpenAI account
- Monitor usage at https://platform.openai.com/usage

## Questions?

If you want to switch to the backend proxy model, you'll need to:
1. Set up a backend server
2. Modify the `callOpenAI()` function in `app.js` to call your backend instead
3. Deploy both frontend (GitHub Pages) and backend (your choice of platform)
