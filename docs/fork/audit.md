# Security audit of RuneMobile (for this private fork)

**Audited:** audaro/RuneMobile at `7647069` (release 0.10.3, 27 Nov 2026), imported into rairair1/RuneMobile.
**Base:** RuneLite at upstream commit `9af7b54` (25 Nov 2026, game revision 243, RuneLite 1.13.8/1.13.9-SNAPSHOT).
**Method:** static review of the code RuneMobile adds or changes on top of RuneLite: 881 files, about 173k added
lines. The account-sensitive paths were read closely; the GPU, rendering and UI code was only scanned for network
access and code loading. Nothing was run on a device. Upstream RuneLite itself was not re-audited.

## Verdict

No sign of credential theft, telemetry, hidden servers or remote control. The code is careful about secrets, and
better than most hobby projects: OAuth state and nonce checks, redacted logs, encrypted token file, pinned signatures
on updates. The remaining risks are about **who you have to trust** and **what Jagex can see**, not about the code
stealing your login:

1. Every Jagex login impersonates the official Jagex Launcher (finding 1). This is the main ban signal.
2. Whoever holds the game-update signing key can run new code on your phone at any time (finding 3). In this fork
   that must become our own key.
3. The Java runtime is a prebuilt, patched third-party binary (finding 4).

## Findings

### 1. Login impersonates the Jagex Launcher (high, ban risk; not a credential leak)
`ios/app/RuneMobile/JagexLoginViewController.m` signs in through Jagex's real login page, using Jagex's own OAuth
client ID (`1fddee4e-…`, the launcher's game-session consent client), and calls the game-session API with the
**official Mac Jagex Launcher's User-Agent** (`JagexLauncher/2.4.4`), because Cloudflare in front of that API checks
it. Jagex can tell this traffic apart from the real launcher if it chooses to (TLS fingerprint, iOS IP and device
patterns, the in-game client being a non-desktop JVM). Community Linux launchers use the same client ID, but that
doesn't make it approved.

What is done right: the page is Jagex's own, in a WKWebView with a **non-persistent** data store and **no injected
scripts or JavaScript calls**, so the app cannot read your password. The redirect is checked against the request's
`state` and the token's `nonce`. Logging is redacted, and `NSLog` is compiled out of release builds.

### 2. Token storage (low)
After login the app keeps only the **game session ID and the chosen character** in
`Library/Application Support/tokens.json` (no password, no access or refresh token). It is written with
`NSDataWritingFileProtectionComplete`, so it is encrypted while the phone is locked, and the Files app and USB file
sharing are deliberately turned off. However, the file **is included in iCloud and computer backups** (only the
game-update folder is excluded), so a backup restored to another device would carry the session.
*Fix:* move it to the Keychain with `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`, or exclude it from backups.

### 3. Over-the-air game updates can change the code you run (medium; becomes ours to manage)
`RMGameUpdate.m` downloads `client-shaded.jar`, `client-rlhd.jar` and `probes.jar` from
`github.com/audaro/runemobile/releases/download/game-update/`. Verification is strong: an ECDSA P-256 signature
against two keys pinned in the app, rejection of older revisions (replay) and expired manifests, a set bound to the
exact app build, a size and SHA-256 per jar, fixed file names only, no native code. But a signed set is arbitrary
Java code that runs with full access to your game session. **Whoever holds the private key can push anything.** In
upstream that is the maintainer, and the key lives on their Mac, never in CI (good practice). In this fork we must
replace the pins with our own keys and the URL with our own location, or turn the feature off.

The jars themselves are RuneLite's own published injected client (`net.runelite:injected-client`, built and
hosted by RuneLite) plus the fork's client code. The maintainer does not patch Jagex's game code themselves.

### 4. The Java runtime is a third-party binary (medium, supply chain)
`ios/dev-tools/JRE21-INVENTORY.md`: OpenJDK 21.0.8 for iOS arm64 is downloaded from the Amethyst project's own server
(`crystall1ne.dev/cdn/amethyst-ios/jre21-ios-aarch64.zip`), pinned by SHA-256, then **binary-patched** (three
instructions NOP'ed in `libjvm.dylib`) and given a stub `libawt_xawt.dylib`. CI downloads the result from a release
asset (`ios-jre-dep`) and checks its SHA-256. It is not built from source anywhere in this repository. It runs every
line of RuneLite, so a tampered runtime could do anything.
*Options:* keep the pin and accept the trust in Amethyst (whose runtime many Minecraft players use), or rebuild it
from the published OpenJDK mobile build scripts and compare.

### 5. Gradle dependency verification removed (medium, supply chain)
Upstream RuneLite pins the SHA-256 of every build dependency in `gradle/verification-metadata.xml`. RuneMobile
**deleted that file** (458 lines), so a tampered dependency from Maven would no longer fail the build.
*Fix:* regenerate it with `./gradlew --write-verification-metadata sha256 build` and review the diff.

### 6. Upstream RuneLite files changed (low)
17 upstream RuneLite source files are modified, nearly all with small, commented hooks that hand things to the mobile shell
(errors, links, overlays, plugin loading, a Guice override for headless boot). None changes where data is sent. Two
privacy-positive changes: `RuneLiteHeadless` points RuneLite's 10-minute session ping at `127.0.0.1:1` so it sends
nothing, and the app's boot class (`DeviceHeadlessBoot`) starts the client with `--disable-telemetry`. One cosmetic change: the Discord invite in
`runelite.properties` points to the maintainer's server instead of RuneLite's.

### 7. Network destinations (low, matches PRIVACY.md)
Hosts in shipped iOS, Android and client code: `account.jagex.com` and `auth.runescape.com` (login),
`github.com/audaro/runemobile` (game updates), `oldschool.runescape.wiki` and `discord.gg` (links), plus RuneLite's
and Jagex's usual servers through upstream code. The app's only dependencies are Apple frameworks; no analytics or
crash-reporting SDK is present on either platform. Android contains a `NetProbe` that calls `api.ipify.org` and
`google.com`, but only in **debug builds** with a marker file pushed over adb.

### 8. StikDebug JIT script (low)
`ios/app/stikdebug/runelite-jit.js` runs with debugger rights over the app. It only services HotSpot's one
code-cache request (allocate an executable region, return its address) and then detaches. It makes no network calls
and doesn't touch app data. Get it from this repository, not from elsewhere.

### 9. CI and signing (low)
The IPA is ad-hoc signed and re-signed by SideStore or AltStore on your device. Android signing secrets are only
usable on upstream's repository ID. `upstream-sync.yml` deliberately never merges and holds no write token. In this
copy, CI and the 6-hourly check are paused until they are adapted.

## Not covered

- Runtime behaviour: confirm with a network capture of a test session (throwaway account) that only the hosts in
  finding 7 are contacted.
- The GPU and 117 HD code paths, the Android port beyond networking, and upstream RuneLite itself.
- Plugin Hub plugins: third-party code with the same access as on desktop. Install only ones you trust.
