# Generate APK from GitHub Repository

This project already includes a GitHub Actions workflow that builds a debug APK.

## 1) Create repository
- Create a new GitHub repository.
- Upload all extracted files from `algo_dashboard_android_project_with_github_actions.zip` to the repository root.

## 2) Verify required files
Make sure these paths exist:
- `.github/workflows/android-apk.yml`
- `app/build.gradle`
- `app/src/main/assets/algo_dashboard_neo_grid.html`
- `app/src/main/assets/algo_dashboard_aurora_light.html`
- `app/src/main/assets/events.jsonl`
- `gradlew`

## 3) Push to GitHub
Example commands:
```bash
git init
git add .
git commit -m "Initial Android dashboard app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

## 4) Run workflow
- Open the GitHub repository.
- Click **Actions**.
- Open **Build Android APK**.
- Click **Run workflow**.
- Select the `main` branch and start it.

## 5) Download APK
- Wait for the workflow to finish successfully.
- Open the completed workflow run.
- In **Artifacts**, download `algo-dashboard-debug-apk`.
- Extract the zip to get the `.apk` file.

## 6) Install on Android phone
- Send the APK to your phone.
- Allow install from unknown sources if Android asks.
- Install the APK.

## Optional: release APK by tag
You can extend the workflow so a pushed tag builds and publishes a release APK. Marketplace examples show common patterns for assembling release APKs and uploading them as artifacts or release assets.
