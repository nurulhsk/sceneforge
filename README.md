# SceneForge — native Android source prototype (0.1.0)

A clean-room procedural motion-graphics editor. This is not a port of an earlier web editor. It uses native Android Canvas and Kotlin, not a WebView, downloaded footage, or a remote image generator.

## Run on Android

1. Install Android Studio, Android SDK Platform 35, and JDK 17 (Android Studio's embedded compatible JDK is fine).
2. Extract this archive and open the `SceneForge` directory containing `settings.gradle.kts`.
3. Use Gradle 8.9 (the specified Android Gradle Plugin is 8.7.3, Kotlin plugin 2.0.21). The Gradle wrapper binary is intentionally not bundled because this environment has neither Gradle nor access to download it. If Android Studio needs a wrapper, install Gradle 8.9 locally, then run `gradle wrapper --gradle-version 8.9` from the project root, or configure Studio to use a local Gradle 8.9 distribution.
4. Sync Gradle, select a physical Android 10+ device or emulator, then press Run. To create a debug APK, use Build > Build APK(s), or `./gradlew :app:assembleDebug` (Windows: `gradlew.bat :app:assembleDebug`). Output: `app/build/outputs/apk/debug/app-debug.apk`.

The first Gradle sync requires internet access to retrieve Android and Kotlin build dependencies. The running app itself does not require a network connection or API key.

## First-use workflow

- The editor opens with an Orbital Atlas scene. Tap **+ Scene** to browse ten live-rendered thumbnail presets; use **Replace** to change the current scene.
- Tap a layer's name or its timeline row to select it. Drag directly inside the preview to move the selected layer. Use the inspector for exact transformations, opacity, applicable procedural detail and animation speed. Toggle a layer's visibility or change its stack order.
- Tap or scrub the timeline to choose a time. Enable **Keyframe mode**, change a property, then scrub to a different time and change it again. The diamond button inserts a key at the playhead; × removes a key. Select smooth, linear, or hold easing. The property values are time-addressable and frame-snapped for new keys.
- Set layer in/out points from the inspector. Add a text or shape layer. Edit headline/caption/text and accent tint. Use **Edit scene data** for the sample climate index or percentage; the chart and population visuals share their scene-level data.
- Reorder scenes, set durations (2–60 seconds), or play the film end to end. The current draft is saved locally as JSON. Undo and redo are session-only, up to 60 edits.
- **Export** attempts to create a silent 720 × 1280 H.264 MP4 at 30 fps and saves it under Movies/SceneForge. The file can be shared through Android's share sheet. The export is cancellable. Actual encoder compatibility and speed must be checked on a device.

## Original scene systems

| Preset | Procedural geometry and motion |
|---|---|
| Orbital Atlas | Moving bodies, orbit paths, telemetry and star field |
| Climate Signal | Animated seven-value chart and synchronized trend line |
| The Energy Grid | Four-stage illustrated flow diagram and travelling energy pulses |
| Inside a Cell | Membrane, nucleus, organelles, and moving particles |
| Cities in Motion | Isometric terrain, rising extruded buildings and traffic dots |
| Into the Deep | Water depth bands, labels, moving fish and suspended particles |
| Connected World | Graph layout, nodes and travelling packets |
| Under Our Feet | Layered geological cross-section and moving fault indicator |
| Wind to Power | Animated airflow, turbine tower and rotating blades |
| One Hundred Lives | 100-person pictogram and synchronized percentage counter |

The diagrams are stylized conceptual visuals, not a scientifically accurate simulation engine. Chart values and percentage are illustrative until a user replaces them and adds a real source. Some fixed text and details are drawn within procedural layer groups, rather than individually selectable shapes.

## Architecture

```
core/Scene.kt          Immutable project / scene / layer / property tracks; timing, undo history
core/Presets.kt        Independent scene definitions, IDs, palettes and shared numeric data
core/ProjectStore.kt   JSON persistence for a single current draft
render/SceneRenderer.kt Deterministic time-based native Canvas rendering
ui/MainActivity.kt     Native editor, live thumbnail library, inspector, preview and timeline
export/VideoExporter.kt Independent bitmap rendering + YUV conversion + Android MediaCodec/MediaMuxer
```

Preview and export call the same renderer, so frames can be evaluated at arbitrary times rather than accumulated from a simulation. Rendering and editing are separated; UI gestures update immutable scene data. Export uses its own renderer on a background thread. There are no external asset packs or footage files.

## Verification actually performed

- Compiled and ran the platform-independent Kotlin core tests (keyframe interpolation, hold, replacement, removal, distinct presets, unique layer IDs, timeline boundaries, resizing, ordering, undo and redo).
- Compiled the production scene renderer against the included desktop-only Java2D graphics adapter. Rendered all 10 presets at multiple timestamps; verified each has a distinct image and changes over time. The supplied preview sheet comes from these actual scene-renderer frames. Font metrics, gradient interpolation and layer compositing can differ on Android.
- No Android SDK, Android Gradle installation, emulator or connected device was available in the build environment. Network download of the SDK was unavailable. The Android UI, persistence and video export have NOT been compiled or run against Android APIs, and no APK has been produced. Treat this as source prototype, not a tested release.

## Current deliberate limitations

- Only 9:16 portrait, silent 720p export; no audio, text-to-speech, imported footage or captions automation.
- Two basic manually addable overlay kinds (text, shape); no arbitrary vector path editor, masks, blend modes or individual object selection inside procedural groups.
- 10 distinct renderer systems, not thousands of presets. Some share editorial styling but do not reuse the same scene geometry.
- One persistent draft (not a multi-project gallery), no cross-scene transitions except cuts, no Play Store billing, no script-to-video AI.
- Software bitmap/YUV conversion is CPU-intensive. Some device encoders may reject flexible YUV input or require different alignment. An EGL/Surface input path and instrumented export tests are appropriate before production.
- Android layout and gesture behavior require emulator and real-device QA; no claim of professional-app parity is made.

## Run desktop tests (optional)

Requires Kotlin compiler and Java. From the project root:

```
kotlinc app/src/main/java/com/sceneforge/studio/core/Scene.kt app/src/main/java/com/sceneforge/studio/core/Presets.kt tests/CoreTest.kt -include-runtime -d core-test.jar
java -jar core-test.jar
kotlinc app/src/main/java/com/sceneforge/studio/core/Scene.kt app/src/main/java/com/sceneforge/studio/core/Presets.kt app/src/main/java/com/sceneforge/studio/render/SceneRenderer.kt tests/desktop/android/graphics/Graphics.kt tests/desktop/RenderTest.kt -include-runtime -d render-test.jar
java -Djava.awt.headless=true -jar render-test.jar render-output
```

The desktop adapter is used only in the above test command; it is not packaged in the Android app.
