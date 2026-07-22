# Omen Chain Cipher — Gameplay Fact Card

> Reference card for App Store review. All facts are extracted from source code (`DOScenes.m`, `DOQuestion.m`, `ViewController.m`, `AppDelegate.m`, `Info.plist`, `project.yml`).

## App Identity

| Field | Value |
|---|---|
| App Name | Omen Chain Cipher |
| Display Name | Omen Chain Cipher |
| Bundle ID | com.rosewood.omenchaincipher.game |
| Version | 1.0.0 |
| Build | 1 |
| Category | Games |
| Primary Framework | SpriteKit (Objective-C) |
| Deployment Target | iOS 15.0 |
| Device Family | iPhone only (`TARGETED_DEVICE_FAMILY: "1"`) |
| Orientation | Portrait only |
| Encryption | `ITSAppUsesNonExemptEncryption: NO` |

## Core Gameplay Loop

1. Main menu offers three actions: **ENTER SANCTUARY** (continue at highest unlocked level), **LEVELS** (level select, 5 pages of 10 levels), **SETTINGS** (audio toggles, version label).
2. Inside a ritual, the player sees a visitor's question, background, and 5 sealed omen stones on the altar.
3. The player taps each stone to reveal its clue. Each clue describes a link between two adjacent elements in the hidden order.
4. The player taps elements at the bottom (Ember, Vessel, Iron, Dawn, Tide, Crown, Dust) to build their sequence, left to right.
5. When all stones are revealed and the sequence is complete, the player taps **CHECK ORDER**. A correct order unlocks the next ritual (up to level 50).

## Units / Characters

There are no characters. The interactive units are **omen stones** with 5 symbols:

| Symbol | Clue Tint Color |
|---|---|
| cup | Teal (60, 132, 125) |
| sword | Red (158, 75, 68) |
| star | Gold (177, 131, 55) |
| spiral | Blue (78, 103, 151) |
| broken | Purple (126, 79, 112) |

A stone's symbol is determined by `(level + clueIndex) % 5`, so the same slot may show different symbols across levels.

## Elements

Seven named elements appear as choices:

| Index | Name |
|---|---|
| 0 | EMBER |
| 1 | VESSEL |
| 2 | IRON |
| 3 | DAWN |
| 4 | TIDE |
| 5 | CROWN |
| 6 | DUST |

The number of available elements scales with level: 4 (levels 1-3), 5 (levels 4-10), 6 (levels 11-30), 7 (levels 31-50).

## Level Progression

50 levels split into 5 chapters of 10 levels each. Element count and sequence length scale per chapter:

| Chapter | Levels | City | Elements | Seq Length | Time Limit |
|---|---|---|---|---|---|
| 1 | 1-10 | Megara | 4-5 | 2-3 | 60s |
| 2 | 11-20 | Corinth | 6 | 4 | 90s |
| 3 | 21-30 | Thebes | 6 | 5 | 120s |
| 4 | 31-40 | Athens | 7 | 5 | 90s |
| 5 | 41-50 | Sparta | 7 | 6-7 | 60s |

Levels 1-3 show a **tutorial guide** with glowing markers indicating which stone to tap and which element to choose. The tutorial can be dismissed naturally by completing the ritual. From level 4 onward, no guides appear.

Level select (`DOLevelSelectScene`) shows 5 pages of 10 levels each. Locked levels (level number > `DOUnlockedLevel`) appear greyed out and cannot be entered.

## Scoring

There is no score, points, or leaderboard. The only persistent state is `DOUnlockedLevel` (highest unlocked level, 1-50) stored in `NSUserDefaults`. Completing a ritual sets `DOUnlockedLevel = max(current, level + 1)`.

## Mechanics

- **Reveal**: Tapping a sealed stone reveals its clue text and changes its color tint. Each clue contains a description and a "supports" link showing which elements are adjacent in the chain.
- **Build order**: Tapping an element button appends it to the selected sequence (left to right). Each element can only be used once. Use **CLEAR ORDER** to reset.
- **Check Order**: Tapping CHECK ORDER compares the selected sequence to the correct sequence. If exact match → success overlay ("FAVORABLE OMEN"); otherwise → fail overlay ("MISREAD OMEN").
- **Timer**: Each ritual has a time limit (60-120 seconds). When the timer reaches 0, the ritual ends with "THE HOURGLASS IS EMPTY" overlay. Timer turns red at ≤10 seconds.
- **Pause**: A pause button (II) in the top-right opens an overlay with Resume / Restart / Menu.
- **Outcome types**: Success (exact order match), Misread (wrong order), Timeout (timer expired).

## Monetization

- **No In-App Purchases**. `Info.plist` declares no IAP entitlements.
- **No advertising**. No SDKs integrated; no network calls anywhere in source.
- **No subscriptions, no gacha, no currency**.

