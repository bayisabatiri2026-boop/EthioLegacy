ETHIOLEGACY — TWO-SITE DEPLOYMENT PACKAGE

PACKAGE STRUCTURE
- index.html, logo.png: public landing website for www.ethiolegacy.com
- web/: full browser app for web.ethiolegacy.com

IMPORTANT
1. This package uses the supplied current index.html as web/index.html. The app itself has no added landing-page buttons.
2. Keep your existing Android APK project/build separate. This package does not replace Android native files, permissions, plugins, or APK configuration.
3. Both web and Android app use the Firebase configuration already present in the supplied HTML. Ensure Firebase Authentication authorized domains include web.ethiolegacy.com and any other domain you use. Review Firestore and Storage security rules before public launch.
4. The APK download button points to the GitHub Releases latest page. Publish an APK release there before sharing that button.

HOSTING / DOMAINS
- Deploy the CONTENTS of this package's root folder to the hosting site assigned to www.ethiolegacy.com.
- Deploy the CONTENTS of the web/ folder to a separate hosting site assigned to web.ethiolegacy.com.
- Configure DNS records at your domain provider to match the two hosting providers' instructions. Do not point both subdomains to the same site unless your host is configured to route them separately.
- Enable HTTPS for both domains. Service workers and many browser permissions require HTTPS.

BEFORE LAUNCH
- Add web.ethiolegacy.com to Firebase Authentication > Settings > Authorized domains.
- Verify Firestore and Storage rules, email/phone sign-in methods, and any required redirect settings.
- Test registration, login, invitation flow, chat, file/photo upload, voice/video calls, and mobile browser behavior using real accounts and devices.
- Confirm that the latest GitHub Release contains the intended APK.

LIMITATIONS / TEST STATUS
This is a static packaging step only. DNS, hosting, Firebase access, authentication, chat, calls, notifications, media upload, offline behavior, and APK installation have not been tested from this package. The service worker provides a basic app-shell cache, not guaranteed full offline operation.
