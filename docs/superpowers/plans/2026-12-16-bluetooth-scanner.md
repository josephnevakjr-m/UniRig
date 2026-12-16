# Bluetooth Scanner Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** An Android app that lists nearby Bluetooth devices live and guesses each one's type, fully offline.

**Architecture:** A single-module Kotlin/Compose app. Everything that can be pure is pure Kotlin with no `android.*` imports: advertisement parsing, the bundled lookup tables, the classifier, the device registry and the screen-state builders. All of it is tested with plain JVM unit tests on recorded advertisement bytes. A thin Android layer turns BLE scan results and Classic discovery broadcasts into `Sighting`s. A ViewModel polls the registry once a second and publishes a `ScannerUiState` to stateless Compose screens, which are tested with Robolectric.

**Tech Stack:** Kotlin 2.2.21, Android Gradle Plugin 8.13.2, Gradle 8.14.3, Jetpack Compose (BOM 2025.12.01) + Material 3, JUnit 4, Robolectric 4.18.1, Roborazzi 1.82.0.

**Spec:** `docs/superpowers/specs/2026-12-16-bluetooth-scanner-design.md`

## Global Constraints

- All app code lives in `bluetooth-scanner/` at the repo root. Never modify UniRig files.
- `namespace` / `applicationId` = `app.btscanner`; launcher label `Bluetooth Scanner`; top-bar title `Nearby Bluetooth`.
- `minSdk 26`, `targetSdk 36`, `compileSdk 36`. Java/Kotlin JVM target 17 (compiled with the installed JDK 21; no toolchain download).
- Versions: AGP `8.13.2`, Gradle wrapper `8.14.3`, Kotlin + Compose compiler plugin `2.2.21`, Compose BOM `2025.12.01`, `androidx.activity:activity-compose:1.12.4`, `androidx.lifecycle:lifecycle-viewmodel-compose` and `lifecycle-runtime-compose` `2.10.0`, `androidx.core:core-ktx` latest 1.x that builds with compileSdk 36. Tests: `junit:junit:4.13.2`, `org.robolectric:robolectric:4.18.1`, `androidx.test.ext:junit:1.3.0`, Compose `ui-test-junit4` (BOM) + `ui-test-manifest` (debugImplementation), Roborazzi `1.82.0` (plugin + `roborazzi` + `roborazzi-compose`). If an AndroidX library's AAR metadata demands compileSdk > 36, step that library down to its newest version that builds with 36. Do not raise compileSdk.
- No dependencies outside AndroidX, Compose and Material 3 in the shipped app. No analytics, crash reporting or third-party SDKs.
- The merged manifest must **not** contain `android.permission.INTERNET`. Declare `<uses-permission android:name="android.permission.INTERNET" tools:node="remove"/>` as a guard.
- Permissions declared: `BLUETOOTH` and `BLUETOOTH_ADMIN` (`android:maxSdkVersion="30"`), `BLUETOOTH_SCAN` (**without** `neverForLocation`: that flag makes Android hide iBeacon/Eddystone adverts, which include Google Find My trackers), `BLUETOOTH_CONNECT`, `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`. `uses-feature android.hardware.bluetooth` required, `android.hardware.bluetooth_le` not required.
- Packages `app.btscanner.util`, `.data`, `.ble`, `.model`, `.classify`, `.registry`, `.ui.state` and `ScanThrottle` must not import `android.*` or `androidx.*`.
- Lookup data is read only from `app/src/main/assets/`. Nothing is fetched at runtime.
- Unit tests load assets from disk with `File("src/main/assets/<name>")` (Gradle runs unit tests with the module dir as working dir).
- SDK lives at `/opt/android-sdk` (outside the repo); `bluetooth-scanner/local.properties` (gitignored) holds `sdk.dir=/opt/android-sdk`.
- All Gradle commands run from `bluetooth-scanner/`. Every commit message ends with the session's attribution trailer.

## Review Focus

1. **Location is turned off.** Android delivers no scan results to an app holding location permission while Location is off, with no error. The user expects a "Location is off" banner with a button to open settings, not an empty list. Tests: `resolveStatus` (Task 7) and the banner UI test (Task 9).
2. **Malformed or truncated advertisement bytes** (zero-length padding, a length running past the end, an Apple message cut short). The app must never crash, and must keep every field it could read. Tests: parser malformed cases (Task 3) and the truncated Apple chain (Task 5).
3. **A device alternates between different adverts.** Examples: an iPhone switching between Find My and Nearby Info, or a name that only appears in the scan response. The type and name must not flicker or vanish. Tests: registry sticky classification and name persistence (Task 6).
4. **What's on screen disappears.** The selected type filter can lose its last device, or the device being viewed can go out of range. The filter must stay visible with a "No … nearby right now" message, and the detail screen must show "Out of range" with the last data. Tests: `buildUiState` (Task 7) and detail UI (Task 9).
5. **Rapid pause/resume.** Android silently ignores a sixth scan start within 30 s. The scanner must delay the start rather than show a silently empty list. Tests: `ScanThrottle` (Task 8).

---

### Task 1: Toolchain and an empty app that builds

**Files:**
- Create: `bluetooth-scanner/settings.gradle.kts`, `bluetooth-scanner/build.gradle.kts`, `bluetooth-scanner/gradle.properties`, `bluetooth-scanner/gradle/libs.versions.toml`, `bluetooth-scanner/gradlew`, `bluetooth-scanner/gradlew.bat`, `bluetooth-scanner/gradle/wrapper/*`, `bluetooth-scanner/.gitignore`
- Create: `bluetooth-scanner/app/build.gradle.kts`, `bluetooth-scanner/app/proguard-rules.pro`, `bluetooth-scanner/app/src/main/AndroidManifest.xml`
- Create: `bluetooth-scanner/app/src/main/java/app/btscanner/MainActivity.kt` (placeholder: a Compose `Text("Bluetooth Scanner")`)
- Create: `bluetooth-scanner/app/src/main/res/values/strings.xml` (`app_name` = `Bluetooth Scanner`), `res/values/themes.xml` (`Theme.BluetoothScanner`, parent `android:Theme.Material.NoActionBar`), an adaptive launcher icon (`res/mipmap-anydpi-v26/ic_launcher.xml` + a vector foreground of your design + background color). No default Android robot.
- Create: `bluetooth-scanner/app/src/main/java/app/btscanner/util/Hex.kt`
- Test: `bluetooth-scanner/app/src/test/java/app/btscanner/util/HexTest.kt`

**Interfaces:**
- Produces: `fun ByteArray.toHex(): String` (uppercase, no separators), `fun hexToBytes(hex: String): ByteArray` (ignores spaces, any case).

- [ ] **Step 1: Install the Android SDK**

```bash
export ANDROID_HOME=/opt/android-sdk
mkdir -p $ANDROID_HOME/cmdline-tools /tmp/sdk-dl && cd /tmp/sdk-dl
curl -sSLO https://dl.google.com/android/repository/commandlinetools-linux-17093898_latest.zip
unzip -q commandlinetools-linux-17093898_latest.zip -d $ANDROID_HOME/cmdline-tools
mv $ANDROID_HOME/cmdline-tools/cmdline-tools $ANDROID_HOME/cmdline-tools/latest
yes | $ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager --licenses > /dev/null
$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager "platform-tools" "platforms;android-36" "build-tools;36.0.0"
```
Expected: `ls /opt/android-sdk/platforms` prints `android-36`; `ls /opt/android-sdk/build-tools` prints `36.0.0`.

- [ ] **Step 2: Generate the Gradle wrapper.** Write `settings.gradle.kts` with `rootProject.name = "bluetooth-scanner"` only, then run `gradle wrapper --gradle-version 8.14.3` in `bluetooth-scanner/`. Expected: `./gradlew --version` prints `Gradle 8.14.3`.

- [ ] **Step 3: Write the build files, manifest and placeholder activity** per Global Constraints. In `settings.gradle.kts`, use `google()`, `mavenCentral()` and `gradlePluginPortal()`, and include `:app`. In `app/build.gradle.kts`, enable `buildFeatures.compose` and `testOptions.unitTests.isIncludeAndroidResources = true`. `.gitignore`: `.gradle/`, `build/`, `local.properties`, `.idea/`, `*.iml`. Create `local.properties` with `sdk.dir=/opt/android-sdk`.

- [ ] **Step 4: Write the failing test**

```kotlin
class HexTest {
    @Test fun toHexIsUppercaseWithoutSeparators() =
        assertEquals("004CFF", byteArrayOf(0x00, 0x4C, 0xFF.toByte()).toHex())
    @Test fun hexToBytesIgnoresSpacesAndCase() =
        assertEquals("0A1BFF", hexToBytes("0a 1b ff").toHex())
    @Test fun emptyRoundTrip() = assertEquals("", hexToBytes("").toHex())
}
```

