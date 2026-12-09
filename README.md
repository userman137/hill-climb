# Dino Jump (Android + GitHub Actions APK)

A minimal, zero-dependency Android WebView wrapper around a responsive HTML5 Dino Jump game, configured to build an installable Android `.apk` automatically using **GitHub Actions**.

## How to Build the APK on GitHub

1. Create a new repository on GitHub and push all files in this folder to the `main` branch.
2. Open the **Actions** tab in your GitHub repository.
3. Click the latest **Build Android APK** workflow run.
4. Once it finishes (green checkmark), scroll down to **Artifacts** and download **dino-jump-debug-apk**.
5. Unzip it to get `app-debug.apk`, transfer it to your Android phone, and tap to install (enable *Install unknown apps* if prompted).
