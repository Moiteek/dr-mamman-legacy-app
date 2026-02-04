# Quran App v2.0.0 - Sadaqah Jariyah for Dr. Mamman Mohammed

A modern, full-featured Progressive Web App for reading the Quran, tracking prayer times, and daily azkar.

## 🌟 Features

- 📖 **Complete Quran** - Read the full Quran with multiple English translations
- 🕌 **Prayer Times** - Accurate prayer times based on your location
- 🤲 **Daily Azkar** - Morning and evening remembrances with dhikr counter
- 📱 **PWA Support** - Install as app on mobile and desktop, works offline
- 🌙 **Dark Mode** - Beautiful dark theme for night reading
- 🔖 **Bookmarks** - Save and organize your favorite verses
- 🎧 **Multiple Translations** - Choose from various English translations
- 📍 **Location Services** - Automatic location detection for prayer times
- 📅 **Reading Progress** - Continue from where you left off
- ⚡ **Lightning Fast** - Built with React and Vite for optimal performance

## 🛠️ Tech Stack

- **React 18** - UI framework
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Styling
- **Zustand** - State management
- **React Router** - Navigation
- **Axios** - HTTP client
- **Vite PWA Plugin** - Progressive Web App support
- **Lucide React** - Icons
- **date-fns** - Date handling

## 📦 Installation & Setup

### Prerequisites

- Node.js 18 or higher
- npm or yarn

### Local Development

```bash
# Clone the repository
git clone <your-repo-url>
cd quran-app-v2

# Install dependencies
npm install

# Start development server
npm run dev

# The app will be available at http://localhost:5173
```

### Building for Production

```bash
# Create production build
npm run build

# Preview production build
npm run preview
```

## 🌐 API Services

This app uses two main APIs:

1. **Al-Quran Cloud API** - For Quran text and translations
   - Endpoint: https://api.alquran.cloud/v1
   - Features: Multiple translations, surahs, search

2. **Aladhan API** - For prayer times and Islamic calendar
   - Endpoint: https://api.aladhan.com/v1
   - Features: Prayer times, Hijri dates, calculation methods

## 🚀 Deployment

### Deploying to Netlify

1. **Push code to GitHub**
   ```bash
   git push origin main
   ```

2. **Connect to Netlify**
   - Go to https://netlify.com
   - Click "New site from Git"
   - Select your repository
   - Build settings:
     - Build command: `npm run build`
     - Publish directory: `dist`

3. **Deploy**
   - Netlify will automatically deploy on every push to main

### Environment Variables

Create a `.env` file in the root directory:

```
VITE_QURAN_API_URL=https://api.alquran.cloud/v1
VITE_PRAYER_API_URL=https://api.aladhan.com/v1
```

## 📁 Project Structure

```
quran-app-v2/
├── public/
│   ├── icons/          # PWA icons
│   ├── images/         # App images
│   └── manifest.json   # PWA manifest
├── src/
│   ├── components/     # React components
│   │   ├── common/     # Reusable components
│   │   ├── layout/     # Layout components
│   │   ├── quran/      # Quran-related components
│   │   ├── prayer/     # Prayer-related components
│   │   ├── azkar/      # Azkar components
│   │   └── biography/  # Biography components
│   ├── pages/          # Page components
│   ├── services/       # API and storage services
│   ├── hooks/          # Custom React hooks
│   ├── store/          # Zustand state management
│   ├── utils/          # Utility functions
│   ├── data/           # Static data files
│   ├── App.jsx         # Root app component
│   ├── main.jsx        # Entry point
│   └── index.css       # Global styles
├── vite.config.js      # Vite configuration
├── tailwind.config.js  # Tailwind CSS configuration
├── postcss.config.js   # PostCSS configuration
├── netlify.toml        # Netlify configuration
└── package.json        # Dependencies and scripts
```

## 🔄 State Management

This app uses **Zustand** for state management. The main store (`useStore`) manages:

- **Quran State** - Current surah, verses, search results
- **Prayer State** - Prayer times, next prayer, location
- **User State** - Bookmarks, settings, reading history
- **UI State** - Theme, sidebar, audio player state

## 🔌 Key Hooks

- `useQuran()` - Fetch and manage Quran data
- `usePrayerTimes()` - Fetch prayer times for location
- `useGeolocation()` - Get user's location
- Custom hooks provide clean component logic

## 💾 Local Storage

The app persists data locally:

- **bookmarks** - Saved verses
- **settings** - User preferences
- **lastRead** - Reading progress
- **readingHistory** - Historical reading data

## 🎯 Features in Detail

### Reading Quran
- Browse all 114 surahs
- Read Arabic text with translations
- Search across the Quran
- Bookmark favorite verses
- Continue from last read position

### Prayer Times
- Enable location to get prayer times
- View times for all 5 daily prayers
- See countdown to next prayer
- Support for different calculation methods

### Daily Azkar
- Morning, evening, and sleep duas
- Interactive dhikr counter with haptic feedback
- Progress tracking with visual indicators
- Benefit descriptions for each dua

### Biography
- Learn about Dr. Mamman Mohammed
- Send duas for him
- Sadaqah Jariyah for his memory

## 📱 PWA Features

This app is a fully functional Progressive Web App:

- **Installable** - Add to home screen on mobile and desktop
- **Offline Support** - Works without internet connection
- **App-like Experience** - Full-screen, no address bar
- **Fast Loading** - Service workers cache assets
- **Push Notifications** - Prayer time reminders (future)

## 🌍 Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers on iOS 14+ and Android 6+

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This is a memorial project created as **Sadaqah Jariyah** for Dr. Mamman Mohammed (1952-2025).

## 🙏 Acknowledgments

- **Al-Quran Cloud** for providing the Quran API
- **Aladhan** for prayer times API
- **Tailwind CSS** for the amazing utility framework
- **Vite** for the blazing-fast build tool

## 📞 Support

For issues, questions, or suggestions, please open an issue on GitHub.

---

**May Allah grant Dr. Mamman Mohammed the highest ranks in Jannah. Ameen.**