- [ ] **Step 5: Run it to see it fail.** Run `./gradlew testDebugUnitTest`. Expected: compilation FAIL, `Unresolved reference 'toHex'`.

- [ ] **Step 6: Implement `Hex.kt`** with the two functions above.

- [ ] **Step 7: Run tests and build.** Run `./gradlew testDebugUnitTest assembleDebug`. Expected: `BUILD SUCCESSFUL`, 3 tests passed.

- [ ] **Step 8: Prove there's no internet permission.** Run `/opt/android-sdk/build-tools/36.0.0/aapt2 dump permissions app/build/outputs/apk/debug/app-debug.apk`. Expected: lists `BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`, `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `BLUETOOTH`, `BLUETOOTH_ADMIN`; `... | grep -c INTERNET` prints `0`.

- [ ] **Step 9: Commit**

```bash
git add bluetooth-scanner && git commit -m "Scaffold offline Bluetooth scanner Android app"
```
(Run `git status` first: `local.properties` and `build/` must not be staged.)

---

### Task 2: Bundled Bluetooth lookup tables

**Files:**
- Create: `bluetooth-scanner/tools/update_assigned_numbers.py` (stdlib only)
- Create: `bluetooth-scanner/app/src/main/assets/company_ids.tsv`, `member_uuids.tsv`, `service_uuids.tsv`, `appearance_categories.tsv` (generated, committed)
- Create: `bluetooth-scanner/app/src/main/java/app/btscanner/data/AssignedNumbers.kt`
- Create (test helper): `bluetooth-scanner/app/src/test/java/app/btscanner/TestData.kt`
- Test: `bluetooth-scanner/app/src/test/java/app/btscanner/data/AssignedNumbersTest.kt`

**Interfaces:**
- Produces:
  ```kotlin
  class AssignedNumbers(companies: Map<Int, String>, memberServices: Map<Int, String>,
                        standardServices: Map<Int, String>, appearanceCategories: Map<Int, String>) {
      fun companyName(companyId: Int): String?
      fun memberServiceOwner(uuid16: Int): String?          // e.g. 0xFEED -> "Tile, Inc."
      fun serviceName(uuid16: Int): String?                 // standard name, else member owner, else null
      fun appearanceCategoryName(appearance: Int): String?  // looks up (appearance shr 6)
      companion object {
          const val COMPANY_FILE = "company_ids.tsv"; const val MEMBER_FILE = "member_uuids.tsv"
          const val SERVICE_FILE = "service_uuids.tsv"; const val APPEARANCE_FILE = "appearance_categories.tsv"
          fun parseTsv(text: String): Map<Int, String>
          fun load(open: (fileName: String) -> java.io.InputStream): AssignedNumbers
      }
  }
  ```
- Produces (test helper, `TestData.kt`): `val testNumbers: AssignedNumbers` (lazy, loads from `src/main/assets`).

TSV format: first line `# Source: Bluetooth SIG assigned numbers (bitbucket.org/bluetooth-SIG/public), generated <YYYY-MM-DD>`, then `<HEX KEY>\t<name>` sorted by key. Keys are uppercase hex: 4 digits for companies and UUIDs, 3 for appearance categories. `parseTsv` skips `#` lines, blank lines and any line without a tab or with a non-hex key. Names are UTF-8.

- [ ] **Step 1: Download the source YAML** into a fresh directory outside the repo:
  ```bash
  mkdir -p /tmp/sig && cd /tmp/sig && B=https://bitbucket.org/bluetooth-SIG/public/raw/main/assigned_numbers
  for f in company_identifiers/company_identifiers.yaml uuids/service_uuids.yaml uuids/member_uuids.yaml core/appearance_values.yaml; do curl -sSLO "$B/$f"; done
  ```

- [ ] **Step 2: Write `update_assigned_numbers.py <yaml_dir> <assets_dir>`.** It parses with regex (no PyYAML). It reads `value:`/`uuid:`/`category:` followed by `name:`. A name in single quotes has `''` turned into `'`; one in double quotes has `\"` turned into `"`; an unquoted name is kept as is. Tabs and newlines in names become spaces. The script writes the four TSVs and prints the row count of each.

- [ ] **Step 3: Run it.** `python3 bluetooth-scanner/tools/update_assigned_numbers.py /tmp/sig bluetooth-scanner/app/src/main/assets`. Expected counts: companies ≥ 4000, member UUIDs ≥ 700, services ≥ 70, appearance categories ≥ 50.

- [ ] **Step 4: Write the failing tests**

```kotlin
class AssignedNumbersTest {
    @Test fun parseTsvSkipsCommentsBlanksAndJunk() = assertEquals(
        mapOf(0x4C to "Apple, Inc.", 0x06 to "Microsoft"),
        AssignedNumbers.parseTsv("# header\n004C\tApple, Inc.\n\nzz\tbad\n0006\tMicrosoft\n0075\n"))
    @Test fun companies() {
        assertEquals("Apple, Inc.", testNumbers.companyName(0x004C))
        assertEquals("Samsung Electronics Co. Ltd.", testNumbers.companyName(0x0075))
        assertEquals("Xi'an Fengyu Information Technology Co., Ltd.", testNumbers.companyName(0x0A9C))
        assertEquals("livetec Engineering office GmbH", testNumbers.companyName(0x115D))
        assertNull(testNumbers.companyName(0xFFFF))
    }
    @Test fun services() {
        assertEquals("Tile, Inc.", testNumbers.memberServiceOwner(0xFEED))
        assertEquals("Google LLC", testNumbers.memberServiceOwner(0xFEAA))
        assertEquals("Heart Rate", testNumbers.serviceName(0x180D))
        assertEquals("Google LLC", testNumbers.serviceName(0xFE2C))
        assertNull(testNumbers.serviceName(0x1234))
    }
    @Test fun appearance() {
        assertEquals("Watch", testNumbers.appearanceCategoryName(0x00C0))
        assertEquals("Wearable Audio Device", testNumbers.appearanceCategoryName(0x0941))
    }
}
```

- [ ] **Step 5: Run it to see it fail.** `./gradlew testDebugUnitTest --tests '*AssignedNumbersTest*'`. Expected: compile FAIL, `Unresolved reference 'AssignedNumbers'`.

- [ ] **Step 6: Implement `AssignedNumbers.kt` and `TestData.kt`.**

- [ ] **Step 7: Run tests.** Same command. Expected: PASS (5 tests).

- [ ] **Step 8: Commit** `bluetooth-scanner/tools`, `bluetooth-scanner/app/src/main/assets`, `AssignedNumbers.kt` and the tests with the message "Bundle Bluetooth SIG lookup tables for offline identification".

---

### Task 3: Advertisement parser

**Files:**
- Create: `bluetooth-scanner/app/src/main/java/app/btscanner/ble/Advertisement.kt`, `.../ble/AdvertisementParser.kt`
- Modify (test helper): `bluetooth-scanner/app/src/test/java/app/btscanner/TestData.kt`
- Test: `bluetooth-scanner/app/src/test/java/app/btscanner/ble/AdvertisementParserTest.kt`

**Interfaces:**
- Consumes: `hexToBytes`, `toHex` (Task 1).
- Produces (plain classes, not data classes, because they hold `ByteArray`):
  ```kotlin
  class AdStructure(val type: Int, val data: ByteArray)
  class ManufacturerData(val companyId: Int, val payload: ByteArray)
  class Advertisement(
      val raw: ByteArray, val structures: List<AdStructure>, val flags: Int?, val localName: String?,
      val serviceUuids16: List<Int>, val serviceUuidsOther: List<String>,   // 32/128-bit, lowercase 8-4-4-4-12
      val serviceData16: Map<Int, ByteArray>, val manufacturerData: List<ManufacturerData>,
      val appearance: Int?, val txPower: Int?)
  object AdvertisementParser { fun parse(bytes: ByteArray): Advertisement }
  ```
- Produces (test helper): `fun adv(hex: String): Advertisement = AdvertisementParser.parse(hexToBytes(hex))`.

Decoding rules:
- AD types `0x01` flags (first byte); `0x02`/`0x03` 16-bit UUIDs (little-endian pairs); `0x04`/`0x05` 32-bit UUIDs, expanded to `%08x-0000-1000-8000-00805f9b34fb`; `0x06`/`0x07` 128-bit UUIDs (byte order reversed).
- `0x08` shortened name and `0x09` complete name. The complete name wins regardless of order.
- `0x0A` TX power (signed byte); `0x16` 16-bit service data (LE UUID + rest); `0x19` appearance (LE 16-bit); `0xFF` manufacturer data (LE company + rest).
- Parsing stops at a zero length byte or a length running past the end. A field with too few bytes for its type is skipped but still listed in `structures`.
- Names are decoded as UTF-8, with trailing `\u0000` and whitespace trimmed; an empty name becomes null.
- Duplicate UUIDs are dropped, keeping order. `parse` never throws.

