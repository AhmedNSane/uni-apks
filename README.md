<div align="center">
<a href="#features"><img src="https://readme-typing-svg.demolab.com/?font=Google+Sans&size=25&pause=1000&color=4500FF&center=true&vCenter=true&random=false&width=550&lines=%F0%9F%93%A6+Pre-built+APKs+from+various+patch+sources" alt="Pre-built APKs from various patch sources"></a>

[![Build Status](https://img.shields.io/github/actions/workflow/status/AhmedNSane/uni-apks/ci.yml?style=flat-square&logo=githubactions&logoColor=%23FFFFFF&label=Build%20Status&color=%234500FF)](https://github.com/AhmedNSane/uni-apks/actions/workflows/ci.yml)   [![Python 3.14](https://img.shields.io/badge/Python-3.14+-4500FF?style=flat-square&logo=python&logoColor=%23FFFFFF)](https://www.python.org/downloads/)   [![Telegram](https://img.shields.io/badge/Telegram-Channel-4500FF?style=flat-square&logo=telegram&logoColor=%23FFFFFF)](https://t.me/uni_apks)
<br>
[![Downloads](https://img.shields.io/github/downloads/AhmedNSane/uni-apks/total?style=flat-square&logo=simpleanalytics&logoColor=%23FFFFFF&label=Downloads&color=%234500FF)](https://github.com/AhmedNSane/uni-apks/blob/main/configs/README.md)   [![Views](https://hitscounter.dev/api/hit?url=https%3A%2F%2Fgithub.com%2Fkrvstek%2Funi-apks&label=Views&icon=eye-fill&color=%234500ff&message=&style=flat-square&tz=Europe%2FWarsaw)](https://github.com/AhmedNSane/uni-apks/blob/main/configs/README.md)
<br>

Here you can download and use applications selected for this repository, which are enhanced with many functionalities that will certainly be useful to you.
</div>

## 🔥 Features

- 🛑 **Ad-blocking:** blocks all types of ads (who needs them anyway?).
- 🚀 **Enhanced features:** squeezes more out of the app.
- ⭐ **Customization:** personalize the app to fit your needs.
- 💉 **Optimization:** optimized APKs for performance and size.
- 🔒 **Persistent:** patched app won't be updated or overwritten by Play Store.
- 🔄 **Auto-updates:** supports automatic updates through [Obtainium](https://github.com/ImranR98/Obtainium) using individual configs (see [available brands & apps](configs/README.md)).
- ✨ **And much more!**

## 📋 Supported Brands & Apps

See [configs/README.md](configs/README.md) for the full list of brands, apps, releases, and Obtainium import configs.

> [!NOTE]
> This fork targets **`armeabi-v7a`** (32-bit ARM). GitHub Actions checks for patch releases every six hours.

## Automatic updates

- [Upstream sync](https://github.com/AhmedNSane/uni-apks/actions/workflows/sync.yml) runs at 02:43 and 14:43 UTC. It merges krvstek/uni-apks main while retaining this fork’s GitHub settings, workflows, global configuration and customized README files. Conflicts elsewhere stop the sync. Check the Actions log before resolving them.
- A build-related difference from the last published Morphe tag triggers a complete rebuild. To retry manually, use **Run workflow** and select the full rebuild option.
- [Patch checks](https://github.com/AhmedNSane/uni-apks/actions/workflows/ci.yml) run at 00:17, 06:17, 12:17 and 18:17 UTC. Builds follow upstream patch compatibility and may use an older YouTube version.
- A separate release job checks the APK set, signs it and verifies the certificate and ABI before publication. Upstream code can change the contents of automatically signed APKs. The signing job does not check out or run the upstream build scripts.
- Install only from [Releases](https://github.com/AhmedNSane/uni-apks/releases). Intermediate Actions artifacts are not signed with this fork’s release key.

## Morphe for YouTube

[Import stable YouTube into Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22app.morphe.android.youtube%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FAhmedNSane%2Funi-apks%22%2C%22author%22%3A%22AhmedNSane%22%2C%22name%22%3A%22YouTube%22%2C%22preferredApkIndex%22%3A0%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3Afalse%2C%5C%22fallbackToOlderReleases%5C%22%3Atrue%2C%5C%22filterReleaseTitlesByRegEx%5C%22%3A%5C%22-morphe%24%5C%22%2C%5C%22filterReleaseNotesByRegEx%5C%22%3A%5C%22%5C%22%2C%5C%22verifyLatestTag%5C%22%3Afalse%2C%5C%22sortMethodChoice%5C%22%3A%5C%22date%5C%22%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Afalse%2C%5C%22releaseTitleAsVersion%5C%22%3Afalse%2C%5C%22trackOnly%5C%22%3Afalse%2C%5C%22versionExtractionRegEx%5C%22%3A%5C%22%5C%22%2C%5C%22matchGroupToUse%5C%22%3A%5C%22%5C%22%2C%5C%22versionDetection%5C%22%3Afalse%2C%5C%22releaseDateAsVersion%5C%22%3Afalse%2C%5C%22useVersionCodeAsOSVersion%5C%22%3Afalse%2C%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eyoutube-morphe-v.%2A-armeabi-v7a%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22invertAPKFilter%5C%22%3Afalse%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22appName%5C%22%3A%5C%22YouTube%5C%22%2C%5C%22appAuthor%5C%22%3A%5C%22%5C%22%2C%5C%22shizukuPretendToBeGooglePlay%5C%22%3Afalse%2C%5C%22allowInsecure%5C%22%3Afalse%2C%5C%22exemptFromBackgroundUpdates%5C%22%3Afalse%2C%5C%22skipUpdateNotifications%5C%22%3Afalse%2C%5C%22about%5C%22%3A%5C%22%5C%22%2C%5C%22refreshBeforeDownload%5C%22%3Afalse%2C%5C%22includeZips%5C%22%3Afalse%2C%5C%22zippedApkFilterRegEx%5C%22%3A%5C%22%5C%22%2C%5C%22dontSortReleasesList%5C%22%3Afalse%2C%5C%22github-creds%5C%22%3A%5C%22%5C%22%2C%5C%22allowedSigningCertHashes%5C%22%3A%5C%224f4d3e0c1c35c37dc5fb3ca5ac9250ab155be2c155ac674fb9c3d80768dc3dea%5C%22%7D%22%2C%22overrideSource%22%3A%22GitHub%22%7D)

Open this link on Android with Obtainium installed. The configuration selects stable ARMv7 YouTube releases from this fork and checks the signing certificate on supported versions of Obtainium.

## Verifying downloads

GitHub Actions signs release APKs with a private key specific to this fork. Local builds using the bundled test key will have a different signature. The release certificate SHA-256 fingerprint is

```text
4f4d3e0c1c35c37dc5fb3ca5ac9250ab155be2c155ac674fb9c3d80768dc3dea
```

## 📚 Documentation & Contributing

For full configuration reference, setup and contributing guide, see [CONTRIBUTING.md](CONTRIBUTING.md).

## ⚖️ License & Copyright

**Copyright (C) 2026 krvstek**

This project is open-source and distributed under the **GNU GPLv3** license. You are free to use, modify, and redistribute this software, but you **must** keep the original copyright notices intact.

- 📄 **Full license:** See the [LICENSE](LICENSE) file.
- 👥 **Contributors:** See the [AUTHORS](AUTHORS) file for the full list of copyright holders.
- 🎨 **Assets:** Base icon designs by [kazimmt](https://github.com/kazimmt). Modified for this project. See [configs/morphe/assets/README.md](configs/morphe/assets/README.md) for details.
- 🔗 **Canonical source:** [github.com/AhmedNSane/uni-apks](https://github.com/AhmedNSane/uni-apks)

## ⚠️ Disclaimer

- This project is **not affiliated with Morphe or any other patch or tool creators mentioned here**, and is intended for educational & personal use only.
- All builds are done using **publicly available tools**. This repository simply automates the process for convenience.
- Everything happens through the **public GitHub Actions** to ensure security and transparency. For maximum security, you can always build the applications yourself using the provided source code or official methods.
- The build code is a **complete Python rewrite** based on an adaptation that was first implemented by *[j-hc](https://github.com/j-hc)*. All credits go to him for laying down the initial foundation.
- This repository only provides pre-built APKs. If a build fails due to upstream app or patch changes, please report it to the patch creators or wait for an update.

---

<p align="center"><i>Maintained with ❤️ by <a href="https://github.com/krvstek">krvstek</a></i></p>
