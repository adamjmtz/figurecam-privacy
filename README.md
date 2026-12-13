# Privacy Policy for FigureCam

**Effective Date:** December 11, 2026

**FigureCam** (`com.figurecam.app`) is an on-device manual camera, spatial measurement, annotation, and multi-panel figure creation application for Android. Your privacy is fundamental: **FigureCam processes your media locally on your device and does not collect, transmit, sell, or store your photos, videos, audio, location, or personal data on external developer servers.**

## 1. Permissions & On-Device Data Processing

- **Camera (`android.permission.CAMERA`):** Used exclusively on-device to render the live camera viewfinder, capture still photos (JPEG and RAW DNG), record video/time-lapse sequences, and optionally scan QR codes in-frame for local file naming when QR Auto-Prefix is enabled.
- **Microphone (`android.permission.RECORD_AUDIO`):** Optional. Used solely on-device to record an audio track into standard MP4 video recordings when *Record Microphone Audio* is enabled in Settings.
- **Location (`ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`):** Optional and **disabled by default**. When explicitly enabled by the user, GPS coordinates are embedded locally into the captured photo's EXIF header or video metadata on your device. Location coordinates are never sent to developer servers.
- **Zero Broad Media Permissions (Android System Photo Picker & SAF):** FigureCam does not request broad device gallery permissions (`READ_MEDIA_IMAGES` or `READ_MEDIA_VIDEO`). It accesses only files captured by FigureCam itself (`DCIM/FigureCam`), folders you explicitly choose via Android's Storage Access Framework, and external photos you explicitly pick via Android's built-in System Photo Picker.

## 2. Purchases & Third-Party Libraries

- **Google Play Billing:** Optional one-time purchases (*FigureCam Pro*, product ID `figurecam_pro_unlock`) are processed securely by Google Play. FigureCam never receives or stores your credit card or payment details.
- **On-Device SDKs:** FigureCam uses standard Google AndroidX Jetpack libraries, Google Play Services Location (solely when GPS tagging is enabled by the user), and bundled on-device Google ML Kit Barcode Scanning (which processes QR codes locally in device memory). FigureCam contains no advertising SDKs, third-party analytics trackers, or cloud user accounts.

## 3. Data Retention & User Control

All captured photos, videos, CSV measurement files, and saved camera profiles remain stored locally on your device (`DCIM/FigureCam`, `Documents/FigureCam`, your chosen custom folder, and app-private preferences). You may delete your media or clear app storage at any time through FigureCam or Android System Settings.

## 4. Contact

For questions regarding this Privacy Policy, please contact the developer via the support email listed on the FigureCam Google Play Store page, FigureCam.app@gmail.com.