- [ ] **Step 1: Write the failing tests**

```kotlin
class AdvertisementParserTest {
    @Test fun flagsNameServicesManufacturer() {
        val a = adv("020106" + "05030D180A18" + "050942616E64" + "07FF4C0010020B00")
        assertEquals(0x06, a.flags); assertEquals("Band", a.localName)
        assertEquals(listOf(0x180D, 0x180A), a.serviceUuids16)
        assertEquals(0x004C, a.manufacturerData.single().companyId)
        assertEquals("10020B00", a.manufacturerData.single().payload.toHex())
        assertEquals(4, a.structures.size)
    }
    @Test fun appearanceAndTxPower() {
        val a = adv("0319C103" + "020AF4"); assertEquals(0x03C1, a.appearance); assertEquals(-12, a.txPower)
    }
    @Test fun serviceData() = assertEquals("10203040", adv("07165AFD10203040").serviceData16.getValue(0xFD5A).toHex())
    @Test fun uuid128IsReversed() = assertEquals(listOf("6e400001-b5a3-f393-e0a9-e50e24dcca9e"),
        adv("1107" + "9ECADC240EE5A9E093F3A3B50100406E").serviceUuidsOther)
    @Test fun completeNameWinsOverShortened() = assertEquals("Pixel", adv("0609506978656C" + "0408506978").localName)
    @Test fun trailingNullsTrimmed() = assertEquals("Buds", adv("06094275647300").localName)
    // Review Focus 2: malformed input
    @Test fun stopsAtZeroLengthPadding() {
        val a = adv("020106" + "0000000000" + "03190002"); assertEquals(0x06, a.flags); assertNull(a.appearance); assertEquals(1, a.structures.size)
    }
    @Test fun overlongLengthStopsWithoutThrowing() {
        val a = adv("020106" + "1EFF4C00"); assertEquals(0x06, a.flags); assertTrue(a.manufacturerData.isEmpty()); assertEquals(1, a.structures.size)
    }
    @Test fun tooShortFieldsSkipped() {
        val a = adv("021901" + "02FF4C"); assertNull(a.appearance); assertTrue(a.manufacturerData.isEmpty()); assertEquals(2, a.structures.size)
    }
    @Test fun emptyInput() { val a = adv(""); assertTrue(a.structures.isEmpty()); assertNull(a.flags); assertNull(a.localName) }
}
```

- [ ] **Step 2: Run to see it fail.** `./gradlew testDebugUnitTest --tests '*AdvertisementParserTest*'`. Expected: compile FAIL.
- [ ] **Step 3: Implement `Advertisement.kt`, `AdvertisementParser.kt` and `adv()`.**
- [ ] **Step 4: Run tests.** Expected: PASS (10 tests).
- [ ] **Step 5: Commit** with "Parse raw BLE advertisement data".

---

### Task 4: Device types and the classifier (class of device, appearance, services, names, maker)

**Files:**
- Create: `.../model/DeviceType.kt`, `.../classify/Classification.kt`, `.../classify/ClassOfDevice.kt`, `.../classify/NameRules.kt`, `.../classify/DeviceClassifier.kt` (all under `bluetooth-scanner/app/src/main/java/app/btscanner/`)
- Test: `bluetooth-scanner/app/src/test/java/app/btscanner/classify/ClassOfDeviceTest.kt`, `.../classify/DeviceClassifierTest.kt`

**Interfaces:**
- Consumes: `AssignedNumbers` (Task 2), `Advertisement` (Task 3), `adv()`, `testNumbers`.
- Produces:
  ```kotlin
  enum class DeviceType(val label: String, val emoji: String) {
      PHONE("Phone", "📱"), HEADPHONES("Earbuds / headphones", "🎧"), WATCH("Watch", "⌚"),
      FITNESS("Fitness band", "🏃"), TRACKER("Tracker", "📍"), SPEAKER("Speaker", "🔊"), CAR("Car", "🚗"),
      COMPUTER("Computer", "💻"), TV("TV", "📺"), KEYBOARD_MOUSE("Keyboard / mouse", "⌨️"),
      BEACON("Beacon", "📡"), UNKNOWN("Unknown", "❔") }
  data class Classification(val type: DeviceType, val maker: String?, val reason: String, val rank: Int)
  object Rank { const val STRONG_SIGNATURE = 6; const val CLASS_OF_DEVICE = 5; const val APPEARANCE = 4
                const val WEAK_SIGNATURE = 3; const val SERVICE = 2; const val NAME = 1; const val NONE = 0 }
  object ClassOfDevice { fun major(cod: Int): Int; fun minor(cod: Int): Int
                         fun describe(cod: Int): String; fun deviceType(cod: Int): DeviceType? }
  object NameRules { fun deviceType(name: String): DeviceType? }
  class DeviceClassifier(numbers: AssignedNumbers) {
      fun classify(advertisement: Advertisement?, classOfDevice: Int?, name: String?): Classification }
  ```

**Rules.** `classify` tries these tiers in order and the first match wins. Task 5 adds the strong-signature tier before class of device and the weak-signature tier after appearance.

1. **Class of device** (rank 5). `cod` is Android's `BluetoothClass.deviceClass` (major in bits 8–12, minor in bits 2–7); service bits are ignored. Reason: `Classic Bluetooth class: <describe(cod)>`.
   - Major 1 → COMPUTER; 2 → PHONE.
   - Major 4 (Audio/Video): minor 1, 2, 6 → HEADPHONES; 5, 7, 10 → SPEAKER; 8 → CAR; 9, 14, 15 → TV.
   - Major 5 (Peripheral) with minor bits 4–5 non-zero → KEYBOARD_MOUSE.
   - Major 7 minor 1 → WATCH. Major 9 minor 6 → FITNESS.
   - Everything else → no match.
   - `describe` gives `<major name> · <minor name>`, or just the major name when the minor has no name. Major names: 0 Miscellaneous, 1 Computer, 2 Phone, 3 Network access point, 4 Audio/Video, 5 Peripheral, 6 Imaging, 7 Wearable, 8 Toy, 9 Health, 31 Uncategorized. Any other major gives `Class 0x%06X`. Minor names follow the SIG `class_of_device.yaml` wording.
2. **Appearance** (rank 4), by category (`appearance shr 6`). Reason: `Advertised appearance: <appearanceCategoryName>`.
   - 0x01 PHONE; 0x02 COMPUTER; 0x03 WATCH; 0x05 TV; 0x28 TV.
   - 0x08 and 0x09 TRACKER.
   - 0x0D, 0x11, 0x12, 0x31, 0x51 FITNESS.
   - 0x0F with subcategory (`appearance and 0x3F`) in {0, 1, 2, 9} → KEYBOARD_MOUSE.
   - 0x21 SPEAKER; 0x23 CAR; 0x25 and 0x29 HEADPHONES.
   - Anything else → no match.
3. **Standard services** (rank 2), from `serviceUuids16` or `serviceData16` keys. Reason: `Advertises the <serviceName> service`.
   - 0x180D, 0x1814, 0x1816, 0x1818, 0x1826 → FITNESS.
   - 0x1812 → KEYBOARD_MOUSE.
   - 0x184E, 0x1850, 0x1844 → HEADPHONES.
4. **Name** (rank 1). Use the `name` argument, falling back to `advertisement.localName`. Matching is case-insensitive and the first type in this order wins. Reason: `Guessed from its name`.
   - TRACKER: `\bairtag\b`, `\btile\b`, `smarttag`, `chipolo`, `pebblebee`
   - HEADPHONES: `airpods`, `buds`, `earbud`, `earphone`, `headphone`, `headset`, `\bbeats\b`, `\bwh-`, `\bwf-`, `jabra`, `\bqc\d`
   - WATCH: `watch`, `\bfenix\b`, `forerunner`, `amazfit`
   - FITNESS: `fitbit`, `\bband\b`, `whoop`, `\bpolar\b`, `\bhrm`
   - TV: `\btv\b`, `bravia`, `roku`, `chromecast`, `fire ?tv`
   - SPEAKER: `speaker`, `soundlink`, `soundbar`, `sonos`, `homepod`, `\becho\b`, `\bboom`, `\bflip\b`
   - CAR: `\bcar\b`, `carkit`, `uconnect`, `\bsync\b`, `toyota`, `honda`, `ford`, `bmw`, `audi`, `mercedes`, `\bvw\b`, `volkswagen`, `hyundai`, `\bkia\b`, `nissan`, `mazda`, `subaru`, `chevrolet`, `tesla`
   - KEYBOARD_MOUSE: `keyboard`, `mouse`, `trackpad`, `\bmx (master|keys|anywhere)`
   - COMPUTER: `macbook`, `\bimac\b`, `laptop`, `desktop`, `thinkpad`, `\bpc\b`, `chromebook`, `\bipad\b`, `surface`
   - PHONE: `iphone`, `galaxy`, `pixel`, `phone`, `oneplus`, `xiaomi`, `redmi`, `\bmoto`, `huawei`, `\boppo\b`, `\bvivo\b`, `nokia`
