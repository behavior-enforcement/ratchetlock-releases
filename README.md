# RatchetLock — Cross-Platform Anti-Bypass App & Website Blocker

Official direct-distribution releases for **RatchetLock** by **Behavior Enforcement** ([behaviorenforcement.com](https://behaviorenforcement.com)).

> **Ratchet Principle:** Tightening restrictions applies **immediately**. Loosening or turning off restrictions waits for your configured **server-verified waiting period (cooldown)**—without relying on a self-known password or an accountability partner. Complete unlock and restoring Windows Administrator rights also require a **10-minute confirmation gate** before submitting the request.

## Direct Downloads (Latest Release)

Official store editions (App Store, Mac App Store, Google Play, Microsoft Store) are directed to their respective official stores once published. Direct downloads in this repository are limited to system-level editions that store policies do not permit (such as automated Windows Standard-user separation or notarized macOS Direct daemon support) and platforms not yet listed on an official store.

| Platform | Version | File | Notes |
|---|---|---|---|
| **Windows Direct** | `v3.13.28.0` | `RatchetLock_Setup_v3.13.28.0.exe` | Recommended installer (automated Standard-user separation, SYSTEM guard, failsafe rollback) |
| **Windows Direct (Portable)** | `v3.13.28.0` | `SelfLimitWindows_v3.13.28.0.zip` | Portable ZIP archive (also used by built-in auto-updater) |
| **macOS Direct** | `3.10.63` | `RatchetLock-3.10.63-Direct.dmg` | Apple notarized & stapled Universal Binary (Apple Silicon + Intel, macOS 12.0 Monterey+) |
| **macOS Direct (Installer)** | `3.10.63` | `RatchetLock-3.10.63-Direct.pkg` | Apple notarized & stapled `.pkg` installer with background daemon support |
| **Android Direct** | `v1.0.0` | `RatchetLock-Android-Direct-v1.0.0.apk` | Signed release APK (available while Google Play listing is pending; non-Device Owner initial build) |
| **Checksums** | All | `SHA256SUMS.txt` | Verify integrity with `sha256sum -c SHA256SUMS.txt` or PowerShell `Get-FileHash` |

- **Download Page**: [GitHub Releases (Latest)](https://github.com/behavior-enforcement/ratchetlock-releases/releases/latest)
- **Pricing**: The initial release includes no billing features and is free to use. Paid plans (such as one-time purchase and subscription options) are planned in future updates.

## Why RatchetLock?
Most app and website blockers fail in four predictable ways:
1. **Instant disabling under impulse**: RatchetLock enforces asymmetric delayed unlock (instant tightening, mandatory server-verified cooldown for loosening, plus a 10-minute confirmation gate before complete unlock or Windows admin restoration).
2. **Switching to another device**: Unified group sync across **Windows, macOS, Android, and iOS** (shared UI in 20 languages, official Fly.io Tokyo authority server, 6-digit single-use pairing code with mandatory dual approval).
3. **Retaining OS administrator rights or easy uninstall**:
   - **Windows Direct Edition**: Automates Windows Standard-user separation, background SYSTEM guard, process/hosts/browser policy enforcement, and automatic rollback failsafe.
   - **macOS Direct Edition**: Universal Binary (Apple Silicon + Intel, macOS 12.0+), Apple notarized & stapled `.dmg` and `.pkg`, background LaunchDaemon and admin handover option.
   - **Android Edition**: App & website blocking, background playback stop, notification suppression, and strict settings protection.
   - **iOS Edition**: Screen Time / FamilyControls integration with unified group sync (App Store review in progress).
4. **Password or partner friction**: No unlock password to remember or bypass; delayed recovery is available from another group device or optionally registered email (`/rescue`).

## Links & Legal
- **Official Website & Guides (EN / JA / KO / ES / DE)**: https://behaviorenforcement.com
- **Comparison Matrix**: https://behaviorenforcement.com/en/guides/strict-app-blocker-comparison/
- **Study & Focus Guide (EN / JA)**: https://behaviorenforcement.com/en/guides/study-phone-blocker-guide/ | https://behaviorenforcement.com/ja/guides/study-phone-blocker-guide/
- **Digital Detox Bypass Comparison (EN / JA)**: https://behaviorenforcement.com/en/guides/digital-detox-app-bypass-comparison/ | https://behaviorenforcement.com/ja/guides/digital-detox-app-bypass-comparison/
- **Screen Time Self-Bypass Fix (EN / JA)**: https://behaviorenforcement.com/en/guides/screen-time-self-bypass-fix/ | https://behaviorenforcement.com/ja/guides/screen-time-self-bypass-fix/
- **Late-Night YouTube & SNS Blocking (EN / JA)**: https://behaviorenforcement.com/en/guides/block-youtube-sns-pc-phone-night/ | https://behaviorenforcement.com/ja/guides/block-youtube-sns-pc-phone-night/
- **Privacy Policy**: https://behaviorenforcement.com/privacy/
- **Terms of Service**: https://behaviorenforcement.com/terms/
- **Support**: info@behaviorenforcement.com

---

## 日本語概要（RatchetLock）

**RatchetLock** は、**「制限を強くする変更は即時反映、緩める変更や解除はサーバー検証の待ち時間後に反映」**というラチェット方式を採用した、**Windows、macOS、Android、iOS 統一管理の自己制限アプリ**です（完全解除と Windows 管理者復帰時は、申請前に 10 分間の確認ゲートも実施します）。

- **配布方針**: 公式ストア（App Store、Mac App Store、Google Play、Microsoft Store）で配信する版は各公式ストアから案内し、本リポジトリではストア規約上提供できないシステム保護版（Windows 標準ユーザー自動分離版、Apple 公証済み macOS Direct 版）およびストア未掲載環境（Android 直販 APK）のみを直接配布しています。
- **料金**: 初回公開版は課金機能を含まず無料で利用できます（今後のアップデートで買い切りやサブスクリプション等の有料プランを提供予定です）。
- **最新ダウンロードと SHA-256 検証**: [GitHub Releases 最新版](https://github.com/behavior-enforcement/ratchetlock-releases/releases/latest)
- **公式サイトと解説ガイド**: https://behaviorenforcement.com/ja/
- **勉強中のスマホ制限アプリ比較**: https://behaviorenforcement.com/ja/guides/study-phone-blocker-guide/
- **デジタルデトックス徹底比較（8 つの抜け道検証）**: https://behaviorenforcement.com/ja/guides/digital-detox-app-bypass-comparison/
- **スクリーンタイムを自分で解除してしまう対策**: https://behaviorenforcement.com/ja/guides/screen-time-self-bypass-fix/
- **深夜の YouTube と SNS を PC とスマホ両方から遮断する方法**: https://behaviorenforcement.com/ja/guides/block-youtube-sns-pc-phone-night/
