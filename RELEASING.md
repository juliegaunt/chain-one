# Releasing Chain One

Every release is published on [GitHub Releases](https://github.com/juliegaunt/chain-one/releases) as an APK signed with the project's own key. F-Droid builds the same tag from source, checks that its build is byte-for-byte identical to that APK (a *reproducible build*), and then publishes the GitHub APK with its original signature. Both copies are therefore the same app, and either can update the other. If F-Droid's build doesn't match, F-Droid skips that version.

## Signing key (one-time setup)

The key is never committed. Put its details in `keystore.properties` in the project folder (Git ignores this file):

```
storeFile=/path/to/chain-one-release.jks
keyAlias=chain-one
storePassword=…
keyPassword=…
```

Without this file, `./gradlew assembleRelease` makes an unsigned APK. That's how F-Droid builds it before checking it against the signed one.

The signing certificate's SHA-256 fingerprint is
`ea5c32b25e8ada5f9061e4c60f23151dee223013ddd319b8900377c3a1382560`.
`apksigner verify --print-certs chain-one-X.Y.Z.apk` (from the Android SDK's `build-tools`) shows it.

## Each release

1. **Version.** In `app/build.gradle.kts`, raise `versionCode` by one and set `versionName` (for example `1.3.0`).
2. **Release notes.** Write `fastlane/metadata/android/en-US/changelogs/<versionCode>.txt`, 500 characters at most. F-Droid shows it as "What's new".
3. **Commit and tag.** Name the tag `v` + versionName, for example `v1.3.0`. F-Droid finds new versions by their tags.
4. **Build from a fresh clone of the tag**, not from your everyday project folder. Uncommitted changes or leftover files there would make the APK differ from F-Droid's build:

   ```bash
   git clone --branch v1.3.0 /path/to/chain-one /tmp/chain-one-1.3.0
   cd /tmp/chain-one-1.3.0
   cp /path/to/chain-one/keystore.properties /path/to/chain-one/local.properties .
   JAVA_HOME=/path/to/android-studio/jbr ./gradlew assembleRelease
   ```

   The APK is `app/build/outputs/apk/release/app-release.apk`. Gradle must run on Java 25 (Android Studio's bundled JBR is Java 25), because F-Droid builds with Java 25 too.
5. **Test** the APK on a phone. It installs over the previous version and keeps the library.
6. **Push** the commit and the tag.
7. **Publish on GitHub.** Create a release for the tag and attach the APK named exactly `chain-one-X.Y.Z.apk` (for example `chain-one-1.3.0.apk`). F-Droid downloads it from that address to compare.

## What F-Droid does next

F-Droid's recipe for the app is [`metadata/io.github.juliegaunt.chainone.yml`](https://gitlab.com/fdroid/fdroiddata/-/blob/master/metadata/io.github.juliegaunt.chainone.yml) in the fdroiddata repository. Its bot notices the new tag, adds the version to the recipe, builds it, compares it with the GitHub APK and, if they match, publishes it. This usually takes a few days. Nothing needs to be done by hand.

For the builds to keep matching:

- **Keep `dependenciesInfo` turned off** in `app/build.gradle.kts`. F-Droid rejects APKs that carry Google's dependency block.
- **Stay on Java 25.** The recipe installs Debian's OpenJDK 25 before building. If `gradle/gradle-daemon-jvm.properties` ever moves to another Java version, the recipe's `sudo` lines must change too, through a merge request to fdroiddata.
- **Don't add anything to the build that changes from one build to the next**, such as the date, time or computer name.

If a version doesn't match, F-Droid skips it. The build log on F-Droid's [monitor](https://monitor.f-droid.org/builds) shows what differed. Fix the cause and release a new version.