5. **None**: UNKNOWN, rank 0, reason `No identifying clues in what it broadcast`.

**Maker** (independent of the tier):
1. The first manufacturer-data company that has a known name.
2. Otherwise, the first 16-bit UUID (service UUID list first, then service-data keys) that has a member owner.
3. Otherwise null.

- [ ] **Step 1: Write the failing tests**

```kotlin
class ClassOfDeviceTest {
    @Test fun mapping() = mapOf(
        0x0418 to DeviceType.HEADPHONES, 0x0404 to DeviceType.HEADPHONES, 0x0408 to DeviceType.HEADPHONES,
        0x0414 to DeviceType.SPEAKER, 0x041C to DeviceType.SPEAKER, 0x0428 to DeviceType.SPEAKER,
        0x0420 to DeviceType.CAR, 0x0424 to DeviceType.TV, 0x0438 to DeviceType.TV, 0x043C to DeviceType.TV,
        0x020C to DeviceType.PHONE, 0x0204 to DeviceType.PHONE, 0x010C to DeviceType.COMPUTER, 0x011C to DeviceType.COMPUTER,
        0x0704 to DeviceType.WATCH, 0x0540 to DeviceType.KEYBOARD_MOUSE, 0x0580 to DeviceType.KEYBOARD_MOUSE,
        0x05C0 to DeviceType.KEYBOARD_MOUSE, 0x0508 to null, 0x0918 to DeviceType.FITNESS, 0x0600 to null,
        0x1F00 to null, 0x240418 to DeviceType.HEADPHONES,
    ).forEach { (cod, type) -> assertEquals("cod 0x%06X".format(cod), type, ClassOfDevice.deviceType(cod)) }
    @Test fun describe() {
        assertEquals("Audio/Video · Headphones", ClassOfDevice.describe(0x0418))
        assertEquals("Imaging", ClassOfDevice.describe(0x0600))
        assertEquals("Uncategorized", ClassOfDevice.describe(0x1F00))
    }
}

class DeviceClassifierTest {
    private val c = DeviceClassifier(testNumbers)
    private fun type(hex: String) = c.classify(adv(hex), null, null).type
    @Test fun classOfDevice() = with(c.classify(null, 0x0418, null)) {
        assertEquals(DeviceType.HEADPHONES, type); assertEquals(Rank.CLASS_OF_DEVICE, rank)
        assertEquals("Classic Bluetooth class: Audio/Video · Headphones", reason) }
    @Test fun appearance() {
        mapOf("03194000" to DeviceType.PHONE, "03198000" to DeviceType.COMPUTER, "0319C000" to DeviceType.WATCH,
              "03190002" to DeviceType.TRACKER, "03194002" to DeviceType.TRACKER, "03194003" to DeviceType.FITNESS,
              "0319C103" to DeviceType.KEYBOARD_MOUSE, "0319C203" to DeviceType.KEYBOARD_MOUSE, "0319C403" to DeviceType.UNKNOWN,
              "03194108" to DeviceType.SPEAKER, "03194109" to DeviceType.HEADPHONES, "0319400A" to DeviceType.HEADPHONES,
              "0319C108" to DeviceType.CAR, "03194001" to DeviceType.TV, "03190000" to DeviceType.UNKNOWN,
        ).forEach { (hex, t) -> assertEquals(hex, t, type(hex)) }
        assertEquals("Advertised appearance: Watch", c.classify(adv("0319C000"), null, null).reason)
    }
    @Test fun services() {
        assertEquals("Advertises the Heart Rate service", c.classify(adv("03030D18"), null, null).reason)
        assertEquals(DeviceType.FITNESS, type("03030D18")); assertEquals(DeviceType.KEYBOARD_MOUSE, type("03031218"))
        assertEquals(DeviceType.HEADPHONES, type("03034E18"))
    }
    @Test fun names() = mapOf(
        "Pixel Watch" to DeviceType.WATCH, "Galaxy Buds2 Pro" to DeviceType.HEADPHONES, "AirPods Pro" to DeviceType.HEADPHONES,
        "LE-Bose QC45" to DeviceType.HEADPHONES, "[TV] Samsung Q60" to DeviceType.TV, "JBL Flip 6" to DeviceType.SPEAKER,
        "My Car" to DeviceType.CAR, "Toyota Camry" to DeviceType.CAR, "MX Master 3S" to DeviceType.KEYBOARD_MOUSE,
        "Fitbit Charge 6" to DeviceType.FITNESS, "Tile" to DeviceType.TRACKER, "Projectile Pad" to DeviceType.UNKNOWN,
        "John's iPhone" to DeviceType.PHONE, "DESKTOP-4G2K" to DeviceType.COMPUTER,
    ).forEach { (n, t) -> assertEquals(n, t, c.classify(null, null, n).type) }
    @Test fun nameFallsBackToAdvertisedName() = assertEquals(DeviceType.PHONE, type("0609506978656C"))
    @Test fun unknown() = with(c.classify(null, null, null)) {
        assertEquals(DeviceType.UNKNOWN, type); assertEquals(Rank.NONE, rank); assertNull(maker)
        assertEquals("No identifying clues in what it broadcast", reason) }
    @Test fun tierOrder() {
        assertEquals(DeviceType.HEADPHONES, c.classify(adv("0319C000"), 0x0418, "Pixel Watch").type)
        assertEquals(DeviceType.WATCH, c.classify(adv("0319C000"), null, "AirPods").type)
        assertEquals(DeviceType.FITNESS, c.classify(adv("03030D18"), null, "Pixel Watch").type)
    }
    @Test fun maker() {
        assertEquals("Apple, Inc.", c.classify(adv("06FF4C00FF0100"), null, null).maker)
        assertEquals("Tile, Inc.", c.classify(adv("0303EDFE"), null, null).maker)
        assertNull(c.classify(adv("06FFFFFF010203"), null, null).maker)
        assertEquals("Apple, Inc.", c.classify(adv("0303EDFE" + "06FF4C00FF0100"), null, null).maker)
    }
}
```

- [ ] **Step 2: Run to see them fail.** `./gradlew testDebugUnitTest --tests '*ClassOfDeviceTest*' --tests '*DeviceClassifierTest*'`. Expected: compile FAIL.
- [ ] **Step 3: Implement** the five files per the rules above.
- [ ] **Step 4: Run tests.** Expected: PASS.
- [ ] **Step 5: Commit** with "Classify devices by class, appearance, services and name".

---

### Task 5: Signature rules (Apple, Microsoft, trackers, beacons, Fast Pair)

**Files:**
- Create: `.../classify/AppleContinuity.kt`, `.../classify/SignatureRules.kt`
- Modify: `.../classify/DeviceClassifier.kt` (new tier order: strong → class of device → appearance → weak → services → name → none)
- Test: `bluetooth-scanner/app/src/test/java/app/btscanner/classify/SignatureRulesTest.kt`

**Interfaces:**
- Consumes: `Classification`, `Rank`, `DeviceType` (Task 4), `Advertisement` (Task 3).
- Produces:
  ```kotlin
  object AppleContinuity {
      class Message(val type: Int, val value: ByteArray)
      fun messages(payload: ByteArray): List<Message>   // [type][len][value...] chained; stops at a truncated entry
  }
  object SignatureRules {
      fun strong(ad: Advertisement, defaultMaker: String?): Classification?   // rank STRONG_SIGNATURE
      fun weak(ad: Advertisement, defaultMaker: String?): Classification?     // rank WEAK_SIGNATURE
  }
  ```

**Strong rules** (first match wins; "has UUID X" means X is in `serviceUuids16` or is a `serviceData16` key; maker is `defaultMaker` unless stated):
1. Apple (0x004C), any message of type `0x12` (Find My). The subtype is `(value[0] and 0x30) shr 4`:
   - 1 → TRACKER, `AirTag (Apple Find My)`
   - 2 → TRACKER, `Find My network accessory`
   - 3 → HEADPHONES, `AirPods (Apple Find My)`
   - 0 → PHONE, `Apple device on the Find My network (iPhone, iPad or Mac)`
   - empty value → TRACKER, `Apple Find My device`
   - When `value.size == 25`, append ` — separated from its owner`.
