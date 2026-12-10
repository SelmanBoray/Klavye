# Klavye

*[Türkçe](README.tr.md)*

**A lightweight Turkish Q keyboard for Android that requests no permissions at all, not even internet access.**

<p>
  <img src="docs/oneri.png" width="49%" alt="Klavye open under a text field: typing 'cok' without Turkish characters, the suggestion strip offers 'çok'">
  <img src="docs/uzun-basma.png" width="49%" alt="Long-pressing the x key opens a popup with ₺ $ £ € ¢ ¥ while suggestions for 'yür' are shown">
</p>

Left: `cok` typed without Turkish characters, and `çok` offered in the middle of the suggestion strip. Right: holding `x` opens the currency symbols. Screenshots of release 0.2.0 on an Android 15 emulator.

Klavye ("keyboard" in Turkish) is a native Android input method written from scratch in Kotlin. Its key positions, key widths, number row and long-press characters follow SwiftKey's Turkish Q layout, so it feels familiar to SwiftKey users, but it is built to be small and private:

- **No permissions.** The release APK declares none, so the keyboard cannot reach the network. What you type, the words it learns and your clipboard history stay on the device.
- **About 410 KB.** That is the size of the release APK, including a 60,000-word Turkish dictionary.
- **No third-party libraries.** Not even AndroidX. The app uses only the Android framework and the Kotlin standard library.

**[Download the latest APK](https://github.com/SelmanBoray/Klavye/releases/latest)** (Android 8.0+)

## Why

SwiftKey on the author's phone kept freezing with "app not responding" dialogs, and sometimes the keyboard would not open at all. The goal was the same layout with none of the weight: no account, no cloud, no telemetry, just a keyboard.

## Features

- **Long-press for symbols and accented letters**: `a` gives `@ â`, `i` gives `÷ î`, `x` gives `₺ $ £ € ¢ ¥`. Two symbol pages sit behind `123`.
- **Word suggestions** from a 60,000-word Turkish frequency dictionary. You can type without Turkish characters: `cok` suggests `çok`.
- **Learns as you type.** It remembers the words you use and which word tends to follow which, and uses that to predict the next word.
- **Emoji panel** with recently used emoji.
- **Clipboard history**: long-press the emoji key. The last 20 items are kept in memory for one hour; items you pin are saved on the device.
- **Delete word by word** by holding the delete key.
- **Shift** cycles lowercase, uppercase, caps lock. Caps lock turns itself off when the text field is cleared, for example after you send a message. Sentences are capitalised automatically where the app asks for it.
- **Key preview** bubble on each key press, and a dark theme.

### Privacy details

- The app declares no permissions, including `INTERNET`.
- In password fields, suggestions and learning are switched off.
- When an app asks keyboards not to learn (for example an incognito browser tab, via `IME_FLAG_NO_PERSONALIZED_LEARNING`), Klavye does not learn.
- Android backup is disabled (`allowBackup="false"`), so learned words are not copied to cloud backups.

## Install

1. Download `Klavye-<version>.apk` from the [latest release](https://github.com/SelmanBoray/Klavye/releases/latest) on your phone.
2. Open the file and allow installing from this source when Android asks. Xiaomi/HyperOS may show an extra security warning.
3. Open the **Klavye** app. The setup screen has one button to enable the keyboard in system settings and one to select it as the default.

The app's interface is in Turkish.

**Verify the download (optional).** The APK's signing certificate SHA-256 fingerprint is:

```
4D:08:B2:E0:1D:49:65:C7:27:7D:99:85:EF:47:B3:D7:FA:E8:54:44:2E:A3:A2:F4:52:AC:05:A3:EF:BB:D8:5C
```

Check it with `apksigner verify --print-certs Klavye-<version>.apk`. Updates are signed with the same key, so a new version installs over the old one.

## How it is built

The app is about 5,400 lines of Kotlin (plus about 650 lines of tests). The keyboard is drawn on a custom `View`; there are no XML layout files.

| Path (under `app/src/main/java/com/selman/klavye/`) | What it does |
| --- | --- |
| `KlavyeService.kt` | The `InputMethodService`: field type detection, editing, shift and suggestion flow |
| `layout/` | Layout definitions. Key widths are percentages of the keyboard width |
| `view/` | Keyboard drawing, suggestion strip, key preview and long-press popups |
| `suggest/` | Suggestion engine and on-device learning |
| `input/` | Shift state machine and word helpers |
| `emoji/`, `clipboard/`, `setup/` | Emoji panel, clipboard history, setup screen |

A few details worth a look:

- **Suggestion engine without Android dependencies.** [`SuggestionEngine.kt`](app/src/main/java/com/selman/klavye/suggest/SuggestionEngine.kt) is plain Kotlin, so it is unit-tested on the JVM. The dictionary is packed into a single `CharArray` with no object per word, sorted by an accent-folded form (ç→c, ğ→g, ı→i, ...), and searched with two binary searches per prefix. Scores combine dictionary frequency, how often you used a word, and word-pair (bigram) counts.
- **Fewer round-trips to the app.** The service keeps its own copy of the text before the cursor and only reads it back from the editor when something changes outside the keyboard, such as the cursor moving or the app clearing the field.
- **Small by construction.** No libraries, plus R8 code and resource shrinking in release builds.
- **Reproducible data.** [`tools/build_dict.py`](tools/build_dict.py) builds the dictionary from its source list; [`tools/gen_emoji.py`](tools/gen_emoji.py) generates the emoji table from Unicode's `emoji-test.txt` (15.1).

## Build from source

Requirements: JDK 17 or newer and the Android SDK (compile SDK 36). The Gradle wrapper is included.

```
./gradlew assembleRelease
```

On Windows use `gradlew.bat assembleRelease`. Output: `app/build/outputs/apk/release/app-release.apk`. Install it with:

```
adb install -r app/build/outputs/apk/release/app-release.apk
```

To sign with your own key, add these to `~/.gradle/gradle.properties`:

```
KLAVYE_STORE_FILE=/path/to/your.jks
KLAVYE_STORE_PASSWORD=...
KLAVYE_KEY_ALIAS=...
KLAVYE_KEY_PASSWORD=...
```

Without them the release APK is signed with the debug key. That is fine for trying it on your own phone, but it cannot be installed over the published APK; uninstall that first.

Unit tests (JVM: shift logic, word helpers, suggestion engine; 79 tests):

```
./gradlew testReleaseUnitTest
```

## Limits

- No autocorrect and no swipe typing, by design.
- No settings screen; the dark theme is the only theme.
- Turkish only, and the app's text is in Turkish.
- Tested only on a Redmi Note 13 Pro 4G (HyperOS 3, Android 16). If something breaks on your device, please open an issue.

## License

The code is released under the [MIT License](LICENSE).

The dictionary [`app/src/main/assets/dict/tr.txt`](app/src/main/assets/dict/tr.txt) is derived from Hermit Dave's [FrequencyWords](https://github.com/hermitdave/FrequencyWords) (based on OpenSubtitles 2018) and is licensed under CC BY-SA 4.0. Details: [`KAYNAK.txt`](app/src/main/assets/dict/KAYNAK.txt).

This project is not affiliated with, endorsed by or connected to Microsoft or SwiftKey. SwiftKey is a trademark of Microsoft; the name is used only to describe the keyboard layout. Klavye contains no SwiftKey code, images or files.