## Data Collection

- **No analytics, no tracking, no telemetry**. No `ATTrackingManager`, no `SKAdNetwork`, no third-party SDKs.
- **No network calls**. No `NSURLSession`, `URLSession`, or socket usage anywhere in source.
- **No account, no sign-in**. The app launches directly into the game.
- **Local state**: Only `NSUserDefaults` keys `DOUnlockedLevel`, `DOMusicOn`, `DOSoundOn`. All stored on-device.
- **No motion, location, camera, or microphone** usage. `Info.plist` declares no usage descriptions for any of these.

## Audio

- The Settings menu offers **Music** and **Sound Effects** toggles stored in `NSUserDefaults` (`DOMusicOn`, `DOSoundOn`).
- No actual audio playback code is present. The toggles only persist a boolean; no `AVAudioPlayer`, `AVAudioSession`, or `SKAction playSoundFileNamed:` calls are made. The game is silent.

## Template Residue Check

| Check | Status |
|---|---|
| References to "Template", "Sample", "Demo", "Placeholder" in user-visible strings | None found |
| Unused template files | None found |
| Hardcoded test levels or debug-only scenes reachable in release | None — debug flags (`--debug-level=N`, `--debug-scene=levels`) are only readable via `NSProcessInfo.processInfo.arguments`, which is empty in normal app launches |
| Leftover `NSLog` statements printing internal state | None |
| Default SpriteKit `GameScene.sks` files | None — scenes are built programmatically |
| Unused asset catalog imagesets | None — only `home_background`, `game_background`, `omen_stone`, `omen_stone_*` imagesets exist, all referenced |
| Hardcoded URLs / API endpoints | None |
| Debug-only buttons reachable in UI | None |

## Debug UI Status

| Setting | Value | Location |
|---|---|---|
| `SKView.showsFPS` | Not set (defaults to `NO`) | `ViewController.m` |
| `SKView.showsNodeCount` | Not set (defaults to `NO`) | `ViewController.m` |
| `SKView.showsDrawCount` | Not set (defaults to `NO`) | `ViewController.m` |
| `SKView.showsQuadCount` | Not set (defaults to `NO`) | `ViewController.m` |
| `SKView.showsPhysics` | Not set (defaults to `NO`) | `ViewController.m` |
| `SKView.showsFields` | Not set (defaults to `NO`) | `ViewController.m` |

Only `ignoresSiblingOrder = YES` is explicitly set on the `SKView` (a performance optimization, not a debug indicator). No FPS / node count / physics debug overlays are visible in release.

## Build Configuration

| Setting | Value |
|---|---|
| `DEVELOPMENT_TEAM` | `7ZR52UNP43` (set at both project and target level) |
| `CODE_SIGN_STYLE` | Automatic |
| `TARGETED_DEVICE_FAMILY` | `"1"` (iPhone only) |
| `IPHONEOS_DEPLOYMENT_TARGET` | 15.0 |
| `ENABLE_BITCODE` | NO |
| `GENERATE_INFOPLIST_FILE` | NO (custom `Info.plist`) |
| `ASSETCATALOG_COMPILER_APPICON_NAME` | AppIcon |
| `INFOPLIST_KEY_UIRequiredDeviceCapabilities` | arm64 |
| `INFOPLIST_KEY_ITSAppUsesNonExemptEncryption` | NO |
| `INFOPLIST_KEY_UIRequiresFullScreen` | YES |
| `INFOPLIST_KEY_CFBundleDisplayName` | Omen Chain Cipher |
| `INFOPLIST_KEY_LSApplicationCategoryType` | public.app-category.games |

## App Icon

- AppIcon.appiconset contains only iPhone icons: 20x20 (@2x, @3x), 29x29 (@2x, @3x), 40x40 (@2x, @3x), 60x60 (@2x, @3x), and `ios-marketing` (1024x1024).
- No iPad icons (matches `TARGETED_DEVICE_FAMILY: "1"`).
- 1024x1024 marketing icon has no alpha channel (verified: RGB mode, solid background).

## Launch Screen

- `LaunchScreen.storyboard` with root tag `<document>` (lowercase d, as required).
- Solid background color `(20, 22, 30)` matching the in-game altar background.
- Centered title "OMEN CHAIN CIPHER" in gold `(255, 216, 137)` and subtitle "Read the signs. Build the order." in cream `(235, 214, 192)`.
- No image assets referenced (avoids asset-loading timing issues on launch).

## Privacy Posture

| Item | Status |
|---|---|
| Offline-only | Yes — no network code |
| Account required | No |
| Sign-in required | No |
| Third-party SDKs | None |
| Analytics | None |
| Tracking | None |
| Ads | None |
| IAP | None |
| Push notifications | None |
| Motion / Location / Camera / Mic | None |
| Children's privacy | Suitable for all ages; no personal data collected |
