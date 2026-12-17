# Daily Expenses: build the APK

## Option A: on your computer (needs Node.js 18+, Android Studio)
    npm install
    npm run setup
    npm run open
In Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).

## Option B: online, no installs (GitHub)
1. Create a free GitHub account and a new repository.
2. Upload everything in this folder (keep the .github folder).
3. Open the repository's Actions tab, choose "Build APK", click Run workflow.
4. When it finishes, download "daily-expenses-apk" from the run page and unzip it.
5. Send app-debug.apk to your phone and install it (allow unknown sources).

Your app lives in www/index.html. Edit it, then rebuild.
