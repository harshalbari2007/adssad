# APK build guide

Since this environment cannot compile Android apps directly, use one of these paths:

## Option 1: Android Studio
1. Open the project.
2. Let Gradle sync.
3. Build > Build APK(s).

## Option 2: GitHub Actions
1. Upload the project to a GitHub repository.
2. Open Actions tab.
3. Run `Build Android APK` workflow.
4. Download the APK artifact.