2. Apple message `0x07` → HEADPHONES, `AirPods or Beats (Apple proximity pairing)`.
3. Apple message `0x0B` → WATCH, `Apple Watch (Magic Switch)`.
4. Apple message `0x02` with `value.size == 21` → BEACON, `iBeacon`.
5. Has 0xFEED, 0xFEEC or 0xFD84 → TRACKER, `Tile tracker`.
6. Has 0xFD5A → TRACKER, `Samsung SmartTag`.
7. Has 0xFE33 → TRACKER, `Chipolo tracker`.
8. Service data 0xFEAA:
   - first byte 0x40 or 0x41 → TRACKER, `Google Find My Device network tracker`, **maker null**
   - any other first byte, or the 0xFEAA UUID without service data → BEACON, `Eddystone beacon`
9. Microsoft (0x0006), `payload[0] == 0x01` and `payload.size >= 2`. The type is `payload[1] and 0x1F`:
   - 6, 8 or 11 → PHONE, `Microsoft Connected Devices beacon (phone)`
   - anything else → COMPUTER, `Microsoft Connected Devices beacon (Windows PC)`

**Weak rules:**
1. Apple message `0x09` → TV, `AirPlay receiver (Apple TV, HomePod or AirPlay speaker)`.
2. Apple message `0x10` → PHONE, `Apple Nearby Info — usually an iPhone (could be an iPad, Mac or Apple Watch)`.
3. Has 0xFE2C → HEADPHONES, `Google Fast Pair — usually earbuds or headphones`.

- [ ] **Step 1: Write the failing tests**

```kotlin
class SignatureRulesTest {
    private val c = DeviceClassifier(testNumbers)
    private fun cls(hex: String) = c.classify(adv(hex), null, null)
    private val z = { n: Int -> "00".repeat(n) }
    @Test fun airTagSeparated() = with(cls("1EFF4C001219" + "10" + z(24))) {
        assertEquals(DeviceType.TRACKER, type); assertEquals(Rank.STRONG_SIGNATURE, rank); assertEquals("Apple, Inc.", maker)
        assertEquals("AirTag (Apple Find My) — separated from its owner", reason) }
    @Test fun findMySubtypes() {
        assertEquals("AirTag (Apple Find My)", cls("07FF4C0012021000").reason)
        assertEquals("Find My network accessory", cls("07FF4C0012022000").reason)
        assertEquals(DeviceType.HEADPHONES, cls("07FF4C0012023000").type)
        assertEquals(DeviceType.PHONE, cls("07FF4C0012020000").type)
    }
    @Test fun proximityPairing() = assertEquals(DeviceType.HEADPHONES, cls("1EFF4C000719" + "010E20" + z(22)).type)
    @Test fun magicSwitch() = assertEquals(DeviceType.WATCH, cls("06FF4C000B0100").type)
    @Test fun iBeacon() = assertEquals(DeviceType.BEACON, cls("1AFF4C000215" + z(21)).type)
    @Test fun nearbyInfo() = with(cls("0AFF4C0010050B1C0F6A93")) { assertEquals(DeviceType.PHONE, type); assertEquals(Rank.WEAK_SIGNATURE, rank) }
    @Test fun chainedAppleMessagesAllInspected() = assertEquals(DeviceType.PHONE, cls("1AFF4C000C0E" + z(14) + "10050B1C0F6A93").type)
    @Test fun truncatedAppleChainIgnored() = with(cls("07FF4C0010050B1C")) { assertEquals(DeviceType.UNKNOWN, type); assertEquals("Apple, Inc.", maker) }
    @Test fun airPlay() = assertEquals(DeviceType.TV, cls("06FF4C00090100").type)
    @Test fun trackers() {
        with(cls("0303EDFE")) { assertEquals(DeviceType.TRACKER, type); assertEquals("Tile, Inc.", maker); assertEquals("Tile tracker", reason) }
        with(cls("07165AFD10203040")) { assertEquals(DeviceType.TRACKER, type); assertEquals("Samsung Electronics Co., Ltd.", maker) }
        assertEquals(DeviceType.TRACKER, cls("030333FE").type)
        with(cls("0516AAFE4000")) { assertEquals(DeviceType.TRACKER, type); assertNull(maker); assertEquals("Google Find My Device network tracker", reason) }
    }
    @Test fun eddystone() = with(cls("0516AAFE0000")) { assertEquals(DeviceType.BEACON, type); assertEquals("Google LLC", maker) }
    @Test fun fastPair() = with(cls("06162CFE000102")) { assertEquals(DeviceType.HEADPHONES, type); assertEquals("Google LLC", maker) }
    @Test fun microsoft() {
        with(cls("06FF0600010920")) { assertEquals(DeviceType.COMPUTER, type); assertEquals("Microsoft", maker) }
        assertEquals(DeviceType.PHONE, cls("06FF0600010820").type)
        assertEquals(DeviceType.UNKNOWN, cls("06FF0600030000").type)
    }
    @Test fun tierOrder() {
        assertEquals(DeviceType.TRACKER, c.classify(adv("07FF4C0012021000"), 0x020C, null).type)
        assertEquals(DeviceType.COMPUTER, c.classify(adv("0AFF4C0010050B1C0F6A93"), 0x010C, null).type)
        assertEquals(DeviceType.WATCH, cls("06162CFE000102" + "0319C000").type)
    }
}
```

- [ ] **Step 2: Run to see it fail.** `./gradlew testDebugUnitTest --tests '*SignatureRulesTest*'`. Expected: compile FAIL (`AppleContinuity` unresolved) or assertion failures.
- [ ] **Step 3: Implement** `AppleContinuity`, `SignatureRules`, and the new tier order in `DeviceClassifier`.
- [ ] **Step 4: Run the whole suite.** `./gradlew testDebugUnitTest`. Expected: PASS, including the Task 4 tests.
- [ ] **Step 5: Commit** with "Recognise trackers, beacons, Apple, Microsoft and Fast Pair signatures".

---

### Task 6: Device registry

**Files:**
- Create: `.../model/Sighting.kt`, `.../registry/TrackedDevice.kt`, `.../registry/DeviceRegistry.kt`
- Test: `bluetooth-scanner/app/src/test/java/app/btscanner/registry/DeviceRegistryTest.kt`

**Interfaces:**
- Consumes: `DeviceClassifier.classify` (Tasks 4–5), `Advertisement`.
- Produces:
  ```kotlin
  enum class Transport { LE, CLASSIC }
  data class Sighting(val address: String, val transport: Transport, val rssi: Int, val timeMillis: Long,
                      val name: String? = null, val advertisement: Advertisement? = null, val classOfDevice: Int? = null)
  data class TrackedDevice(val address: String, val transports: Set<Transport>, val name: String?,
      val classification: Classification, val rssi: Int, val lastRawRssi: Int, val firstSeenMillis: Long,
      val lastSeenMillis: Long, val advertisement: Advertisement?, val classOfDevice: Int?)
  class DeviceRegistry(classifier: DeviceClassifier) {   // all public methods @Synchronized
      fun record(sighting: Sighting)
      fun snapshot(nowMillis: Long): List<TrackedDevice>  // prunes, then sorts by rssi desc, then address asc
      fun get(address: String): TrackedDevice?
      fun clear()
      companion object { const val EXPIRY_MILLIS = 60_000L }
  }
  ```

**Rules:**
- **RSSI:** keep an exponential moving average, `new = old*0.7 + raw*0.3`. The first reading is used as is. Store it as a Double and expose it rounded.
- **Name:** `sighting.name ?: advertisement?.localName ?: previous name`.
- **Advertisement and class of device:** keep the latest non-null value of each.
- **Transports:** the union of all sightings.
- **Classification:** re-classify on every sighting using the merged advertisement, class and name. Replace the stored one only when the new rank is ≥ the stored rank.
- **Expiry:** `snapshot` removes devices with `now - lastSeen > EXPIRY_MILLIS`. A device that comes back starts fresh, with a new `firstSeenMillis`.

- [ ] **Step 1: Write the failing tests**

