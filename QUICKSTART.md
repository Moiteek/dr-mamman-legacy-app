# 🚀 Quick Start Guide - Quran App v2.0

## ⚡ 5-Minute Setup

### Step 1: Navigate to Project
```bash
cd "c:\Users\HomePC\OneDrive\Documents\Projects\quran-app-v2"
```

### Step 2: Install Dependencies
```bash
npm install
```

This will install all required packages:
- React 18, React Router, React DOM
- Zustand (state management)
- Axios (HTTP client)
- Tailwind CSS
- Vite PWA Plugin
- Lucide React (icons)
- date-fns
- And all dev dependencies

### Step 3: Start Development Server
```bash
npm run dev
```

Open http://localhost:5173 in your browser

## 📦 NPM Commands

### Development
```bash
npm run dev        # Start dev server with hot reload
```

### Production Build
```bash
npm run build      # Create optimized production build
npm run preview    # Preview the production build locally
```

### Linting (Optional)
```bash
npm run lint       # Check for linting errors
```

## 🎯 First Run Checklist

- [ ] Open http://localhost:5173
- [ ] Click through all pages:
  - [ ] Home page
  - [ ] Quran surahs list
  - [ ] Click a surah to read
  - [ ] Prayer times (click "Enable Location")
  - [ ] Daily Azkar with counter
  - [ ] Biography page
  - [ ] Bookmarks (save a verse first)
  - [ ] Settings

- [ ] Test bookmarking a verse
- [ ] Test dark mode toggle
- [ ] Test responsive design (resize browser)
- [ ] Test settings changes

## 🌐 Deploying to Netlify

### Method 1: Using Git (Recommended)

```bash
# 1. Initialize git if not already done
git init

# 2. Add all files
git add .

# 3. Commit
git commit -m "Quran App v2.0 - Initial commit"

# 4. Create main branch
git branch -M main

# 5. Add remote (replace with your GitHub URL)
git remote add origin https://github.com/YOUR_USERNAME/quran-app-v2.git

# 6. Push to GitHub
git push -u origin main

# 7. Go to https://app.netlify.com and connect your repo
# Netlify will auto-detect Vite config and deploy
```

### Method 2: Using Netlify CLI

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Deploy
netlify deploy --prod
```

## 📁 Project Structure at a Glance

```
quran-app-v2/
├── src/
│   ├── components/     # All React components
│   ├── pages/          # Page components
│   ├── services/       # API & storage
│   ├── store/          # Zustand state
│   ├── hooks/          # Custom hooks
│   ├── utils/          # Helper functions
│   ├── data/           # JSON data
│   ├── App.jsx         # Main app
│   ├── main.jsx        # Entry point
│   └── index.css       # Global styles
├── public/             # Static files
├── package.json        # Dependencies
├── vite.config.js      # Vite config
├── tailwind.config.js  # Tailwind config
├── README.md           # Full documentation
└── DEPLOYMENT.md       # Deployment guide
```

## 🎨 Customization

### Change App Title
Edit `index.html`:
```html
<title>Quran App - Dr. Mamman Mohammed</title>
```

### Change Theme Colors
Edit `tailwind.config.js` - `colors.primary` section

### Add Custom Images
Place in `public/images/` and reference in components

### Modify Azkar
Edit `src/data/azkar.json`

### Customize Homepage
Edit `src/pages/HomePage.jsx`

## 🐛 Troubleshooting

### Port 5173 Already in Use
```bash
# Specify different port
npm run dev -- --port 3000
```

### Module not found errors
```bash
# Reinstall node_modules
rm -rf node_modules
npm install
```

### Build errors
```bash
# Check Node version (should be 18+)
node --version

# Try building again
npm run build
```

### PWA not working
- Clear browser cache
- Hard refresh (Ctrl+Shift+R)
- Check browser DevTools > Application > Service Workers

## 📱 Testing PWA

### Desktop Chrome
1. Open DevTools (F12)
2. Click "Application" tab
3. Check "Offline" checkbox
4. Refresh page - should still work

### Mobile
1. Open app in mobile browser
2. Look for "Install" prompt
3. Click to add to home screen
4. Open installed app
5. Can work offline

## 🔗 Useful Links

- **Quran API**: https://api.alquran.cloud/
- **Prayer Times API**: https://aladhan.com/
- **Vite Docs**: https://vitejs.dev
- **React Docs**: https://react.dev
- **Tailwind Docs**: https://tailwindcss.com
- **Zustand Docs**: https://github.com/pmndrs/zustand

## 💡 Tips

1. **Hot Reload**: Vite auto-reloads on file save - no need to refresh
2. **Dark Mode**: Toggle in header to test dark theme
3. **Bookmarks**: Persist to localStorage automatically
4. **Reading History**: Last read position saved automatically
5. **Location**: Allow browser to access location for prayer times

## 🎯 Next Steps After Deployment

1. **Test on mobile**: Open URL on phone
2. **Install as PWA**: Use install prompt
3. **Test offline**: Disconnect internet
4. **Monitor performance**: Check Netlify analytics
5. **Gather feedback**: Ask users for improvements

## 🆘 Need Help?

- Check README.md for full documentation
- Check DEPLOYMENT.md for deployment help
- Review code comments in components
- Check browser console for errors (F12)

---

**You're all set! The app is ready to use and deploy. 🚀**

Questions? Open the project in VS Code and explore the well-organized file structure!
