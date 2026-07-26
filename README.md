# Athar mushaf fonts

Per-page QCF mushaf fonts used by the [Athar](https://github.com/ahmedmostafa147/Ather)
app (تطبيق أثر).

This repository holds **assets only** — no source code. The 604 font files
(one per mushaf page) live on the
[`mushaf-fonts-v1`](../../releases/tag/mushaf-fonts-v1) release rather than in
git, and the app downloads each page's font on demand and caches it on device.

They are published separately, and publicly, for one reason: release assets on
a private repository return `404` to unauthenticated clients, and the app
fetches these without credentials.

## Fonts

The QCF (Quranic Complex Font) page fonts originate from the King Fahd Glorious
Quran Printing Complex, redistributed here via the
[qcf_quran_plus](https://pub.dev/packages/qcf_quran_plus) package. They are not
the work of this project.

## Updating

From the app repository:

```
pwsh -File tool/publish_mushaf_fonts.ps1
```
