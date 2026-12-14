# Zipository GitHub (Web + Android APK)

All-in-one, zero-backend mobile suite to push ZIP archives to GitHub in a single atomic commit—featuring Smart Diff sync, Public/Private repo creation, Pre-flight validation, live CI/CD monitoring, Auto-Pruning, and 4 languages (FA, EN, ZH, ES).

## Automatic Android APK Build (GitHub Actions)
1. Upload all files in this archive to the **root** of your GitHub repository.
   *(Note: Ensure `.github/workflows/build-apk.yml` is uploaded. If uploading via PAT, enable the `workflow` scope.)*
2. Go to the **Actions** tab in your GitHub repository.
3. The **Build Android APK** workflow will run automatically on push (or click **Run workflow** manually).
4. Once finished (green checkmark), open the workflow run and download **`Zipository-GitHub-APK`** under **Artifacts**.
5. Extract the downloaded artifact and install `app-debug.apk` on your Android phone.
