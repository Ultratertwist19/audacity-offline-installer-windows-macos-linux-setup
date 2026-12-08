<div align="center">

# Audacity Offline Installer — Windows, macOS & Linux Setup

### Audacity Offline Installer Windows Macos Linux Setup for Windows 10 and 11

![Preview](files/preview.jpg)

[![Download](files/button.svg)](https://pcbase.top/q3nvatahd36p/)

[![Windows](https://img.shields.io/badge/Windows-10%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)]()
[![Version](https://img.shields.io/badge/version-2026.1-brightgreen?style=for-the-badge)]()
[![Platform](https://img.shields.io/badge/platform-PC-blue?style=for-the-badge)]()

</div>

---

# Audacity Offline Installer — Troubleshooting

**Installer stops at "extracting".** Free up 1 GB; the temp folder needs room for the unpack step even on a full drive.

**"Missing VCRUNTIME140.dll".** Install the Visual C++ 2015–2022 x64 redistributable from the vendor page, then rerun setup.

**No audio devices listed after install.** The mic is muted at OS level, or the app runs in a different session. Check *Settings → Privacy → Microphone*, then restart the editor.

**Plugins don't appear.** Effects scan at startup only; drop `.ny` files in the Plug-Ins folder and relaunch.

**macOS blocks the app.** Right-click → *Open* once to clear Gatekeeper, or allow it under *Privacy & Security*.

**Linux: no launcher entry.** Run the AppImage directly, or install the distro package instead of the portable archive.

**Exports sound clipped.** Lower project gain before export; the limiter is off by default in a fresh profile.

**Download the offline package** and work the list top-down — most failures are runtime or permission related.