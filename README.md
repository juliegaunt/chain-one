<img src="design/chain-one-logo.svg" alt="Chain One logo" width="96">

# Chain One

A personal crochet pattern library for Android, with a built-in row counter.

- **Offline.** Patterns, photos and PDFs live on your phone. The internet is used only when you import a pattern from a web page.
- **No ads, no accounts, no analytics, no cloud.** Android's automatic cloud backup is turned off for this app. Your library leaves the phone only when you export a backup yourself.
- **Free and open source** under the [GNU General Public License, version 3](LICENSE) or later.

## Features

- Library (grid or list) with cover photos and favorites
- Add and edit patterns by hand
- Import from a web page (paste a link or share from the browser), with an offline copy of the page
- Search, tags, status filters
- Categories: the library in foldable sections, sorted by the words in each title
- Row/stitch counters inside each pattern (repeat counters, undo, volume-button counting)
- The instructions highlight the row the counter is on (tap a row to jump there)
- Import and view PDFs, with a movable row marker
- Backup and restore to a single zip file

## Building

### What you need

- [Android Studio](https://developer.android.com/studio), current stable version. It includes the Android SDK and a Java runtime (JDK 25).
- An Android phone running Android 8.0 or newer, or the emulator that comes with Android Studio.

### In Android Studio

1. **File → Open** and choose the `chain-one` folder.
2. Wait for the "Gradle sync" bar at the bottom to finish. The first sync downloads Gradle and the libraries, which takes a few minutes.
3. Choose a device in the toolbar dropdown and press the green **Run ▶** button.

### From the command line

Android Studio creates `local.properties` with your SDK path. If you build without ever opening Android Studio, create it yourself:

```
sdk.dir=/home/<you>/Android/Sdk
```

Then run:

```bash
./gradlew assembleDebug        # build the app → app/build/outputs/apk/debug/app-debug.apk
./gradlew test                 # run the unit tests
./gradlew installDebug         # install on a connected phone
```

Gradle runs on JDK 25 (set in `gradle/gradle-daemon-jvm.properties`; Gradle downloads one if none is installed). The JDK bundled with Android Studio works:

```bash
export JAVA_HOME=/path/to/android-studio/jbr
```

### Making a signed release

Release builds are shrunk with R8 and signed with a private key that is never committed. Put its details in `keystore.properties` in the project folder (Git ignores this file):

```
storeFile=/path/to/chain-one-release.jks
keyAlias=chain-one
storePassword=…
keyPassword=…
```

Then run `./gradlew assembleRelease`; the signed APK is `app/build/outputs/apk/release/app-release.apk`. Without `keystore.properties` the release build is unsigned. Raise `versionCode` (and set `versionName`) in `app/build.gradle.kts` for every release.

Debug builds install as a separate app, **Chain One (debug)**, so testing never touches the real one.

### Store listing

The app's description, icon, screenshots and release notes for app stores such as F-Droid are in `fastlane/metadata/android/en-US/`. For each release, add `changelogs/<versionCode>.txt` (500 characters at most) saying what changed.

## Running on your phone

1. On the phone, open **Settings → About phone** and tap **Build number** seven times. This turns on Developer options.
2. Go to **Settings → System → Developer options** and turn on **USB debugging**. The menu location varies by phone; search Settings for "Developer options" if you can't find it.
3. Connect the phone with a USB cable and accept the "Allow USB debugging?" prompt.
4. In Android Studio, choose the phone in the device dropdown and press **Run ▶**.

**Wireless:** on Android 11+, turn on **Wireless debugging** in Developer options, then in Android Studio use **Device Manager → Pair devices using Wi-Fi**.

## Importing from a website

Tap **Add pattern → From a website** and paste a link, or in your phone's browser tap **Share → Chain One**. Chain One downloads the page, fills in what it can find (title, designer, hook size, yarn weight, materials, instructions, cover photo) and shows it to you to check before anything is saved. It also keeps a cleaned-up copy of the page, with its photos, on the pattern's **Web page** tab, so the original wording stays on your phone even if the website changes or disappears.

The saved copy leaves out menus, comments, sharing buttons and ads, and hides the page's own "buy the PDF" and "pin it" graphics too. If something else gets in the way, press and hold a picture on the **Web page** tab and choose **Hide**. Nothing is deleted: **⋮ → Show hidden pictures** brings everything back.

Some pages don't contain the pattern itself: video-only tutorials, directory sites that link to the designer's blog, and Ravelry listings for paid or off-site patterns. Chain One then says it couldn't find the instructions, and you still get the page copy.

**Trying the share button on the emulator:** open Chrome on the emulator, go to a pattern page, tap **⋮ → Share…** and choose **Chain One**. The first time, Chain One may be under **More** in the share sheet.

## Categories

Tap **⋮ → Categories** to divide the library into sections such as Hats, Bags and Blankets. Each pattern goes into the category for the **main item in its title**: the item named first, before words like *with*, *and* or *bonus*, so "Daisy Cardigan Bonus Beanie" is a cardigan and "Bunny Ears Hat" is a hat. Chain One knows common words for many items, so a Hats category also takes "Cozy Cap" and "Slouchy Beanie" (but not "Chat Bag"). You can give a category **extra words** of your own too. Patterns whose main item has no category go under **Other**, and new imports sort themselves.

Chain One also suggests categories from words several of your titles share. On a pattern's edit screen you can put it in a category yourself, whatever its title says. In the library, tap a section's header to fold it away; search and filters work across all sections.

## PDF patterns

Tap **Add pattern → From a PDF** and pick the file, or in another app (Files, Gmail, your browser's downloads) tap **Share** or **Open with → Chain One**. A link to a PDF pasted on the web import screen works too, and the link is kept as the pattern's source. Chain One copies the PDF onto your phone, uses its first page as the cover photo and the file name as the title, and shows you the edit screen to fill in anything else before saving. Chain One can't read the details inside a PDF, so add the hook size, yarn and tags yourself if you want to search by them.

The PDF is on the pattern's **PDF** tab: drag to scroll, pinch or double-tap to zoom, with the counter underneath. It reopens on the page you were reading. To add more PDFs to a pattern (a purchased pattern sometimes comes as several), or to rename or remove one, use the pattern's edit screen.

**Row marker:** the striped-bar button at the top right of a PDF puts a see-through bar over the page, like the magnetic strip on a paper pattern holder. Drag it onto the row you're on, drag the tab on its bottom edge to make it taller or shorter, or long-press any row to move it there. The arrow buttons move it down or up by its own height, onto the next page at the bottom. It stays where you left it.

Password-protected PDFs can't be shown, because Android's built-in PDF reader can't open them.

**Trying it on the emulator:** drag a PDF from your computer onto the emulator window. It lands in the emulator's **Downloads** folder, where **Add pattern → From a PDF** can find it.

## Backup and restore

Tap **⋮ → Back up library** on the main screen and choose where to save the file, such as Downloads, Google Drive or a USB stick. You get one `.zip` file holding every pattern with its photos, PDFs, saved web pages, tags, counters and row markers, plus your settings. Chain One never sends it anywhere itself.

To restore, tap **⋮ → Restore from backup** and pick the file. Chain One shows what the backup holds before changing anything. Restoring **replaces** the whole library with the backup's, so patterns added since the backup was made are removed. If the file is damaged, isn't a Chain One backup, or was made by a newer version of the app, nothing is changed. The counters come back at their numbers, but the undo history starts fresh.

Inside the zip, `backup.json` lists everything in plain text, and `files/` holds each pattern's photos and PDFs.

## Project layout

```
app/src/main/java/io/github/juliegaunt/chainone/
├── data/
│   ├── backup/       Backup to, and restore from, one zip file
│   ├── db/           Room database: tables (Entities.kt) and queries (DAOs)
│   ├── files/        Copies photos and PDFs into app-private storage
│   ├── importer/     Web and PDF import: downloads a page, reads the pattern out of it, saves an offline copy
│   ├── pdf/          Draws PDF pages with Android's built-in PDF reader
│   ├── repository/   Keeps the database and files in step
│   └── settings/     Small UI preferences
└── ui/               Jetpack Compose screens
    ├── backup/       Back up and restore dialogs
    ├── components/   Pieces shared by several screens: covers, status chips, dialogs, progress and errors
    ├── counter/      The Counter tab, the counter bar and volume-button counting
    ├── edit/         Adding, editing and reviewing a pattern
    ├── importer/     Import from a link or a PDF
    ├── library/      The main screen: grid or list, search, filters
    ├── navigation/   Moving between screens, and what other apps share with Chain One
    ├── pattern/      A pattern's page and its Overview, Instructions and Web page tabs
    ├── pdf/          The PDF tab: page viewer, zoom and the row marker
    └── theme/        Colors and type
app/src/test/         Unit tests (run on your computer)
app/schemas/          Database schema history, used for future upgrades
design/               Logo source files (the app's icon and title are converted from the SVG)
```

The app uses Kotlin, Jetpack Compose (Material 3), Room, Coil and (for web import) Jsoup.

The page reader's tests run against small sample pages in `app/src/test/resources/pages/`. They're written for the tests rather than copied from real sites, since the patterns on those sites belong to their designers.

## License

Copyright (C) 2026 Julie Gaunt

Chain One is free software: you can redistribute it and/or modify it under the terms of the
GNU General Public License as published by the Free Software Foundation, either version 3 of the
License, or (at your option) any later version. It is distributed in the hope that it will be
useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
FOR A PARTICULAR PURPOSE. See the [full license](LICENSE) for details.

Parts that come from elsewhere keep their own licenses:

- Some icons are from Google's [Material Symbols](https://fonts.google.com/icons) (Apache License 2.0).
- The "Chain One" lettering on the launch screen is drawn from the [Noto Sans](https://fonts.google.com/noto/specimen/Noto+Sans) font (SIL Open Font License 1.1).
