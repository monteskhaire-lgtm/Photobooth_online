# 📷 Live Photo Booth

A real-time, long-distance photo booth application where two people can take photos together, add accessories and filters, and download their combined photo strips.

## ✨ Features

✅ **Real-time video feeds** - See your partner live while taking photos
✅ **Accessories** - Hats, glasses, props that admin can upload
✅ **Filters** - Various filter effects (admin uploadable)
✅ **Strip designs** - Choose photo strip frame design
✅ **Photo confirmation** - Preview before confirming
✅ **Retake option** - Delete unconfirmed photos before locking
✅ **Admin panel** - Upload accessories, filters, and designs
✅ **Firebase-powered** - No backend server needed, uses free tier
✅ **Download options** - Get individual photos or combined strip
✅ **Session-based** - Join via 6-char code or create new

## 🎯 How It Works

### User Flow:
1. **Join/Create** → Enter 6-char code or create new session
2. **Choose** → Select number of photos (3-6) and strip design
3. **Capture** → Take photos one by one with accessories & filters
4. **Confirm** → Preview each photo, confirm or retake
5. **Download** → Get final strip or individual photos
6. **Delete** → Entire session can be deleted anytime

### Admin Features:
- **Login:** `Khaire` / `Khairephotobooth`
- **Upload:** Accessories (images/PNG)
- **Upload:** Filters (images/PNG)
- **Upload:** Strip designs (images/PNG)
- **Manage:** Delete items anytime

## 🚀 Quick Start

### Prerequisites:
- Node.js 14+ installed
- Google account (for Firebase)
- Modern web browser

### Installation:

1. **Clone or download this project**

2. **Install dependencies:**
```bash
npm install
```

3. **Set up Firebase:**
   - Follow `SETUP_GUIDE.md` steps 1-6
   - Update `src/firebaseConfig.js` with your Firebase config

4. **Run locally:**
```bash
npm start
```

5. **Deploy:**
```bash
npm run build
firebase deploy
```

See `SETUP_GUIDE.md` for detailed instructions.

## 📁 Project Structure

```
photobooth-project/
├── src/
│   ├── screens/
│   │   ├── JoinScreen.js         # Join/create session
│   │   ├── SessionScreen.js      # Main photo booth
│   │   ├── AdminLogin.js         # Admin login
│   │   └── AdminPanel.js         # Upload accessories/filters
│   ├── components/
│   │   ├── PhotoCapture.js       # Camera & capture
│   │   ├── PhotoPreview.js       # Preview & confirm
│   │   ├── AccessorySelector.js  # Choose accessories
│   │   ├── FilterSelector.js     # Choose filters
│   │   ├── StripDesignSelector.js # Choose design
│   │   └── Gallery.js            # Final gallery
│   ├── styles/                   # CSS files
│   ├── firebaseConfig.js         # Firebase setup
│   └── App.js                    # Main app
├── public/
│   └── index.html               # HTML entry
├── SETUP_GUIDE.md               # Detailed setup instructions
├── firebase.json                # Firebase config
└── package.json                 # Dependencies
```

## 🔑 Firebase Free Tier

**Firestore:** 25k reads/writes per day ✅
**Storage:** 5GB free ✅
**Hosting:** Unlimited ✅

Perfect for 1-2 sessions/day usage!

## 🎨 Customization

### Change admin credentials:
Edit `src/screens/AdminLogin.js`

### Change colors/theme:
Edit `src/App.css` and component CSS files

### Add more photo options:
Edit photo count buttons in `src/screens/SessionScreen.js`

## 📱 Browser Support

- Chrome ✅
- Firefox ✅
- Safari ✅
- Edge ✅

**Best on:**
- Desktop/Laptop (for video feeds)
- Mobile with camera access

## 🔐 Security Notes

This runs on Firebase test mode (anyone can read/write).

**For production:**
1. Set proper Firestore security rules
2. Implement user authentication
3. Add rate limiting
4. Change admin credentials

See Firebase documentation for security best practices.

## 📊 Database Collections

```javascript
// Sessions
{
  code: "BOOTH-7842",
  createdAt: timestamp,
  photos: [/* photo metadata */],
  stripDesign: "design-id"
}

// Accessories (admin uploads)
{
  name: "Red Hat",
  url: "gs://storage/..."
}

// Filters (admin uploads)
{
  name: "Sepia",
  url: "gs://storage/..."
}

// Strip Designs (admin uploads)
{
  name: "Gold Frame",
  url: "gs://storage/..."
}
```

## 🐛 Troubleshooting

**Camera not working?**
- Check browser camera permissions
- Allow when prompted
- Reload page

**Session not found?**
- Verify exact code (case-sensitive)
- Both users must use same code
- Session might have expired

**Admin login failing?**
- Check credentials: `Khaire` / `Khairephotobooth`
- Refresh page and try again

## 📞 Support

- Firebase Docs: https://firebase.google.com/docs
- React Docs: https://react.dev
- MDN Web Docs: https://developer.mozilla.org

## 📄 License

Free to use and modify!

---

**Made with ❤️ for long-distance memories! 📷**

Have fun! 🎉
