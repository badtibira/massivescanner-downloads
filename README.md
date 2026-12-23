# MassiveScanner downloads

MassiveScanner is a Windows app that scans and maps your local network. This repository holds the installers only.

**[Download MassiveScanner 0.6.0](https://github.com/badtibira/massivescanner-downloads/raw/main/MassiveScanner-Setup-0.6.0.exe)** (latest version, 64-bit Windows, 8.3 MB)

New in 0.6.0: a Find MAC tab that finds a device by all or part of its MAC address in every saved scan.

Older versions:

- [MassiveScanner 0.5.2](https://github.com/badtibira/massivescanner-downloads/raw/main/MassiveScanner-Setup-0.5.2.exe) (8.3 MB)
- [MassiveScanner 0.3.0](https://github.com/badtibira/massivescanner-downloads/raw/main/MassiveScanner-Setup-0.3.0.exe) (7.3 MB)

The installers are not code-signed, so Windows SmartScreen may warn you when you run them. To check your download, compare its SHA-256 in PowerShell with `Get-FileHash`:

```
ee1c79707014436051e13d3d5b3da3de2a8d6f7b9bd23f046678a2b71131ccb2  MassiveScanner-Setup-0.6.0.exe
130e9dc235268028b2c1059943d22aeab4fb7d2f1392a8ced27f6f2e311315de  MassiveScanner-Setup-0.5.2.exe
abcdc304f0b1136a85b3257a15bf9b59dc1478aabbd9e6ba96fe34f796acc725  MassiveScanner-Setup-0.3.0.exe
```

Only scan networks you own or have permission to scan.
