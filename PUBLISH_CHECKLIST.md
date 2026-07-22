# Omen Chain Cipher — Publish Checklist

> Pre-flight and post-flight checklist for the App Store release of Omen Chain Cipher v1.0.0.
> Source of truth: `GAME_RELEASE_WORKFLOW.md` v2.1 (Phase 8 optional, default skipped).

## Game Identity

| Field | Value |
|---|---|
| Game Name | Omen Chain Cipher |
| Display Name | Omen Chain Cipher |
| Bundle ID | com.rosewood.omenchaincipher.game |
| Version | 1.0.0 |
| Build | 1 |
| Category | Games (public.app-category.games) |
| Source Path | `batch-game/OmenChainCipher/` |
| GitHub Repo | `a254791905522/omen-chain-cipher` |
| Vercel URL | `https://omen-chain-cipher.vercel.app` |
| Privacy URL | `https://omen-chain-cipher.vercel.app/privacy.html` |

---

## Phase 1 — Project Audit

- [x] `project.yml` exists and is valid YAML (originally `name: DelphiOracle`, rewritten to `OmenChainCipher`)
- [x] `Info.plist` exists at `DelphiOracleGame/Info.plist`
- [x] `LaunchScreen.storyboard` created with root tag `<document>` (lowercase d)
- [x] `Assets.xcassets/AppIcon.appiconset/Contents.json` exists
- [x] Source files: `AppDelegate.{h,m}`, `ViewController.{h,m}`, `main.m`, `DOScenes.{h,m}`, `DOQuestion.{h,m}`
- [x] No template residue strings in source
- [x] No debug-only scenes reachable without `--debug-*` argv flags
- [x] No `NSLog` statements printing internal state

## Phase 2 — Issue Repair

- [x] `project.yml` rewritten: name `DelphiOracle`→`OmenChainCipher`, target `DelphiOracle`→`OmenChainCipher`, added `DEVELOPMENT_TEAM`, `CODE_SIGN_STYLE`, `INFOPLIST_KEY_*` settings
- [x] `Info.plist` rewritten with `CFBundleIconName`, `UILaunchStoryboardName`, `UIRequiredDeviceCapabilities`, `ITSAppUsesNonExemptEncryption`
- [x] `LaunchScreen.storyboard` created (lowercase `<document>` root, solid background `(20,22,30)`, gold title + cream subtitle)
- [x] AppIcon.appiconset cleaned (iPad icons removed, only iPhone icons remain)
- [x] 1024x1024 marketing icon has no alpha channel (verified: RGB mode)
- [x] Debug UI: `ViewController.m` only sets `ignoresSiblingOrder = YES`
- [x] Deleted `DerivedDataCodex`, `DerivedDataCodexRenamed`, old `DelphiOracle.xcodeproj`

## Phase 3 — ReleaseProject Sync + xcodegen

- [x] `xcodegen generate` runs successfully
- [x] `OmenChainCipher.xcodeproj` generated
- [x] Scheme `OmenChainCipher` exists and builds in Debug

## Phase 4 — Publish Files (9 files in `publish/OmenChainCipher/`)

- [x] `index.html` — landing page following DesertThornKeeper template structure
- [x] `privacy.html` — privacy policy, no Rosewood Game Studio hyperlink (plain text only)
- [x] `keywords.txt` — comma-separated, 95 chars (≤ 100)
- [x] `GAMEPLAY_FACT_CARD.md` — full fact card with all required sections
- [x] `PUBLISH_CHECKLIST.md` — this file
- [x] `appstore-review-text.html` — Format 3 DOM, 20 fields, fact-card block, copyToClipboard script
- [x] `README.md` — release package readme
- [x] `.gitignore` — ignores `.vercel`
- [x] `vercel.json` — `{"cleanUrls": false, "trailingSlash": false}`
- [x] `screenshots_65/` — 5 PNGs (1284x2778 RGB, no alpha)
- [x] `screenshots_55/` — 5 PNGs (1242x2208 RGB, no alpha)

## Phase 5 — Screenshots

- [x] 5 source screenshots exist in `publish/` root:
  - `menu.png` (1206x2622 RGBA) — main menu
  - `game1.png` (1206x2622 RGBA) — level 1 (Megara tutorial, 4 elements)
  - `game2.png` (1206x2622 RGBA) — level 11 (Corinth, 5 elements)
  - `game3.png` (1206x2622 RGBA) — level 31 (Thebes, 6 elements)
  - `game-success.png` (1206x2622 RGBA) — level 45 (Sparta, 7 elements)
- [x] `screenshots_65/` generated: 5 PNGs at 1284x2778 RGB (no alpha)
- [x] `screenshots_55/` generated: 5 PNGs at 1242x2208 RGB (no alpha)
- [x] `index.html` references all 5 screenshots via `screenshots_65/`

## Phase 6 — Archive Build + Export .ipa

- [ ] `OmenChainCipher-Release/` directory created
- [ ] `xcodebuild archive` runs with `DEVELOPMENT_TEAM=7ZR52UNP43 CODE_SIGN_STYLE=Automatic`
- [ ] Output: `** ARCHIVE SUCCEEDED **`
- [ ] `OmenChainCipher.xcarchive` exists at expected path
- [ ] `.app` content verified (Bundle ID, Display Name, Icon Name, etc.)
- [ ] `.ipa` exported to `/tmp/OmenChainCipher-ipa/`

## Phase 7 — GitHub + Vercel Deployment

### GitHub
- [ ] Git repo initialized in `publish/OmenChainCipher/`
- [ ] Remote `origin` set to `https://github.com/a254791905522/omen-chain-cipher.git`
- [ ] `git push` succeeds

### Vercel (REST API)
- [ ] `/tmp/vercel_deploy.py` runs successfully
- [ ] Deployment state: `READY`

### Live Verification
- [ ] `https://omen-chain-cipher.vercel.app/` → HTTP 200
- [ ] `https://omen-chain-cipher.vercel.app/privacy.html` → HTTP 200 (NOT 308)
- [ ] All 5 screenshots return HTTP 200

## Phase 8 — App Store Connect Upload（可选，默认跳过）

- [x] **Phase 8 跳过（默认）** — 用户未明确要求 CLI 上传
- [ ] .xcarchive/.ipa 产物保留待用户手动上传

## Phase 9 — Database Record

- [ ] Login to `rosewood-game-admin.pages.dev` API
- [ ] `POST /api/games` with payload including `name` field
- [ ] 5 screenshots synced to admin-backend
- [ ] 1024x1024 marketing icon synced to admin-backend

## Phase 10 — Final Report (15-point verification)

- [ ] 1. Project Configuration
- [ ] 2. Info.plist Verification
- [ ] 3. App Icon Verification
- [ ] 4. Launch Screen Verification
- [ ] 5. Debug UI
- [ ] 6. Template Residue Scan
- [ ] 7. Screenshot Verification
- [ ] 8. ReleaseProject Sync
- [ ] 9. Publish Files Completeness
- [ ] 10. Archive Build Result
- [ ] 11. .app Content Verification
- [ ] 12. GitHub Push
- [ ] 13. Vercel Live Verification
- [ ] 14. App Store Connect Upload（条件性 — Phase 8 默认跳过）
- [ ] 15. Database Record
