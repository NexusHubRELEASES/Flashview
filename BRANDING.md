# FlashView Branding & Rebrand Notes

This repo is a fork of [RustDesk](https://github.com/rustdesk/rustdesk)
rebranded as **FlashView**. This file documents what has been changed, what
has intentionally been left alone, and how to extend the rebrand further.

## What was changed

**User-facing display names** — every place the user sees an app name
("RustDesk") was replaced with "FlashView":

| File | Change |
| ---- | ------ |
| `flutter/android/app/src/main/AndroidManifest.xml` | `android:label` → `FlashView` (and `FlashView Input` for the accessibility service) |
| `flutter/android/app/src/main/res/values/strings.xml` | `app_name` and accessibility description |
| `flutter/ios/Runner/Info.plist` | `CFBundleDisplayName`, `CFBundleName` |
| `flutter/macos/Runner/Configs/AppInfo.xcconfig` | `PRODUCT_NAME` |
| `flutter/windows/runner/main.cpp` | Window title `app_name` |
| `flutter/windows/runner/Runner.rc` | `FileDescription`, `ProductName` |
| `flutter/lib/desktop/widgets/tabbar_widget.dart` | Tab bar title |
| `res/rustdesk.desktop`, `res/rustdesk-link.desktop` | Linux launcher `Name=` |
| `Cargo.toml` | `description` |
| `flutter/pubspec.yaml` | `description` |

**Theme colors** — switched the accent palette to a dark-blue-neon look:

| Token | Old | New |
| ----- | --- | --- |
| `MyTheme.accent`     | `#0071FF` | `#00C2FF` (neon) |
| `MyTheme.accent50`   | `#770071FF` | `#7700C2FF` |
| `MyTheme.accent80`   | `#AA0071FF` | `#AA00C2FF` |
| `MyTheme.button`     | `#2C8CFF` | `#00C2FF` |
| `MyTheme.idColor`    | `#00B6F0` | `#00E5FF` |
| `MyTheme.canvasColor`| `#212121` | `#0A1428` (deep navy) |

Edit these in `flutter/lib/common.dart` (search for `// FlashView brand palette`).

## What was intentionally left alone

Renaming any of the following would break the build pipeline. They remain as
the upstream identifiers and are not visible to end users.

| Identifier | Where | Why kept |
| ---------- | ----- | -------- |
| Cargo crate `rustdesk` | `Cargo.toml` `[package].name`, `default-run` | Build scripts, CI, packaging all reference this name. The compiled binary is `rustdesk(.exe)` on disk. End users see "FlashView" in the window/icon. |
| Android package `com.carriez.flutter_hbb` | `AndroidManifest.xml`, Kotlin source paths | Changing breaks signing, keystore mapping, and every Kotlin import. Safe to change only with a coordinated rename of the entire Kotlin tree + new keystore. |
| iOS bundle `com.carriez.flutterHbb` | `AppInfo.xcconfig` | Apple App Store requires a stable bundle ID. |
| `librustdesk.dll` / `librustdesk.so` | Linker output | The Flutter shells `dlopen`/`LoadLibrary` this exact filename. |
| Class names like `RustDeskMultiWindowManager` | Dart sources | Internal symbol — no UI impact. |
| URL scheme `rustdesk://` | Deep link handlers | Used for inter-process and link-handling. Changing requires updating handlers in 5+ files. |
| Translations in `src/lang/*.rs` | All non-English locales | 80+ files; English fallback applies. Edit `src/lang/en.rs` only if you want partial localization. |
| License attribution & SECURITY docs | `LICENCE`, `docs/SECURITY*.md` | AGPL-3.0 requires preserving notices. **Do not remove.** |

## Going further (optional rebrand work)

### 1. Replace the icon

You said you'd upload the logo later. Drop your icon into:

- `flutter/android/app/src/main/res/mipmap-*/ic_launcher.png` (5 sizes — see Android docs)
- `flutter/ios/Runner/Assets.xcassets/AppIcon.appiconset/` (full set per Apple specs)
- `flutter/macos/Runner/Assets.xcassets/AppIcon.appiconset/`
- `flutter/windows/runner/resources/app_icon.ico`
- `flutter/linux/main_icon.png` and `res/icon.png`
- `res/128x128.png`, `res/32x32.png`, `res/icon.icns`, `res/icon.ico`

Generate them all from one master 1024×1024 PNG using a free tool like
`flutter_launcher_icons` or [icon.kitchen](https://icon.kitchen).

### 2. Rename the binary (optional, advanced)

If you want the on-disk binary to be `flashview.exe` instead of `rustdesk.exe`:

1. `Cargo.toml` → change `name = "rustdesk"` and `default-run = "rustdesk"` to `flashview`
2. Rename library targets `librustdesk` → `libflashview`
3. Update **every** `librustdesk.dll/.so/.dylib` reference in:
   - `flutter/windows/runner/main.cpp`
   - `flutter/linux/main.cc`
   - `flutter/macos/Runner/MainFlutterWindow.swift`
   - `flutter/linux/CMakeLists.txt`
   - All build scripts in `flutter/build_*.sh`
4. Rename `res/rustdesk.desktop` → `res/flashview.desktop` and update `Exec=`
5. Update Windows MSI/NSIS installers in `res/msi/` and `res/setup.nsi`

This is a multi-hour, multi-file change. Recommended only if you're shipping
to enterprise where the on-disk name matters.

### 3. Self-host the rendezvous/relay servers

See `BUILD.md` → **Self-hosting**.

### 4. Change the URL scheme

Find/replace `rustdesk://` and `"rustdesk"` (URL scheme strings) in:

- `flutter/ios/Runner/Info.plist` (`CFBundleURLSchemes`)
- `flutter/android/app/src/main/AndroidManifest.xml` (`android:scheme`)
- macOS `Info.plist`
- Source code that constructs deep links

Pick a unique scheme like `flashview://`.

## License obligations

FlashView is distributed under AGPL-3.0 (inherited from RustDesk). When you
distribute the binary OR run it as a network service, you must:

1. Preserve the upstream copyright and license notices
2. Make your modified source available to recipients (this repo satisfies that)
3. Note that you are the publisher of *this fork* — link back to RustDesk

Read `LICENCE` and consult a lawyer if you intend to commercialize.
