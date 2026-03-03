# Speed Reading App

A minimalist web-based speed reading application with AI-powered comprehension quizzes.

## Features

### Speed Reading
- 📖 Paste any text or upload a PDF and read it one word at a time
- 📄 PDF text extraction (automatically extracts text from uploaded PDFs)
- 🎯 Fixed focal point - one letter stays centered while words adjust around it
- ⚡ Adjustable speed: 100-1000 words per minute
- 🔖 Bookmarking - save your position and resume later
- 🎯 Word navigation - start at any word number or jump during reading
- ⏪ Go back 5 seconds feature
- 🎨 Three color themes: Dark, Light, and Sepia
- ⚙️ Configurable focal letter position (first, 1/3, center, 2/3)
- ⌨️ Keyboard shortcuts (Space, B, M, Arrow keys, etc.)

### Comprehension Quizzes
- 🤖 AI-generated multiple choice questions
- 📊 Three difficulty levels (Easy, Medium, Hard)
- ⏱️ Immediate or end-of-quiz feedback
- 📝 Detailed explanations for each answer
- 🎓 Complete score breakdown and review

## How to Use

### Basic Reading

1. Open `index.html` in your web browser
2. Load your text:
   - **Option A**: Paste or type text in the text area
   - **Option B**: Click "Upload PDF" button and select a PDF file
3. Configure your preferences:
   - Reading speed (WPM)
   - Color theme
   - Focal letter position
4. (Optional) Enter a starting word number to begin reading from that position
5. Click **Start Reading** (or **Resume from Bookmark** if you have a saved position)
6. Use controls and keyboard shortcuts:
   - **Space**: Play/Pause
   - **B**: Go back 5 seconds
   - **M**: Save bookmark at current position
   - **R**: Reset to beginning
   - **Escape**: Exit reading mode
   - **Arrow Left**: Go back one word (when paused)
   - **Arrow Right**: Go forward one word (when paused)
7. Jump to any word by clicking the word number in the bottom control bar, typing a new number, and pressing Enter

### Bookmarking

- **Save Position**: Click 🔖 button or press **M** while reading
- **Resume Later**: Your bookmark is saved automatically - come back anytime and click "Resume from Bookmark"
- **Persistent**: Bookmarks are saved in your browser and persist across sessions

### Taking Quizzes

1. Read your text using the speed reader
2. Click the **📝** button in the reading controls
3. Configure quiz settings:
   - **API Key**: Enter your OpenAI API key (see below)
   - **Number of Questions**: 3, 5, 10, or 15
   - **Difficulty**: Easy, Medium, or Hard
   - **Feedback Timing**: Immediate or At End
4. Click **Generate Quiz** (takes a few seconds)
5. Answer multiple choice questions
6. Review your results with detailed explanations

### Getting an OpenAI API Key

The quiz feature requires an OpenAI API key:

1. Go to https://platform.openai.com/api-keys
2. Create an account or sign in
3. Click **"Create new secret key"**
4. Copy and save your key immediately
5. Paste it into the app (it's stored locally in your browser only)

**Note:** Your API key is stored only in your browser's localStorage and is never sent anywhere except directly to OpenAI's API. You are responsible for any API usage costs (typically $0.001-$0.01 per quiz).

**Cost Management:**
- Set spending limits on your OpenAI account
- Monitor usage at https://platform.openai.com/usage
- Quiz generation is very affordable with GPT-3.5-turbo

## Technical Details

### Tech Stack
- Pure HTML, CSS, and JavaScript (no dependencies!)
- No build process required
- Works offline (except quiz generation)

### Browser Compatibility
- Modern browsers (Chrome, Firefox, Safari, Edge)
- localStorage support required for API key persistence

### File Structure
```
├── index.html          # Main HTML structure
├── styles.css          # All styling and themes
├── app.js             # Application logic
├── README.md          # This file
├── SECURITY.md        # Security guidelines
└── .gitignore         # Git ignore patterns
```

## Deployment

### GitHub Pages

1. Push this repository to GitHub
2. Go to repository Settings → Pages
3. Select your source branch (main or gh-pages)
4. Your app will be live at `https://yourusername.github.io/repository-name/`

### Local Hosting

Simply open `index.html` in any web browser. No server required!

## Configuration

All settings are adjustable through the UI:
- Reading speed: 100-1000 WPM (default: 300)
- Focal point: First, 1/3, Center, 2/3 (default: 1/3)
- Theme: Dark, Light, Sepia (default: Dark)
- Quiz questions: 3, 5, 10, 15 (default: 5)
- Quiz difficulty: Easy, Medium, Hard (default: Medium)
- Feedback timing: Immediate or At End (default: Immediate)

## Privacy & Security

- **API keys** are stored in your browser's localStorage only
- **No data** is sent to any server except OpenAI (only when generating quizzes)
- **No tracking** or analytics
- **No cookies**
- All processing happens client-side

See [SECURITY.md](SECURITY.md) for detailed security information.

## Tips for Best Speed Reading Experience

1. **Start Slow**: Begin at 200-300 WPM and gradually increase
2. **Use 1/3 Position**: The focal point at 1/3 is optimal for most readers
3. **Minimize Distractions**: Use full-screen mode
4. **Practice Regularly**: Your reading speed will improve with practice
5. **Test Comprehension**: Use quizzes to ensure you're retaining information

## Known Limitations

- Quiz generation requires internet connection and OpenAI API key
- Very long texts may be truncated for quiz generation
- Best experienced on desktop/tablet (mobile works but smaller display)

## Future Enhancements (Optional)

- [ ] Save reading progress
- [ ] Import text from files
- [ ] Export reading statistics
- [ ] Adjustable font size
- [ ] Punctuation-aware pausing
- [ ] Offline quiz generation with simpler rule-based questions

## License

This project is open source. Feel free to use, modify, and distribute.

## Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests
- Improve documentation

## Support

If you encounter issues:
1. Check that you're using a modern browser
2. Ensure JavaScript is enabled
3. For quiz issues, verify your OpenAI API key is valid
4. Clear browser cache and localStorage if needed

## Acknowledgments

- Speed reading technique based on Rapid Serial Visual Presentation (RSVP)
- Quiz generation powered by OpenAI GPT-3.5-turbo

---

**Enjoy your speed reading! 📚⚡**