```kotlin
class DeviceRegistryTest {
    private val reg = DeviceRegistry(DeviceClassifier(testNumbers))
    private fun le(addr: String, rssi: Int, t: Long, hex: String = "") = Sighting(addr, Transport.LE, rssi, t, advertisement = adv(hex))
    @Test fun firstSighting() { reg.record(le("A", -50, 1000)); with(reg.snapshot(1000).single()) {
        assertEquals(-50, rssi); assertEquals(1000, firstSeenMillis); assertEquals(1000, lastSeenMillis); assertEquals(setOf(Transport.LE), transports) } }
    @Test fun rssiSmoothing() { reg.record(le("A", -50, 1000)); reg.record(le("A", -70, 2000))
        with(reg.get("A")!!) { assertEquals(-56, rssi); assertEquals(-70, lastRawRssi) } }
    @Test fun sortedStrongestFirstThenAddress() { reg.record(le("C", -60, 0)); reg.record(le("A", -80, 0)); reg.record(le("B", -40, 0)); reg.record(le("D", -60, 0))
        assertEquals(listOf("B", "C", "D", "A"), reg.snapshot(0).map { it.address }) }
    @Test fun expiry() { reg.record(le("A", -50, 0)); assertEquals(1, reg.snapshot(60_000).size); assertTrue(reg.snapshot(60_001).isEmpty())
        reg.record(le("A", -50, 70_000)); assertEquals(70_000, reg.get("A")!!.firstSeenMillis) }
    // Review Focus 3
    @Test fun namePersistsWhenLaterAdvertHasNone() { reg.record(le("A", -50, 0, "06094275647300")); reg.record(le("A", -50, 1, "020106"))
        assertEquals("Buds", reg.get("A")!!.name) }
    @Test fun strongerClassificationIsSticky() { reg.record(le("A", -50, 0, "07FF4C0012021000")); reg.record(le("A", -50, 1, "06FF4C00FF0100"))
        assertEquals(DeviceType.TRACKER, reg.get("A")!!.classification.type) }
    @Test fun strongerClassificationReplacesWeaker() { reg.record(le("A", -50, 0, "0C09" + "506978656C205761746368")); reg.record(le("A", -50, 1, "03194000"))
        assertEquals(DeviceType.PHONE, reg.get("A")!!.classification.type) }
    @Test fun classicAndLeMerge() { reg.record(le("A", -50, 0, "020106")); reg.record(Sighting("A", Transport.CLASSIC, -60, 1, classOfDevice = 0x0418))
        with(reg.get("A")!!) { assertEquals(setOf(Transport.LE, Transport.CLASSIC), transports); assertEquals(0x0418, classOfDevice)
            assertEquals(DeviceType.HEADPHONES, classification.type); assertEquals("020106", advertisement!!.raw.toHex()) } }
    @Test fun clearEmpties() { reg.record(le("A", -50, 0)); reg.clear(); assertNull(reg.get("A")) }
}
```

- [ ] **Step 2: Run to see it fail.** `./gradlew testDebugUnitTest --tests '*DeviceRegistryTest*'`. Expected: compile FAIL.
- [ ] **Step 3: Implement** the three files.
- [ ] **Step 4: Run tests.** Expected: PASS (9 tests).
- [ ] **Step 5: Commit** with "Track devices over time with smoothing, expiry and sticky types".

---

### Task 7: Screen state (pure)

**Files:**
- Create under `bluetooth-scanner/app/src/main/java/app/btscanner/ui/state/`: `ScanStatus.kt` (status, `resolveStatus`, `Banner`, `bannerFor`), `Permissions.kt`, `Presentation.kt`, `UiModels.kt`, `UiStateBuilder.kt`
- Test: `.../ui/state/ScanStatusTest.kt`, `PermissionsTest.kt`, `PresentationTest.kt`, `UiStateBuilderTest.kt`

**Interfaces:**
- Consumes: `TrackedDevice`, `Transport` (Task 6), `DeviceType` (Task 4), `ClassOfDevice.describe`, `AssignedNumbers`, `toHex`.
- Produces:
  ```kotlin
  sealed interface ScanStatus { data object Scanning : ScanStatus; data object Paused : ScanStatus
      data object NeedsPermission : ScanStatus; data object BluetoothOff : ScanStatus; data object LocationOff : ScanStatus
      data object Unsupported : ScanStatus; data class Error(val message: String) : ScanStatus }
  fun resolveStatus(hasBluetooth: Boolean, permissionsGranted: Boolean, bluetoothOn: Boolean,
                    locationOn: Boolean, userPaused: Boolean, scanError: String?): ScanStatus
  data class Banner(val title: String, val body: String, val action: String?)
  fun bannerFor(status: ScanStatus): Banner?
  fun requiredPermissions(sdkInt: Int): List<String>
  enum class Proximity(val label: String) { VERY_CLOSE("Very close"), NEARBY("Nearby"), FAR("Far") }
  fun proximityOf(rssi: Int): Proximity; fun signalBars(rssi: Int): Int; fun fadeAlpha(ageMillis: Long): Float
  fun formatAgo(ageMillis: Long): String; fun formatDuration(millis: Long): String
  data class DeviceRow(val address: String, val type: DeviceType, val title: String, val subtitle: String,
                       val bars: Int, val proximity: Proximity, val seenAgo: String, val alpha: Float)
  data class DeviceDetail(val address: String, val type: DeviceType, val title: String, val reason: String,
                          val outOfRange: Boolean, val facts: List<Pair<String, String>>, val rawAdvertisementHex: String?)
  data class ScannerUiState(val status: ScanStatus, val banner: Banner?, val activeCount: Int,
      val filterOptions: List<DeviceType>, val filter: DeviceType?, val rows: List<DeviceRow>,
      val emptyMessage: String?, val detail: DeviceDetail?)
  fun rowOf(device: TrackedDevice, nowMillis: Long): DeviceRow
  fun detailOf(device: TrackedDevice, nowMillis: Long, outOfRange: Boolean, numbers: AssignedNumbers): DeviceDetail
  fun buildUiState(status: ScanStatus, devices: List<TrackedDevice>, filter: DeviceType?, selectedAddress: String?,
                   lastSelected: TrackedDevice?, nowMillis: Long, numbers: AssignedNumbers): ScannerUiState
  ```

**Values:**
- **`resolveStatus` precedence:** Unsupported > NeedsPermission > BluetoothOff > LocationOff > Paused > Error > Scanning.
- **Banner copy** (title / body / action):
  - NeedsPermission: `Allow nearby device access` / `The app needs permission to scan for Bluetooth devices around you. Android groups Bluetooth scanning with location; this app never reads or stores your location.` / `Allow`
  - BluetoothOff: `Bluetooth is off` / `Turn on Bluetooth to see devices around you.` / `Turn on`
  - LocationOff: `Location is off` / `Android only shows nearby Bluetooth devices to apps while Location is on. This app never reads or stores your location.` / `Open settings`
  - Unsupported: `No Bluetooth on this device` / `This phone doesn't have Bluetooth, so there's nothing to scan with.` / null
  - Error(m): `Scanning stopped` / m / `Retry`
  - Paused: `Paused` / `Scanning is paused. The list is frozen until you resume.` / `Resume`
  - Scanning: null
- **Permissions:**
  - sdk ≥ 31 → `android.permission.BLUETOOTH_SCAN`, `android.permission.BLUETOOTH_CONNECT`, `android.permission.ACCESS_FINE_LOCATION`, `android.permission.ACCESS_COARSE_LOCATION`
  - otherwise → the two location permissions
  - Use literal strings.
- **Proximity:** ≥ −60 very close; ≥ −80 nearby; else far.
- **Signal bars:** ≥ −55 → 4; ≥ −67 → 3; ≥ −80 → 2; else 1.
- **Fade:** alpha 1.0 up to 10 s, then linear down to 0.3 at 60 s, clamped; a negative age gives 1.0.
- **`formatAgo`:** < 2 s → `just now`; < 60 s → `Ns ago`; else `Mm Ss ago`.
- **`formatDuration`:** < 60 s → `45s`; < 1 h → `3m 12s`; else `1h 4m`.
- **Row text:**
  - title = name, else `Unnamed device` for UNKNOWN, else the type label.
  - subtitle = `<maker or "Unknown maker"> · <type label>`.
- **`buildUiState`:**
  - `activeCount` is the number of devices.
  - `filterOptions` are the types present, plus the selected filter even when it has no devices, in enum order.
  - `rows` are the devices of the filter type (or all), in the order given.
  - `emptyMessage`, when there are no rows:
    - with a filter: `No <label lowercased> nearby right now`
    - else while Scanning: `Looking for devices…`
    - else null.
  - `detail`:
    - the selected device if it is present (`outOfRange = false`)
    - else `lastSelected` if its address matches (`outOfRange = true`)
    - else null.
- **Detail facts**, in this order, each only when it has data:
  - `Maker` (maker or `Unknown`), `Address`
  - `Bluetooth` (`Low Energy`, `Classic`, `Low Energy + Classic`)
  - `Signal` (`-56 dBm (Very close)`), `In range for`, `Last seen`
  - `Class of device` (`0x000418 — Audio/Video · Headphones`), `Appearance` (`0x00C0 — Watch`)
  - `Services`: comma-separated `Heart Rate (0x180D)`, `Tile, Inc. (0xFEED)`, `0x1234`, then 128-bit strings
  - one `Manufacturer data` fact per entry (`Apple, Inc. (0x004C): <payload hex>`; unknown company → `0xFFFF: <hex>`)
  - one `Service data` fact per entry (same pattern)
  - `TX power` (`-12 dBm`), `Flags` (`0x06`)
