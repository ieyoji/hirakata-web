# Flaticon icon attribution — Session 80, Milestone 8.3

The Beranda hub icons (Belajar / Latihan / Mini Game) and the streak flame
come from Flaticon, NOT Material Icons (Faro, 2026-12-02 14:42 WIB), in a
soft flat 2.5D style (Faro, 2026-12-02 14:44 WIB). All four are Flaticon
FREE license: PNG downloads, commercial use allowed WITH attribution.
Nothing here is Premium-only, and nothing was paid for.

Each icon is recoloured to the theme variant by
`tools/recolour_flaticon_icons.py` (hue rotation onto the variant accent:
blue #00A8E9 / pink #FF6589; the streak flame is desaturated grey when the
streak is 0 / reset). The original downloads are kept in
`tools/flaticon_sources/`; the generated variant assets are the
`icon_*_blue.png` / `icon_*_pink.png` / `icon_flame_grey.png` files in
this directory. The in-app credit (Setelan > Info aplikasi) lists the
same icons.

## Icons

| Slot | Icon | Flaticon page | Author | Pack | Style | Source file | Generated assets |
|---|---|---|---|---|---|---|---|
| Belajar | Book | https://www.flaticon.com/free-icon/book_10433048 | Karyative | School And Learning | Karyative Color Fill | tools/flaticon_sources/flaticon_book_10433048.png | icon_book_blue.png, icon_book_pink.png |
| Latihan | 3d target | https://www.flaticon.com/free-icon/3d-target_10473571 | Magnific | Miscellany 3D | 3D Color | tools/flaticon_sources/flaticon_target_10473571.png | icon_target_blue.png, icon_target_pink.png |
| Mini Game | 3d joystick | https://www.flaticon.com/free-icon/3d-joystick_10473421 | Magnific | Miscellany 3D | 3D Color | tools/flaticon_sources/flaticon_gamepad_10473421.png | icon_gamepad_blue.png, icon_gamepad_pink.png |
| Streak | 3d fire | https://www.flaticon.com/free-icon/3d-fire_10473357 | Magnific | Miscellany 3D | 3D Color | tools/flaticon_sources/flaticon_flame_10473357.png | icon_flame_blue.png, icon_flame_pink.png, icon_flame_grey.png |

## Authors — CONFIRMED 2026-12-02 15:23 WIB

The author names were confirmed by the parent opening all four
Flaticon pages above in the live browser (no download, login or
payment). Do not change them without re-checking the pages.

| Icon | Author | Credit line |
|---|---|---|
| Book (10433048) | Karyative | designed by Karyative from Flaticon |
| 3d target (10473571) | Magnific | designed by Magnific from Flaticon |
| 3d joystick (10473421) | Magnific | designed by Magnific from Flaticon |
| 3d fire (10473357) | Magnific | designed by Magnific from Flaticon |

The same confirmed names are in the `settingsFlaticonCreditDetail`
strings in `lib/l10n/app_id.arb` / `app_en.arb` (shown in Setelan >
Info aplikasi).

## Style notes (Session 80, for Faro's verdict)

- The target, joystick and flame are the same glossy soft-3D family
  (Flaticon ID cluster 10473). The book is NOT from that family: no
  free glossy-3D book was found in the pack after searching Flaticon
  ("3d book", "3d study", "3d education", "3d notebook"), so the
  Belajar book is a flat-vector open book from a different pack,
  used as a clearly-flagged placeholder. Faro can judge it on his
  phone and pick a replacement, or keep it.
- Recolour side effects of the hue rotation (minor, by design):
  the pink book's thin text lines turn green (orange lines +120 deg),
  the blue flame's core turns violet (yellow core -162 deg). The
  main masses land on the variant accent in all cases.
- No heart icon is used: the Dukung Kami card keeps the
  `mascots_heart.png` image (both mascots holding a heart).

## License

Flaticon Free License — free for commercial use with attribution
("designed by {Author} from Flaticon"). Icons were downloaded as PNG
only; no SVG/EPS and no Premium content was used.
