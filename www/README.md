# Abyssinian Learn – setup guide

## What is in this folder
- www/index.html – the whole app (screens, quiz, marks, points, English/Amharic, read-aloud).
- capacitor.config.json – app name and package id (com.abyssinian.learn).
- .github/workflows/build-apk.yml – builds the Android APK in the cloud.

## Step 1: Put it on GitHub
1. Create a free account at github.com and a new repository named abyssinian-learn.
2. Upload all these files (drag and drop works), keeping the folders.

## Step 2: Build the APK
1. Open the repository's Actions tab.
2. Choose "Build Android APK" and press "Run workflow".
3. When it finishes (about 5–10 minutes), download the artifact abyssinian-learn-debug-apk.
4. Copy the APK to an Android phone and install it (allow installs from unknown sources).

## Step 3: Test
- Try: sign-up name, grade, language switch, a quiz, marks on the progress page, offline use (airplane mode).
- Test on a cheap phone.

## Step 4: Before publishing (you do this)
- Replace the sample quiz with real, approved questions (QUIZ in index.html).
- Get permission to use textbooks and past exams.
- Write and host a privacy policy; add its link to the app and Play Console.
- Create a Google Play Console account (about $25 one-time).
- Create a release signing key and keep it safe.
- Build a signed AAB for Google Play, not the debug APK.

## Known limits of this first version
- Google sign-in is not connected yet; the name is stored only on the phone.
- Marks are saved on the phone only and do not sync.
- Video lessons show "Coming soon".
- Quiz questions are samples.