- **Detail `title`** uses the row-title rule.

- [ ] **Step 1: Write the failing tests.** Use a fixture `device(address, type-producing hex or cod, rssi, firstSeen, lastSeen, name)` built by recording sightings into a real `DeviceRegistry`.
  - `ScanStatusTest`:
    - All-false-except-hasBluetooth → `NeedsPermission`.
    - Everything OK except `locationOn = false` → `LocationOff` (Review Focus 1).
    - `userPaused = true` with `scanError = "x"` → `Paused`.
    - `scanError = "x"` → `Error("x")`.
    - All OK → `Scanning`.
    - `hasBluetooth = false` → `Unsupported`.
    - `bannerFor(LocationOff)!!.action == "Open settings"`; `bannerFor(Scanning) == null`.
  - `PermissionsTest`:
    - sdk 26 and 30 → the two location permissions only.
    - sdk 31 and 36 → the four listed, in that order.
  - `PresentationTest`:
    - proximity −60/−61/−80/−81 → VERY_CLOSE/NEARBY/NEARBY/FAR.
    - bars 0/−55/−56/−67/−68/−80/−81/−120 → 4/4/3/3/2/2/1/1.
    - `fadeAlpha(35_000)` ≈ 0.65 (±0.001); `fadeAlpha(5_000) == 1f`; `fadeAlpha(90_000) == 0.3f`; `fadeAlpha(-1) == 1f`.
    - `formatAgo` 1_999/2_000/59_999/65_000 → `just now`/`2s ago`/`59s ago`/`1m 5s ago`.
    - `formatDuration` 45_000/192_000/3_840_000 → `45s`/`3m 12s`/`1h 4m`.
  - `UiStateBuilderTest`:
    - Row: name "Buds" headphones from Samsung → subtitle `Samsung Electronics Co. Ltd. · Earbuds / headphones`.
    - Row: unnamed AirTag → title `Tracker`, subtitle `Apple, Inc. · Tracker`.
    - Row: unknown with no maker → `Unnamed device` / `Unknown maker · Unknown`.
    - Filter TRACKER over [HEADPHONES, TRACKER, TRACKER] → 2 rows, options `[HEADPHONES, TRACKER]`.
    - Filter WATCH → 0 rows, `emptyMessage == "No watch nearby right now"`, options `[HEADPHONES, WATCH, TRACKER]` (Review Focus 4).
    - No devices while Scanning → `Looking for devices…`.
    - Selected address absent but `lastSelected` matches → `detail.outOfRange == true` (Review Focus 4).
    - Classic headphones detail facts:
      - `Bluetooth` → `Classic`
      - `Class of device` → `0x000418 — Audio/Video · Headphones`
    - AirTag detail:
      - `Manufacturer data` value starts with `Apple, Inc. (0x004C): 12`
      - `rawAdvertisementHex == "07FF4C0012021000"`
- [ ] **Step 2: Run to see them fail.** `./gradlew testDebugUnitTest --tests 'app.btscanner.ui.state.*'`. Expected: compile FAIL.
- [ ] **Step 3: Implement** the five files.
- [ ] **Step 4: Run tests.** Expected: PASS.
- [ ] **Step 5: Commit** with "Build screen state for the device list and detail views".

---

### Task 8: Bluetooth scanning and the ViewModel

**Files:**
- Create: `.../scan/ScanThrottle.kt` (pure), `.../scan/BluetoothEnvironment.kt`, `.../scan/BluetoothScanner.kt`, `.../ui/ScannerViewModel.kt`
- Test: `bluetooth-scanner/app/src/test/java/app/btscanner/scan/ScanThrottleTest.kt`

**Interfaces:**
- Consumes: `AdvertisementParser`, `Sighting`, `DeviceRegistry`, `DeviceClassifier`, `AssignedNumbers.load`, `resolveStatus`, `buildUiState`, `requiredPermissions`.
- Produces:
  ```kotlin
  class ScanThrottle(maxStarts: Int = 4, windowMillis: Long = 30_000) {
      fun delayBeforeStart(nowMillis: Long): Long   // 0 when a start is allowed now
      fun recordStart(nowMillis: Long) }
  class BluetoothEnvironment(context: Context) { val hasBluetooth: Boolean
      fun permissionsGranted(): Boolean; fun bluetoothOn(): Boolean; fun locationOn(): Boolean }
  class BluetoothScanner(context: Context, onSighting: (Sighting) -> Unit, onError: (String) -> Unit) {
      fun start(); fun stop() }   // both idempotent
  class ScannerViewModel(app: Application) : AndroidViewModel(app) {
      val state: StateFlow<ScannerUiState>
      fun onVisible(); fun onHidden(); fun togglePause(); fun setFilter(type: DeviceType?)
      fun select(address: String?); fun retry(); fun refresh() }
  ```

**Behavior:**
- **`ScanThrottle`:** Android blocks the 6th BLE scan start within 30 s with no callback, so we allow at most 4 starts per 30 s window. Starts older than the window are forgotten.
- **`BluetoothEnvironment`:**
  - `hasBluetooth` = `FEATURE_BLUETOOTH` is present and the adapter isn't null.
  - `permissionsGranted` = every entry of `requiredPermissions(Build.VERSION.SDK_INT)` is granted.
  - `locationOn` = `LocationManagerCompat.isLocationEnabled`.
- **`BluetoothScanner.start()`, BLE:**
  - Use `SCAN_MODE_LOW_LATENCY` and no filters.
  - Call `setLegacy(false)` + `setPhy(PHY_LE_ALL_SUPPORTED)` only when `adapter.isLeExtendedAdvertisingSupported`.
  - Ask `ScanThrottle` first; if a delay is needed, schedule the start with a main-thread `Handler`.
  - Each result becomes `Sighting(device.address, LE, rssi, System.currentTimeMillis(), advertisement = AdvertisementParser.parse(scanRecord?.bytes ?: ByteArray(0)))`.
  - `onScanFailed(code)`, except code 1 (already started), → `onError("Android refused to start scanning (code $code). Wait a few seconds and tap Retry.")`.
- **`BluetoothScanner.start()`, Classic:**
  - Register for `ACTION_FOUND` and `ACTION_DISCOVERY_FINISHED` with `ContextCompat.RECEIVER_NOT_EXPORTED`.
  - Each `ACTION_FOUND` becomes a `Sighting(CLASSIC)` with `EXTRA_RSSI`, `EXTRA_NAME` and `EXTRA_CLASS.deviceClass`. Skip it when the RSSI is missing (`Short.MIN_VALUE`).
  - Call `startDiscovery()` immediately. On finish, restart it after 20 s while running.
- **`stop()`:** stop the scan, cancel discovery, remove pending callbacks and unregister the receiver.
- **Errors:** a `SecurityException` anywhere → `onError("Bluetooth permission was turned off. Tap Retry after allowing it again.")`.
- **Lint:** add `@SuppressLint("MissingPermission")` on the scanner, with a comment that the ViewModel only starts it after `resolveStatus` returns `Scanning`.
- **`ScannerViewModel`:**
  - Load `AssignedNumbers` from `app.assets` on `Dispatchers.Default` in `init`.
  - While visible, a coroutine ticks every 1000 ms:
    - Compute `resolveStatus(...)` from the environment and the `userPaused` / `scanError` fields, which covers Bluetooth or Location being toggled mid-scan.
    - Start the scanner when the status becomes `Scanning`; stop it otherwise.
    - When not `Paused`, take `registry.snapshot(now)`. When `Paused`, reuse the last snapshot and the time of pausing, so the list is frozen.
    - Update `lastSelected` when the selected device is present, then publish `buildUiState(...)`.
  - `onHidden()` stops the scanner and the tick loop.
  - `retry()` clears `scanError`; `refresh()` runs one tick immediately.
  - `onCleared()` calls `stop()`.

- [ ] **Step 1: Write the failing test (Review Focus 5)**

```kotlin
class ScanThrottleTest {
    @Test fun allowsUpToFourStartsPerWindow() { val t = ScanThrottle()
        assertEquals(0, t.delayBeforeStart(0)); listOf(0L, 1000, 2000, 3000).forEach(t::recordStart)
        assertEquals(26_000, t.delayBeforeStart(4000)) }
    @Test fun oldStartsLeaveTheWindow() { val t = ScanThrottle(); listOf(0L, 1000, 2000, 3000).forEach(t::recordStart)
        assertEquals(0, t.delayBeforeStart(30_000)); t.recordStart(30_000); assertEquals(500, t.delayBeforeStart(30_500)) }
}
```

