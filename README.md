
# Yes/No Quiz — One-Tap GitHub Build

This repo lets you build an Android **APK** using **GitHub Actions** (no Flutter on your laptop required).

## How to use

1. Create a new **GitHub repository** (Public or Private).
2. Download this ZIP and extract it.
3. Upload contents to your GitHub repo (or drag & drop in the web UI).
4. Go to **Actions** tab → enable workflows if asked.
5. Run **Build Flutter APK** via **Run workflow** (it uses `workflow_dispatch`).
6. After it finishes, open the run → **Artifacts** → download `yes-no-quiz-apk` → it contains `app-release.apk`.

> The workflow generates a fresh Flutter project on the runner, injects `lib/main.dart`, builds the release APK, and uploads it as an artifact.

## Customize Questions

Edit `lib/main.dart` → the `_questions` list in `_QuizPageState`. Commit & re-run the workflow to get an updated APK.

## Notes

- Requires no local Flutter installation.
- If you want a Play Store bundle instead, change the Build step to:  
  `flutter build appbundle --release`  
  and adjust the artifact path to:  
  `app/build/app/outputs/bundle/release/app-release.aab`
