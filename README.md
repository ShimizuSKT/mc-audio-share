# MC Audio Share

**26.3 mainline:** Uses the original Simple Voice Chat. Install Fabric Loader 0.19.5+, Fabric API 0.162.0+26.3+, and Simple Voice Chat 2.6.27+; build with `./gradlew.bat -p versions/26.3 jar englishJar`. The bidirectional delay experiment is preserved on the local `feature/bidirectional-delay` branch.

A Windows x64 client-side Fabric mod for Minecraft 26.2 and 26.3. It captures all system audio (excluding Minecraft) or audio from a selected application and mixes it into [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) alongside the microphone. No separate helper program or server plugin is needed.

**Status:** experimental. The packages are compiled and inspected, but not tested in-game. Windows 10 build 20348 or newer is required; macOS is not supported yet.

[English guide](README.en-US.md) · [中文说明](README.zh-CN.md)

## Installation

For Minecraft 26.3, install Fabric Loader 0.19.5+, Fabric API 0.162.0+26.3+, and the original Simple Voice Chat mod with API 2.6.27+. The 26.2 build remains under `versions/26.2`. Put **one** MC Audio Share JAR in the client `mods` folder: Chinese or English (`-en`). They share the same mod ID and cannot be installed together. Press **Backslash (\\)** to open the sharing screen or **F8** to start/stop sharing the last used source. Both keys can be changed in Minecraft's Controls settings.

The English JAR uses English UI text even when Minecraft is set to another language. Both JARs include the same icons and native Windows audio-capture component.

## Build

The project targets Java 25 and uses the Gradle wrapper. The native Windows x64 DLL is checked in so ordinary Java builds do not require a C++ compiler.

```powershell
./gradlew.bat -p versions/26.3 jar englishJar
```

The `jar` output is the Chinese package. `englishJar` repackages it with English-only text and keybinding resources. The files are produced under `versions/26.3/build/libs/`.

Native bridge source: [`native/windows/loopback.cpp`](native/windows/loopback.cpp). It uses the Windows WASAPI Process Loopback API.

## Limitations

- Audio is transmitted only while Simple Voice Chat is connected and its push-to-talk, mute, and server rules allow it.
- The application list shows programs with visible top-level windows, groups them by executable path, and selects the most visible process tree as the capture target. Separate independent instances of the same executable may not all be captured.
- All-system-audio mode intentionally excludes Minecraft to avoid game-audio feedback.
- The HUD sharing icon is placed to the right of the existing Simple Voice Chat icon without moving that icon. It follows Simple Voice Chat's **Show HUD Icons** and **Hide Icons** settings; there is no separate display toggle.
- This is an experimental Windows-only release; please report results from real game testing.

Licensed under MIT; see [LICENSE](LICENSE).

Vibe coding content included.

