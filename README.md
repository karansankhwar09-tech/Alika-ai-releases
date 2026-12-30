# ALIKA AI — Official Release Binaries & Checksums (`v2.0.1`)

Official binary release archive for **ALIKA AI** (`v2.0.1`, December 2026), a local-first multimodal voice & vision companion for **Windows 10 / 11** and **Android 7.0+ (`minSdk 24`, `targetSdk 36`)** built by **karan (Karan Gautam)**.

- **Official Hub & Documentation:** https://alika-ai.vercel.app/
- **Microsoft Store (`Alika AI - Assistant`):** https://apps.microsoft.com/detail/9ND5HLW95F8M
- **Main Source/Docs & Issue Tracker:** https://github.com/karansankhwar09-tech/alika-ai-web
- **Security Policy & Vulnerability Contact:** [`SECURITY.md`](https://github.com/karansankhwar09-tech/alika-ai-web/blob/main/SECURITY.md) (`contact.alikai@gmail.com` · Developer: `karansankhwar09@gmail.com`)

## Verified `v2.0.1` Artifacts

| Platform | Asset / Channel | Exact Size | SHA-256 Digest |
|---|---|---|---|
| **Windows 10/11 (Recommended)** | [Microsoft Store (`9ND5HLW95F8M`)](https://apps.microsoft.com/detail/9ND5HLW95F8M) (`Alika AI - Assistant` `.appx`) | `248.27 MB` | `75c5b19fbc8919c6dd21d9f14c83628981b0bd3f4c6d7c352bc1b26a9928a7aa` |
| **Windows 10/11 Direct** | [`Alika.AI.Setup.exe`](https://github.com/karansankhwar09-tech/Alika-ai-releases/releases/download/v2.0.1/Alika.AI.Setup.exe) (`Alika AI Setup 2.0.1.exe`) | `327,690,176 B` (`312.51 MB`) | `caa41aaad7fe5bf97edc4798d0a0a1b373a6d35d0e285420284153b159d6984f` |
| **Android `com.alika.android`** | [`ALIKA.apk`](https://github.com/karansankhwar09-tech/Alika-ai-releases/releases/download/v2.0.1/ALIKA.apk) *(matches Vercel `ALIKA-AI-v2.0.1.apk`)* | `6,689,342 B` (`6.38 MB`) | `75300100f6fc16ed2bcdbc3180144739cfd852906bcc9e908c9f28f4b9538b1b` |

Verify downloaded installers before running:

```powershell
# Windows
Get-FileHash .\Alika.AI.Setup.exe -Algorithm SHA256
```

```bash
# Android APK
sha256sum ALIKA.apk
```
