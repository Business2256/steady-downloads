# Steady Android downloads

Public Android APK downloads for Steady. The application source remains in the separate `steady` repository.

## Latest release: v0.1.24+25 (Release-signed, split-ABI)

- **[Steady Android 0.1.24 APK — arm64-v8a (recommended, 24.6 MB)](https://github.com/Business2256/steady-downloads/raw/refs/heads/main/Steady-Android-v0.1.24-arm64-v8a.apk)** — for modern Android phones
- [Steady Android 0.1.24 APK — armeabi-v7a (22.3 MB)](https://github.com/Business2256/steady-downloads/raw/refs/heads/main/Steady-Android-v0.1.24-armeabi-v7a.apk) — for older 32-bit Android phones
- [Steady Android 0.1.24 APK — x86_64 (26.2 MB)](https://github.com/Business2256/steady-downloads/raw/refs/heads/main/Steady-Android-v0.1.24-x86_64.apk) — for emulators / x86_64 devices
- [Previous build: Steady Android 0.1.17](https://github.com/Business2256/steady-downloads/raw/refs/heads/main/Steady-Android-v0.1.17.apk)
- [Project page](https://business2256.github.io/steady/)
- [Privacy overview](https://business2256.github.io/steady/privacy.html)

This release adds the **Needs vs wants** sorter (with therapist list and Visit PDF section), English & Arabic RTL layout, a 4-step skippable tour, rotating gentle reminders for hard days, passphrase-encrypted backup & restore, Android 12+ backup exclusion rules, and split-ABI packaging.

### Signing & verification

Starting with `v0.1.24`, APKs are signed with a private release certificate (APK Signature Scheme v2) instead of the shared Android debug certificate, removing the primary cause of false-positive scanner warnings.

- **Signer DN:** `CN=Steady App, OU=Mobile, O=Business2256, L=Cairo, ST=Cairo, C=EG`
- **Certificate SHA-256:** `46228072C3384EDC14C611D6E9AC47956021F9F04F0390A8E9A019539A63EA32`
- **Upgrading from v0.1.17:** Because `v0.1.17` was signed with the old debug key, Android will require a one-time uninstall of `v0.1.17` before installing `v0.1.24` (export a backup first if you have entries to keep).

### APK SHA-256 checksums

- `Steady-Android-v0.1.24-arm64-v8a.apk`: `B5C27ABD63B7277695ADA2F656F6F9421AAD505E9D7B334AE08BF52F0C95D390`
- `Steady-Android-v0.1.24-armeabi-v7a.apk`: `F7F498D718B5DE95AB9A18022E73C5076A05B7ABFE3034D108022A40FFF34FE9`
- `Steady-Android-v0.1.24-x86_64.apk`: `41859C2FD4201EA8C2384524A6E5E687EE5A94A1985DD8D42D2EC8B93345CFDC`
