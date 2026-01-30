# Firebase Configuration Instructions

## Step-by-Step Setup

### 1. Create Firebase Project

1. Go to https://console.firebase.google.com/
2. Click "Create a project"
3. Enter project name: `pdss-showcase`
4. Continue and create project
5. Wait for project to initialize

### 2. Get Firebase Config

1. In Firebase Console, click the gear icon (Settings)
2. Go to "Project settings"
3. Scroll to "Your apps" section
4. Click Web icon (</>) to register web app
5. Copy the config object that looks like:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "pdss-showcase.firebaseapp.com",
  projectId: "pdss-showcase",
  storageBucket: "pdss-showcase.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc..."
};
```

### 3. Update src/config/firebase.js

Replace the TODO values with your config from step 2.

### 4. Create Firestore Database

1. In Firebase Console, go to "Firestore Database"
2. Click "Create database"
3. Choose "Production mode" for security rules
4. Select region (closest to your users)
5. Click "Enable"
6. Go to "Collections" tab
7. Click "Create collection"
8. Enter collection name: `designs`
9. Click "Next" and "Save" (can add documents later)

### 5. Create Storage Bucket

1. In Firebase Console, go to "Storage"
2. Click "Get started"
3. Accept default security rules for now
4. Click "Done"
5. Note the bucket name (e.g., `pdss-showcase.appspot.com`)

### 6. Enable Authentication

1. In Firebase Console, go to "Authentication"
2. Click "Get started"
3. Click "Email/Password" provider
4. Toggle "Enable" to ON
5. Click "Save"
6. Optional: Add test user for initial testing
   - Go to "Users" tab
   - Click "Add user"
   - Enter test email and password

### 7. Security Rules (Production)

#### Firestore Rules

Go to Firestore "Rules" tab and use:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Allow anyone to read designs
    match /designs/{document=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

#### Storage Rules

Go to Storage "Rules" tab and use:

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /designs/{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

### 8. Test the Setup

1. Start the development server: `npm run dev`
2. Navigate to Gallery page - should load sample designs
3. Try adding a design to selection
4. Go to Contact page - should show selected designs
5. Try the WhatsApp button (will fail if WhatsApp not installed, but should attempt)
6. Visit `/admin` - should show login form
7. Create an admin account with your email
8. After login, try uploading a design
9. Check Firestore - new design document should appear
10. Check Storage - new image should appear

## Troubleshooting

### Issue: "Firebase initialization failed"
- Check your config in `src/config/firebase.js`
- Verify all keys match your Firebase project
- Clear browser cache and try again

### Issue: "Permission denied" when uploading
- Verify Storage security rules allow authenticated writes
- Check that authentication is enabled
- Make sure you're logged in as admin

### Issue: "Document not found" when reading
- Verify Firestore database exists and is readable
- Check that security rules allow public read access
- Create sample data manually in Firestore

### Issue: Admin can't login
- Verify Email/Password authentication is enabled
- Check user exists in Authentication section
- Try creating a new user account

### Issue: WhatsApp link not working
- Update the phone number in `src/pages/Contact.jsx`
- Use format: `+234XXXXXXXXXX` (country code included)
- Test on mobile device (WhatsApp web may not work on desktop)

## Environment Variables (Optional)

For production, you might want to use environment variables:

1. Create `.env.local` file in root:
```
VITE_FIREBASE_API_KEY=YOUR_API_KEY
VITE_FIREBASE_AUTH_DOMAIN=YOUR_AUTH_DOMAIN
# ... etc
```

2. Update `src/config/firebase.js` to use them:
```javascript
const firebaseConfig = {
  apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
  // ... etc
}
```

3. Add to `.gitignore`:
```
.env.local
```

## Next Steps

1. Update WhatsApp number in `src/pages/Contact.jsx`
2. Update Instagram, TikTok URLs and email
3. Replace favicon (currently emoji) with actual image
4. Replace sample designs with real product images
5. Add more designs through admin panel
6. Test all features thoroughly
7. Deploy to production when ready

## Helpful Resources

- [Firebase Documentation](https://firebase.google.com/docs)
- [Firestore Guide](https://firebase.google.com/docs/firestore)
- [Storage Documentation](https://firebase.google.com/docs/storage)
- [Authentication Guide](https://firebase.google.com/docs/auth)
