# Live Photo Booth - Complete Setup Guide

## 🚀 Quick Start (15 minutes)

### Step 1: Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com)
2. Click "Create a new project"
3. Name it "PhotoBooth" (or any name you want)
4. Click "Create project"
5. Wait for it to finish creating

### Step 2: Set Up Firebase Services

#### Enable Firestore Database:
1. In Firebase Console, click "Build" → "Firestore Database"
2. Click "Create database"
3. Choose "Start in test mode" (for development)
4. Select location closest to you
5. Click "Create"

#### Enable Cloud Storage:
1. Click "Build" → "Storage"
2. Click "Get started"
3. Choose "Start in test mode"
4. Select location same as Firestore
5. Click "Done"

#### Create Web App:
1. Go to "Project Settings" (gear icon)
2. Under "Your apps", click "</>" (web icon)
3. Name your app "PhotoBooth"
4. Click "Register app"
5. Copy the Firebase config (you'll need this soon)

### Step 3: Get Your Firebase Config

After registering the web app, you'll see a config object like:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_STORAGE_BUCKET",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

**Copy this entire config!**

### Step 4: Update Your Project

1. Open the project folder you downloaded
2. Go to: `src/firebaseConfig.js`
3. Replace the `firebaseConfig` object with your actual config
4. Save the file

### Step 5: Install Dependencies

Open Terminal/Command Prompt in the project folder and run:

```bash
npm install
```

This will download all required packages (takes 2-5 minutes)

### Step 6: Test Locally

Run:

```bash
npm start
```

This opens your app at `http://localhost:3000`

**Try it out!**
- Create a session
- Go to admin login with: `Khaire` / `Khairephotobooth`
- Upload a test accessory or filter

### Step 7: Deploy to Firebase Hosting

1. Install Firebase CLI:
```bash
npm install -g firebase-tools
```

2. Login to Firebase:
```bash
firebase login
```

3. Initialize Firebase:
```bash
firebase init hosting
```

When prompted:
- Select your project
- For public directory, type: `build`
- For single page app, type: `y`
- Don't overwrite `build/index.html`

4. Build your app:
```bash
npm run build
```

5. Deploy:
```bash
firebase deploy
```

**Your website is now LIVE!** 🎉

You'll get a URL like: `https://photobooth-xxxxx.firebaseapp.com`

---

## 📱 How It Works

### For Users:
1. Visit your URL
2. Enter session code OR create new
3. Choose # of photos (3-6)
4. Choose strip design
5. Take photos with accessories/filters
6. Confirm each photo
7. Download final strip

### For Admin:
1. Visit: `https://your-url/admin/login`
2. Login: `Khaire` / `Khairephotobooth`
3. Upload accessories (hat, glasses, etc.)
4. Upload filters
5. Upload strip designs

---

## 🔧 Troubleshooting

**Camera not working?**
- Check browser permissions
- Allow camera access when prompted
- Use Chrome or Firefox (best compatibility)

**Uploads not showing?**
- Check Firebase Storage rules (they should allow all in test mode)
- Verify images are uploaded to correct folder

**Session code not found?**
- Make sure both users are using exact same code
- Check Firestore that session exists

---

## 💾 Database Structure

Your Firestore will have these collections:

```
sessions/
  - code: "BOOTH-1234"
  - photos: []
  - stripDesign: {...}
  
accessories/
  - name: "Red Hat"
  - url: "gs://..."
  
filters/
  - name: "Sepia"
  - url: "gs://..."
  
stripDesigns/
  - name: "Gold Frame"
  - url: "gs://..."
```

---

## 🎨 Customization

### Change colors:
Edit `src/App.css` and component CSS files

### Change admin credentials:
Edit `src/screens/AdminLogin.js`:
```javascript
const ADMIN_USERNAME = 'YourUsername';
const ADMIN_PASSWORD = 'YourPassword';
```

### Add more photo options:
Edit `src/screens/SessionScreen.js` photo count options

---

## 📊 Free Tier Limits (Firebase)

- **Firestore:** 25k reads/writes per day ✅
- **Storage:** 5GB free ✅
- **Hosting:** Unlimited ✅

Light usage (few sessions/day) stays well within free tier!

---

## 🚨 Important Security Notes

**Test Mode Limitations:**
- Anyone can read/write your database
- Use for development/testing only
- Before going public, set proper security rules

**Security Rules** (when ready for public):
```
match /sessions/{document=**} {
  allow read, write: if true;  // For now
}
match /accessories/{document=**} {
  allow read: if true;
  allow write: if isAdmin;  // Add admin check
}
```

---

## 📞 Support

Need help? Check:
- Firebase documentation: https://firebase.google.com/docs
- React docs: https://react.dev
- GitHub issues (if sharing this)

---

**Enjoy your photo booth! Have fun! 🎉📷**
