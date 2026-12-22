# Build and Deployment

## Android beta release

- Release: v1.0.0-beta
- Build service: Expo EAS Build
- Distribution: GitHub Releases
- Build status: Completed

## Build command

    cd mobile
    npx eas-cli@latest build --platform android --profile production-apk

## Build evidence

https://expo.dev/accounts/phucnhan/projects/bdchub-dutylog/builds/7078e023-b1ca-47b2-a5c0-09bb32eba8ea

## Download

https://github.com/Big-Data-Club/BDCHub---DutyLog/releases/tag/v1.0.0-beta

## Backend deployment

Document the production environment, service dependencies,
deployment configuration and operational verification.

## Release verification

- [ ] Source commit matches the release
- [ ] APK downloads successfully
- [ ] APK installs on Android 13
- [ ] Backend is accessible
- [ ] Authentication instructions are available
- [ ] Core user flows work independently
