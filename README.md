# Hola Nhân Viên – iOS

This repository packages the existing Hola employee web app as an iOS app with Capacitor.

## Required source file

Place the supplied standalone HTML file at:

`www/index.html`

The repository already includes the Capacitor configuration, manifest, and GitHub Actions workflow.

## Build

1. Upload `nhanvien(2).html` into the repository folder `www` and name it `index.html`.
2. Open the **Actions** tab.
3. Select **Build Hola iOS IPA** and choose **Run workflow** (or let the upload commit trigger it).
4. When the run succeeds, open it and download the artifact named **Hola-iOS-unsigned-IPA**.

## Important

- The generated IPA is **unsigned**. Installing it on a real iPhone requires signing with an Apple Developer certificate/provisioning profile or a sideloading tool/account.
- The web app uses Firebase and external web libraries, so an internet connection is required for those services.
- The existing RawBT Bluetooth printing implementation is Android-only. On iPhone, use the app's existing remote print-station mode to send jobs to the counter/POS device.
