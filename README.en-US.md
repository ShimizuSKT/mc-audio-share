# MC Audio Share (Fabric 26.2 / 26.3, experimental Windows build)

**26.3 mainline:** Uses the original Simple Voice Chat without the bidirectional delay patch. Install Fabric Loader 0.19.5+, Fabric API 0.162.0+26.3+, and Simple Voice Chat 2.6.27+. Build with `./gradlew.bat -p versions/26.3 jar englishJar`. The 26.2 requirements below apply to the older build. Experimental delay code is preserved on the local `feature/bidirectional-delay` branch.

Press Backslash (\\) in-game to open the audio-sharing screen. Choose all system audio (excluding Minecraft) or a specific application, adjust the share volume, and start sharing. F8 toggles sharing of the last used source; before a source has been chosen, it defaults to all system audio except Minecraft. Both keys can be changed in Minecraft's Controls settings. Audio is mixed into Simple Voice Chat's microphone frames, so speaking and sharing can happen together. Closing the screen does not stop sharing.

This release supports Windows x64 only (Windows 10 build 20348 or later). It uses WASAPI Process Loopback and includes its native component inside the mod JAR. No separate helper process or server plugin is required. macOS support has not been implemented.

Install Minecraft 26.2, Fabric Loader 0.19.3 or later, Fabric API 0.156.0+26.2 or later, and a compatible Simple Voice Chat mod (API 2.6.20 or later). Simple Voice Chat must be connected to the server. This mod does not bypass push-to-talk, mute, or server rules; push-to-talk may require you to hold the talk key for the mixed audio to transmit.

The English and Chinese JARs have the same mod ID (`mc_audio_share`). Install **only one** of them. The English JAR uses English UI text regardless of the Minecraft language setting. Both use the newly supplied sharing and stopped-sharing icons, placed to the right of the unchanged Simple Voice Chat HUD icon. The sharing icon follows Simple Voice Chat's Show HUD Icons and Hide Icons settings, so there is no separate display switch.

This release was compiled and checked without launching Minecraft, as requested. Please report the results of your own in-game test.

The application picker shows only programs with visible top-level windows and groups processes that use the same executable into one option. It prefers the process tree containing visible windows (typically the main browser process and its children); separate independent instances of the same executable may require another approach.

