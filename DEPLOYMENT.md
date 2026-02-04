# Deployment Guide for Quran App v2.0.0

## Prerequisites

- Node.js 18+ installed
- GitHub account
- Netlify account
- Git installed

## Local Setup

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd quran-app-v2
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

## Building for Production

1. **Create production build**
   ```bash
   npm run build
   ```

2. **Test the build locally**
   ```bash
   npm run preview
   ```

## Deploying to Netlify

### Option 1: Using Netlify CLI

1. **Install Netlify CLI**
   ```bash
   npm install -g netlify-cli
   ```

2. **Login to Netlify**
   ```bash
   netlify login
   ```

3. **Deploy**
   ```bash
   netlify deploy --prod
   ```

### Option 2: Git Integration (Recommended)

1. **Push code to GitHub**
   ```bash
   git add .
   git commit -m "Initial commit: Quran App v2.0"
   git push origin main
   ```

2. **Connect on Netlify**
   - Go to https://app.netlify.com
   - Click "Add new site"
   - Choose "Import an existing project"
   - Connect your GitHub account
   - Select the `quran-app-v2` repository

3. **Configure build settings**
   - Build command: `npm run build`
   - Publish directory: `dist`
   - Click "Deploy site"

4. **Automatic deployments**
   - Every push to `main` will trigger a new build
   - Netlify will automatically deploy to production

## Environment Variables

No special environment variables are needed for the basic setup. The app uses public APIs that don't require authentication.

## Domain Setup

To use a custom domain:

1. **Purchase domain** from any registrar
2. **On Netlify dashboard:**
   - Go to Domain settings
   - Click "Add domain"
   - Follow DNS configuration steps

## Monitoring & Analytics

### Performance
- Use Netlify Analytics dashboard to monitor:
  - Build times
  - Deployment success rates
  - Site performance

### Error Tracking
- Check browser console for errors
- Monitor API responses from Alquran Cloud and Aladhan APIs

## PWA Installation

Users can install the app as a PWA:

### On Mobile (iOS)
1. Open in Safari
2. Tap Share → Add to Home Screen
3. App will appear on home screen

### On Mobile (Android)
1. Open in Chrome
2. Tap menu → "Install app"
3. App will appear in app drawer

### On Desktop
1. Open in Chrome/Edge
2. Click install icon in address bar
3. App installs like native application

## Troubleshooting

### Build fails
```bash
# Clear node_modules and reinstall
rm -rf node_modules
npm install
npm run build
```

### Service worker issues
- Clear browser cache
- Unregister old service workers in DevTools
- Hard refresh (Ctrl+Shift+R or Cmd+Shift+R)

### API errors
- Check internet connection
- Verify APIs are accessible:
  - https://api.alquran.cloud/v1/surah
  - https://api.aladhan.com/v1/timings

## Performance Optimization

The app already includes:
- Code splitting with Vite
- Service worker caching
- Image optimization
- Tailwind CSS purging
- Lazy loading of routes

## Security Considerations

- HTTPS is enforced by Netlify
- No sensitive data stored in localStorage
- APIs are read-only (no mutations)
- All external resources from trusted CDNs

## Backup & Maintenance

1. **Version control**
   - Use git tags for releases
   - Keep commit history clean

2. **Dependencies**
   - Regularly update with `npm update`
   - Check for vulnerabilities: `npm audit`

3. **Monitoring**
   - Set up Netlify notifications
   - Monitor error logs

## Support & Documentation

- **Netlify Docs:** https://docs.netlify.com
- **Vite Docs:** https://vitejs.dev
- **React Docs:** https://react.dev
- **Tailwind Docs:** https://tailwindcss.com

## Next Steps

After deployment:

1. ✅ Test all features on production
2. ✅ Test PWA installation
3. ✅ Share app link with community
4. ✅ Gather feedback and iterate
5. ✅ Monitor performance metrics

---

**Happy deploying! May this app be a continuous Sadaqah Jariyah for Dr. Mamman Mohammed.**
