# Build an installable APK using GitHub

1. Extract this ZIP. Create a new private repository at https://github.com/new.
2. Upload all extracted files and folders to its root, including the hidden `.github` directory (use Git or GitHub Desktop if the browser omits hidden directories). The root must contain `app`, `settings.gradle.kts`, and `.github/workflows/build-apk.yml`.
3. Commit to main. Open Actions, select Build SceneForge APK, and run the workflow if it has not already started.
4. After a successful build, open its run and download the SceneForge-APK artifact. Extract SceneForge-debug.apk from the downloaded artifact ZIP.
5. Transfer it to an Android 10 or later device and install; Android may require permission to install apps from that source.

This is a debug APK, not a Play Store release. The build workflow has not been executed here because the Android SDK, Gradle and network access are unavailable. A successful build and device testing are not guaranteed.
