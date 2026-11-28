<p align="center">
  <img src="docs/logo.png" width="140" height="140" alt="WiscMobile logo">
</p>

<h1 align="center">WiscMobile</h1>

<p align="center">
  <b>An Android launcher of WiscLauncher on PC for Minecraft: Java Edition</b>
</p>

**WiscMobile** is an **Android** launcher of **WiscLauncher** on pc for **Minecraft: Java Edition**, built on the
now-archived **HyperLauncher** engine.

It runs the real desktop Java Edition of Minecraft on Android (arm64 / arm32 / x86 /
x86_64) using a bundled OpenJDK runtime, a GLFW-based windowing layer and mobile
OpenGL translation.

---

## Screenshots

<p align="center">
  <img src="docs/screenshots/home.png" width="49%" alt="WiscMobile home screen">
  <img src="docs/screenshots/edit-instance.png" width="49%" alt="WiscMobile edit instance screen">
</p>

<p align="center">
  <img src="docs/screenshots/settings.png" width="49%" alt="WiscMobile settings screen">
</p>

---

## Built on HyperLauncher

This project is a modified copy of [HyperLauncher](https://github.com/ashmeet-op/HyperLauncher)
(archived), which is itself a fork of [MojoLauncher](https://github.com/MojoLauncher/MojoLauncher),
which is based on [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher).

All credit for the launcher engine goes to those projects and their contributors.
WiscMobile is the UI/branding layer plus a small set of fixes on top of that engine.

### HyperLauncher files used

The WiscMobile app is a direct derivative of the HyperLauncher Android client. The following
HyperLauncher parts are used verbatim or with modifications:

| Path | Origin / purpose |
| --- | --- |
| `app_pojavlauncher/` | HyperLauncher's Android app module: activities, Compose UI, instance manager, version downloader, authentication, settings, game launcher |
| `app_pojavlauncher/src/main/jni/` | Native JRE launcher, AWT bridge, LWJGL `dlopen` hooks, linker/exit hooks, Vulkan loader |
| `app_pojavlauncher/src/main/assets/substitutions.json` | LWJGL / JInput substitution table used to map desktop natives to Android |
| `app_pojavlauncher/src/main/assets/components/` | authlib-injector, Caciocavallo, security patches |
| `app_pojavlauncher/libs/` | Renderer / audio / shader binaries: MobileGlues, Mesa, shaderc, SPIR-V Cross, Krypton |
| `dnbglfw/` | HyperLauncher's GLFW module (upstream submodule: [MojoLauncher/glfw](https://github.com/MojoLauncher/glfw)) |
| `forge_installer/` | Forge installer helper |
| `scripts/` | Build / patching helper scripts |

Original copyright headers are kept in the source files. See [`LICENSE`](LICENSE).

### What WiscMobile changes

- WiscMobile branding: name, theme, colours, logo and adaptive icon.
- Removed the Discord tile and Discord button from the launcher UI.
- Fixed a crash (`NullPointerException` in `dispatchDetachedFromWindow`) when the game
  surface is detached; the surface is now released safely.
- Disabled the upstream update checker and removed the "Launcher Updates" settings group.
- General UI cleanup carried over from the WiscMobile shell work.

---

## Supported Minecraft versions

WiscMobile ships the **GLFW + LWJGL 3.4.1** engine path, so it supports:

- Minecraft **26.2** and **26.1.x** (Java 25)
- Minecraft **1.21.x** and older (Java 21 / 17 / 8 depending on the version)
- Fabric, Forge, NeoForge and Quilt, plus OptiFine-style mods

Minecraft **26.3 is not supported**: it replaced GLFW with SDL3 and moved to LWJGL
3.4.3, which requires a different windowing backend and native SDL3 libraries that are
not part of this engine build.

---

## Building

Requirements:

- JDK 17
- Android SDK with `compileSdk 35`
- Android NDK `29.0.14206865`
- CMake (installed through the SDK)

```bash
git submodule update --init --recursive
./gradlew :hyperX_launcher:assembleFullDebug
```

The APK is written to `app_pojavlauncher/build/outputs/apk/full/debug/`.

### Signing

Debug builds use the standard Android debug keystore by default. To sign with your own
key, either place it at `app_pojavlauncher/wisc-release.jks` or point the `WISC_KEYSTORE`
environment variable at it, and set `WISC_KEYSTORE_PASSWORD`, `WISC_KEY_ALIAS` and
`WISC_KEY_PASSWORD`. Keystores are **not** committed to this repository.

### Package ID

The application ID is inherited from HyperLauncher
(`net.ashmeet.hyperlauncher`, with a `.debug` suffix for debug builds) so that the
prebuilt native libraries and resources keep matching. If you fork this project for
distribution, change `applicationId` in `app_pojavlauncher/build.gradle` and rebuild.

---

## License

WiscMobile is distributed under the **GNU Lesser General Public License v3.0** — see
[`LICENSE`](LICENSE). This is the same license as the upstream projects. If you
redistribute a modified version, keep the license and the original copyright notices.

## Credits

- [HyperLauncher](https://github.com/ashmeet-op/HyperLauncher) — the engine this project is built on
- [MojoLauncher](https://github.com/MojoLauncher/MojoLauncher) — HyperLauncher's upstream
- [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher) — the original Android Java Edition launcher
- [LWJGL](https://www.lwjgl.org/), [GLFW](https://www.glfw.org/), [MobileGlues](https://github.com/MobileGL-Dev/MobileGlues),
  [Mesa](https://www.mesa3d.org/), [Caciocavallo](https://github.com/caciocavallosilano/caciocavallo)
  and the other third-party components listed in `app_pojavlauncher/libs/` and the asset folders.
