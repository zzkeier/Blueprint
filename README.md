# Material Flat Icons

A flat Material Design icon pack for Android, built on the [Blueprint](https://github.com/jahirfiquitiva/Blueprint) dashboard by Jahir Fiquitiva.

- **App name:** Material Flat Icons
- **Package / application ID:** `com.materialflat.icons`
- **Version:** 1.0.0 (1)
- **Icons:** 51 apps (third-party and launcher-visible system apps), 192×192 RGBA, flat solid colors with a soft downward shadow
- **Supported screens:** 51 resolved launcher components listed in `appfilter.xml`

## Repository layout

| Path | Purpose |
| --- | --- |
| `app/src/main/res/drawable-nodpi/ic_*.png` | The 51 icon-pack icons (192×192 PNG) |
| `app/src/main/res/xml/appfilter.xml` | ComponentInfo → drawable mapping used in the APK |
| `app/src/main/assets/appfilter.xml` | Same mapping, read by third-party launchers |
| `app/src/main/res/xml/drawable.xml` + `assets/drawable.xml` | Drawable list (res and assets copies are identical) |
| `app/src/main/res/values/icon_pack.xml` | Preview grid and "all" category used by the Blueprint dashboard |
| `app/src/main/res/xml/appmap.xml` | Activity-class → drawable map for legacy request output |
| `buildSrc/src/main/java/MyApp.kt` | App ID and version |
| `app/src/main/res/values/strings.xml` | Launcher app label |
| `app/src/main/res/values/blueprint_setup.xml` | Owner e-mail, request title and Blueprint options |
| `app/src/main/kotlin/com/materialflat/icons/` | Blueprint host activity / application classes |
| `.github/workflows/build.yml` | GitHub Actions workflow that builds and uploads the APK |

## Build with GitHub Actions

1. Create an empty GitHub repository and push this repository's branch to it.
2. Open **Actions → Build APK**. The workflow runs automatically on every push and can also be started manually with **Run workflow**.
3. When the run finishes, download the artifact **`material-flat-icons-debug-apk`**.
4. Install the APK from the artifact (debug-signed with the standard Android debug key).

The workflow builds `assembleDebug` so the downloaded APK is directly installable. If Play Store/release signing is needed later, add a keystore/signing config and switch the Gradle task to `assembleRelease`.

## Local build

Requirements: JDK 17 and an Android SDK with API 37 / build-tools 37.0.0.

```bash
./gradlew clean assembleDebug
```

The APK is written to:

```text
app/build/outputs/apk/debug/com.materialflat.icons-v1.0.0-debug.apk
```

## Customising

- App name: `app/src/main/res/values/strings.xml`
- Package / version: `buildSrc/src/main/java/MyApp.kt` (keep the Kotlin package under `app/src/main/kotlin/` in sync)
- Icons: replace PNGs under `app/src/main/res/drawable-nodpi/`, then update `appfilter.xml`, `drawable.xml` (both `res/xml` and `assets`) and `app/src/main/res/values/icon_pack.xml`
- Launcher icon: adaptive foreground `drawable-nodpi/ic_launcher_foreground_mfi.png`, background color `ic_launcher_background_mfi` in `values/colors.xml`, plus the `mipmap-*` PNGs

## Credits and license

- Dashboard: **Blueprint** by Jahir Fiquitiva — <https://github.com/jahirfiquitiva/Blueprint>
- Icon artwork: **Material Flat Icons**
- The Blueprint template is distributed under **CC BY-SA 4.0**; see [`LICENSE.md`](LICENSE.md).
