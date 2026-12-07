# NetGuard Automated Self-Build

> **Important Note — Please Read First**
>
> This repository is **not** meant to encourage bypassing developer monetization or taking advantage of open-source creators.
>
> I built this automated workflow solely because I currently don't have the money to purchase the Pro features. As soon as I am in a position to pay, I plan to switch back to the official release and support the developer directly.
>
> **If you are using this repository or its builds, please do the same.** Whenever you have something to spare, pay for the official version or donate to the creators, developers, and maintainers of the open-source projects you rely on. That is how we, as users, show genuine appreciation for the time and effort that goes into building and maintaining free software.

---

## Support the Original Project

All credit for NetGuard belongs entirely to **Marcel Bokhorst (M66B)** and the project's contributors.

- **Official Repository:** [M66B/NetGuard](https://github.com/M66B/NetGuard)
- **Official Releases:** [GitHub Releases](https://github.com/M66B/NetGuard/releases) | [Google Play Store](https://play.google.com/store/apps/details?id=eu.faircode.netguard)
- **License:** [GNU General Public License v3.0 (GPL-3.0)](https://github.com/M66B/NetGuard/blob/master/LICENSE)

If you can afford the small one-time fee for the Pro features, please skip this repo and get the official build instead.

---

## What This Repository Does

This repository contains a GitHub Actions workflow (`.github/workflows/build.yml`) that:

1. Checks `M66B/NetGuard` daily for new releases.
2. Clones the latest upstream release tag.
3. Compiles and signs a personal APK from source under the terms of the GPL-3.0 license.
4. Publishes the signed APK to this repository's Releases page.

No upstream source code is redistributed directly in this repository—everything is pulled and built directly from the official `M66B/NetGuard` release tags at build time.