- [ ] **Step 2: Run to see it fail.** `./gradlew testDebugUnitTest --tests '*ScanThrottleTest*'`. Expected: compile FAIL.
- [ ] **Step 3: Implement `ScanThrottle`.** Run the same command. Expected: PASS.
- [ ] **Step 4: Implement `BluetoothEnvironment`, `BluetoothScanner` and `ScannerViewModel`.**
- [ ] **Step 5: Build and lint.** `./gradlew testDebugUnitTest lintDebug assembleDebug`. Expected: `BUILD SUCCESSFUL`, and lint reports 0 errors.
- [ ] **Step 6: Commit** with "Scan BLE and Classic Bluetooth and drive screen state from a ViewModel".

---

### Task 9: Screens

**Files:**
- Create: `.../ui/theme/Theme.kt`, `.../ui/ScannerScreen.kt`, `.../ui/DeviceDetailScreen.kt`, `.../ui/ScannerApp.kt`
- Modify: `.../MainActivity.kt`
- Create (test): `bluetooth-scanner/app/src/test/java/app/btscanner/ui/SampleStates.kt`, `ScannerScreenTest.kt`, `ScreenshotTest.kt`, `bluetooth-scanner/app/src/test/resources/robolectric.properties` (`sdk=36`)
- Output: `bluetooth-scanner/docs/screenshots/*.png`

**Interfaces:**
- Consumes: `ScannerUiState`, `DeviceRow`, `DeviceDetail`, `Banner`, `DeviceType`, `ScannerViewModel`, `requiredPermissions`.
- Produces:
  ```kotlin
  @Composable fun BluetoothScannerTheme(content: @Composable () -> Unit)   // Material 3; dynamic color on 31+, dark mode
  @Composable fun ScannerScreen(state: ScannerUiState, onTogglePause: () -> Unit, onBannerAction: () -> Unit,
                                onFilter: (DeviceType?) -> Unit, onSelect: (String) -> Unit, modifier: Modifier = Modifier)
  @Composable fun DeviceDetailScreen(detail: DeviceDetail, onBack: () -> Unit, modifier: Modifier = Modifier)
  @Composable fun ScannerApp(state: ScannerUiState, onTogglePause: () -> Unit, onBannerAction: () -> Unit,
                             onFilter: (DeviceType?) -> Unit, onSelect: (String?) -> Unit)  // detail when state.detail != null
  ```

**Copy and layout:**
- **List screen:**
  - Top bar title `Nearby Bluetooth`, with a subtitle `1 device nearby` or `N devices nearby`.
  - A text button `Pause` (or `Resume` while paused).
  - The banner, if any: a card with title, body and the action button.
  - A row of filter chips: `All`, then `<emoji> <label>` for each option.
  - The list (`LazyColumn` keyed by address; row `testTag` `device-row-<address>`). Each row shows the emoji in a tinted circle, title, subtitle, signal bars + proximity label, and `seenAgo`, with `alpha` applied.
  - `emptyMessage` is centered when there are no rows.
- **Detail screen:**
  - Back button with content description `Back`, and the title.
  - A header with the emoji, type label and `reason`.
  - When `outOfRange`: `Out of range — showing the last thing it broadcast`.
  - Section `What it broadcast`: the facts as label/value pairs (selectable).
  - Section `Raw advertisement`: the hex in monospace.
- **`MainActivity`:**
  - `enableEdgeToEdge()`; `onStart` → `vm.onVisible()`, `onStop` → `vm.onHidden()`.
  - `BackHandler` clears the selection while the detail screen is shown.
  - Banner action by status:
    - NeedsPermission → request `requiredPermissions(SDK_INT)`. If the user denied before and `shouldShowRequestPermissionRationale` is false for all of them, open the app's settings page instead.
    - BluetoothOff → `ACTION_REQUEST_ENABLE`.
    - LocationOff → `Settings.ACTION_LOCATION_SOURCE_SETTINGS`.
    - Error → `vm.retry()`.
    - Paused → `vm.togglePause()`.
  - Every permission or settings result → `vm.refresh()`.

- [ ] **Step 1: Write the failing UI tests** (Robolectric + `createComposeRule`, `@RunWith(AndroidJUnit4::class)`). `SampleStates.kt` builds `ScannerUiState`s directly: three rows (`Buds` headphones `AA:01`, unnamed tracker `AA:02` subtitle `Apple, Inc. · Tracker`, `Unnamed device` `AA:03`), a LocationOff state, a filtered-empty state and a detail.
  - `listShowsCountRowsAndChips`: `3 devices nearby`, `Buds`, `Apple, Inc. · Tracker` and `All` are displayed.
  - `chipCallsFilter`: click `📍 Tracker` → `onFilter` receives `TRACKER`; click `All` → `null`.
  - `rowCallsSelect`: click `Buds` → `onSelect("AA:01")`.
  - `locationBanner`: `Location is off` displayed; click `Open settings` → `onBannerAction` called once (Review Focus 1).
  - `filteredEmpty`: `No watch nearby right now` displayed (Review Focus 4).
  - `detailOutOfRange`: `Out of range — showing the last thing it broadcast` displayed; click the node with content description `Back` → `onBack` called.
- [ ] **Step 2: Run to see them fail.** `./gradlew testDebugUnitTest --tests 'app.btscanner.ui.ScannerScreenTest'`. Expected: compile FAIL.
- [ ] **Step 3: Implement** the theme, screens, `ScannerApp` and the `MainActivity` wiring.
- [ ] **Step 4: Run tests.** Same command. Expected: PASS (6 tests).
- [ ] **Step 5: Screenshots.** `ScreenshotTest` uses `@GraphicsMode(NATIVE)` and `@Config(qualifiers = "w411dp-h891dp-xxhdpi")`, and calls `composeRule.onRoot().captureRoboImage("../docs/screenshots/<name>.png")` for `list-light`, `list-dark` (`+night`), `location-off` and `detail`. Run `./gradlew recordRoborazziDebug`. Expected: four PNGs in `bluetooth-scanner/docs/screenshots/`. Open each and check it shows the intended screen.
- [ ] **Step 6: Full check.** `./gradlew testDebugUnitTest lintDebug assembleDebug`. Expected: `BUILD SUCCESSFUL`.
- [ ] **Step 7: Commit** with "Add device list and detail screens".

---

### Task 10: Release APK and README

**Files:**
- Modify: `bluetooth-scanner/app/build.gradle.kts`. Release build: `isMinifyEnabled = true`, `isShrinkResources = true`, `proguard-android-optimize.txt` + `proguard-rules.pro`, `signingConfig = signingConfigs.getByName("debug")` so it installs without a separate key. `versionCode 1`, `versionName "1.0"`.
- Create: `bluetooth-scanner/README.md`
- Create: `bluetooth-scanner/dist/bluetooth-scanner-1.0.apk` (committed binary)

**README sections:**
- What it does.
- Install: allow "Install unknown apps" for the file manager or browser, then open the APK.
- Permissions and why: Location must be on because Android hides scan results otherwise; the app never reads location.
- Works offline:
  - there is no internet permission, with the `aapt2 dump permissions` command to prove it
  - all lookup tables are bundled
- How types are guessed: the tier order from Tasks 4–5, in plain words.
- Known limits:
  - phones rotate their address about every 15 min, so one can appear twice
  - distance is rough
  - devices that aren't advertising, like connected-only earbuds in your ears, may not show
  - type guesses can be wrong
- Build from source: the SDK install from Task 1, then `./gradlew assembleRelease`.
- Updating the lookup tables: the Task 2 curl + script.
- Signing note: builds from a different machine use a different debug key, so uninstall the old app first.

- [ ] **Step 1: Configure the release build.**
- [ ] **Step 2: Build.** `./gradlew testDebugUnitTest lintRelease assembleRelease`. Expected: `BUILD SUCCESSFUL`, all tests pass, lint 0 errors.
- [ ] **Step 3: Verify the APK.**
  - `aapt2 dump badging app/build/outputs/apk/release/app-release.apk` shows `package: name='app.btscanner'`, `minSdkVersion:'26'`, `targetSdkVersion:'36'` and `application-label:'Bluetooth Scanner'`.
  - `aapt2 dump permissions ... | grep -c INTERNET` prints `0`.
  - `unzip -l ... | grep -c 'assets/.*\.tsv'` prints `4`.
  - `apksigner verify` (build-tools 36.0.0) exits 0.
- [ ] **Step 4: Copy** the APK to `bluetooth-scanner/dist/bluetooth-scanner-1.0.apk` and write the README.
- [ ] **Step 5: Commit** with "Add release build, README and installable APK".
