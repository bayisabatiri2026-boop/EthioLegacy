ETHIOLEGACY TWO-ACCESS STARTER PACKAGE

GOAL
- Keep the current website exactly as it is.
- Build the Android APK from the separate apk/ folder.

IMPORTANT
- apk/index.html is only a placeholder entry point. It is NOT the previous APK design.
- Replace apk/index.html and add its required supporting assets/scripts with the previous APK's source before releasing/testing the real app.
- This package is a starter scaffold and has not been built or tested against your repository/device.
- Do not delete your existing Android folder without backing it up; it may contain custom native changes.

FILES
- apk/index.html: separate Android web entry
- capacitor.config.json: points Capacitor to apk/ (not root website)
- package.json: Capacitor dependencies
- .github/workflows/build-apk.yml: builds debug APK from apk/ directory

WORKFLOW
1. Back up the GitHub repository.
2. Add these files at the repository root (merge; do not replace your website index.html).
3. Put the previous APK source inside apk/ and preserve any needed assets.
4. GitHub > Actions > Build EthioLegacy Android APK (Separate from Website) > Run workflow.
5. Download the artifact only after the workflow completes successfully.

Permission declarations alone do not implement runtime prompts, push notifications, or call/media features. Those require correct native plugins and app code.
