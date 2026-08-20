# 🚀 START HERE

## Your Live Photo Booth is Ready!

### 📋 What You Got:

✅ Complete React app
✅ Firebase integration (FREE tier)
✅ Admin panel with upload features
✅ Real-time video, accessories, filters
✅ Photo strip generation
✅ Ready to deploy

---

## ⚡ Quick Setup (15 minutes)

### 1️⃣ **Install Node.js** (if you haven't)
Download from: https://nodejs.org/

### 2️⃣ **Create Firebase Project**
1. Go to: https://console.firebase.google.com
2. Create new project (name: "PhotoBooth")
3. Follow `SETUP_GUIDE.md` steps 1-4

### 3️⃣ **Copy Your Firebase Config**
You'll get something like:
```javascript
{
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "..."
}
```

### 4️⃣ **Update Project**
Open: `src/firebaseConfig.js`
Replace the `firebaseConfig` with your actual config

### 5️⃣ **Install & Run**
Open Terminal in this folder and run:
```bash
npm install
npm start
```

Your app opens at: http://localhost:3000

### 6️⃣ **Deploy (when ready)**
```bash
npm run build
firebase deploy
```

---

## 🎮 Test It Out

### As a User:
1. Open http://localhost:3000
2. Click "Create new" session
3. You'll get a code (share with your partner)
4. Choose # photos (3-6)
5. Choose strip design
6. Take photos with accessories!

### As Admin:
1. Click "Admin" link
2. Login: `Khaire` / `Khairephotobooth`
3. Upload test accessory (any PNG image)
4. Go back to session, see it appear!

---

## 📚 Full Documentation

- `SETUP_GUIDE.md` - Step-by-step deployment guide
- `README.md` - Full project details

---

## 🎯 File Structure

```
📁 photobooth-project/
├── 📄 SETUP_GUIDE.md ← Detailed setup (READ THIS!)
├── 📄 README.md ← Full features & customization
├── 📄 START_HERE.md ← This file
├── 📁 src/
│   ├── screens/ ← User & admin pages
│   ├── components/ ← Photo booth components
│   ├── styles/ ← CSS styling
│   ├── firebaseConfig.js ← UPDATE THIS!
│   └── App.js ← Main app
├── 📁 public/
│   └── index.html ← HTML entry
└── package.json ← Dependencies
```

---

## ✨ Next Steps

1. **Setup Firebase** (follow SETUP_GUIDE.md)
2. **Update firebaseConfig.js** with your credentials
3. **Run locally:** `npm install` then `npm start`
4. **Test everything** with a friend
5. **Deploy:** `firebase deploy`
6. **Share your URL!** Friends can join via code

---

## 🆘 If Something's Wrong

### npm install fails?
→ Make sure Node.js is installed
→ Try: `npm install --legacy-peer-deps`

### Camera not working?
→ Allow browser permission
→ Refresh page
→ Try Chrome (best compatibility)

### Firebase config errors?
→ Double-check you copied the ENTIRE config
→ Make sure you replaced YOUR_API_KEY etc.

### Can't login as admin?
→ Username: `Khaire`
→ Password: `Khairephotobooth`
→ Make sure CAPS are correct

---

## 💾 Your Admin Credentials (DON'T LOSE!)

**Username:** `Khaire`
**Password:** `Khairephotobooth`

(Change in `src/screens/AdminLogin.js` if you want)

---

## 🎉 You're All Set!

Follow the steps above and you'll have a working photo booth in 15 minutes!

Questions? Check `SETUP_GUIDE.md` or `README.md`

**Have fun! 📷✨**
