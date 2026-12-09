# ALIKA AI — Official Release Binaries & Checksums (`v1.0.4`)

Official binary release archive for **ALIKA AI**, a local-first multimodal voice & vision companion for **Windows 10 / 11** and **Android 7.0+ (`minSdk 24`, `targetSdk 36`)** built by **karan (Karan Gautam)**.

- **Official Hub & Documentation:** https://alika-ai.vercel.app/
- **Microsoft Store (`Alika AI - Assistant`):** https://apps.microsoft.com/detail/9ND5HLW95F8M
- **Main Source/Docs & Issue Tracker:** https://github.com/karansankhwar09-tech/alika-ai-web
- **Security Policy & Vulnerability Contact:** [`SECURITY.md`](https://github.com/karansankhwar09-tech/alika-ai-web/blob/main/SECURITY.md) (`karansankhwar09@gmail.com`)

## Verified `v1.0.4` Artifacts

| Platform | Asset / Channel | Exact Size | SHA-256 Digest |
|---|---|---|---|
| **Windows 10/11 (Recommended)** | [Microsoft Store (`9ND5HLW95F8M`)](https://apps.microsoft.com/detail/9ND5HLW95F8M) | MSIX Package | Store-signed |
| **Windows 10/11 Direct** | `Alika.AI.Setup.exe` | `345,446,888 B` (`~329 MB`) | `72dafc0b90ff177e65c1bdf915537d44468de2744b9c2560e634549dc4ea2df7` |
| **Android `com.alika.android`** | `ALIKA.apk` *(matches Vercel `ALIKA-AI-v1.0.4.apk`)* | `6,643,460 B` (`~6.34 MB`) | `b00f934c9ed45baf813356210a5a49131336642877b3f28ea20c2f993b911db9` |

Verify downloaded installers before running:

```powershell
# Windows
Get-FileHash .\Alika.AI.Setup.exe -Algorithm SHA256
```

```bash
# Android APK
sha256sum ALIKA.apk
```
