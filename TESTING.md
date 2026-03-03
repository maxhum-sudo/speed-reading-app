# Testing Guide

## Testing the PDF Feature

### Quick Test

1. **Refresh the browser** where the app is open (or reopen `index.html`)
2. Look for the **"Upload PDF"** button above the text area
3. Click it and select any PDF file from your computer
4. The text should automatically extract and appear in the textarea
5. You'll see a checkmark with the filename when it's done
6. Click **Start Reading** to test the speed reader with the PDF content

### What to Test

**PDF Upload:**
- ✅ Click "Upload PDF" button
- ✅ Select a PDF file
- ✅ Text appears in the textarea automatically
- ✅ Filename shows with checkmark
- ✅ Word count updates

**Mixed Usage:**
- ✅ Upload a PDF, then manually edit the text
- ✅ Upload a PDF, then click "Clear" - everything resets
- ✅ Paste text manually, then upload PDF - PDF overwrites

**Edge Cases:**
- Try a small PDF (1-2 pages)
- Try a larger PDF (10+ pages)
- Try a PDF with images (text should still extract)

### If You Don't Have a PDF Handy

Create a test PDF:
1. Open any text document or website
2. Print to PDF (Cmd+P, then "Save as PDF")
3. Use that PDF to test

Or use this sample text to test without PDF:
```
The quick brown fox jumps over the lazy dog. This is a test of the speed reading application. It should display one word at a time with a red letter that stays in the center of the screen. The focal point can be adjusted to different positions within each word.
```

## Testing the Full App

### Speed Reading
1. ✅ Load text (paste or PDF)
2. ✅ Adjust speed slider (100-1000 WPM)
3. ✅ Change color theme
4. ✅ Adjust focal letter position
5. ✅ Click Start Reading
6. ✅ Verify words appear CENTERED with red letter
7. ✅ Test Space to pause/play
8. ✅ Test Escape to exit
9. ✅ Test Arrow keys to navigate

### Quiz Feature (requires OpenAI API key)
1. ✅ After reading, click 📝 button
2. ✅ Enter API key
3. ✅ Configure quiz settings
4. ✅ Generate quiz
5. ✅ Answer questions
6. ✅ Check feedback (immediate or at end)
7. ✅ Review results

## Known Issues to Check

- ❌ Words appearing on right side instead of center? (Should be fixed now)
- ❌ PDF not loading? Check browser console (F12) for errors
- ❌ Quiz not working? Verify API key is valid

## Browser Console

If anything doesn't work:
1. Press F12 (or Cmd+Option+I on Mac)
2. Click "Console" tab
3. Look for error messages (red text)
4. Share any errors you see

## Ready for GitHub?

Once you've tested and everything works:
- All changes are committed ✅
- Git history is clean ✅
- Ready to push to GitHub ✅

See DEPLOY.md for upload instructions!
