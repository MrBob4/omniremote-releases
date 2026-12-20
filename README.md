# OmniRemote Pro â€” Official Windows Releases

Official public distribution repository for the **OmniRemote Pro** Windows Companion Host installer (`OmniRemoteProSetup.exe`).

- **Website & Setup Guide:** https://remote.bobwill.me
- **Latest Download:** https://github.com/MrBob4/omniremote-releases/releases/latest/download/OmniRemoteProSetup.exe
- **Support:** support@bobwill.me
- **Privacy Policy:** https://remote.bobwill.me/privacy
- **Terms of Use:** https://remote.bobwill.me/terms

## Verifying Download Integrity
Each release includes an accompanying `OmniRemoteProSetup.exe.sha256` file. In PowerShell:

```powershell
Get-FileHash .\OmniRemoteProSetup.exe -Algorithm SHA256
```

## Windows SmartScreen Note
If Windows Defender SmartScreen shows *"Windows protected your PC"* for an independently distributed build, verify the SHA-256 hash above and click **More info â†’ Run anyway**.
