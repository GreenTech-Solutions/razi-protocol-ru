> Players: the description, downloads and discussion are on the [mod portal page](https://mods.factorio.com/mod/razi-protocol-ru).

# Razi Protocol: Russian for the mods

Russian translation for the mods of the Razi Protocol modpack that ship no Russian locale or only part of it. Razi Protocol lists this mod as an optional dependency: install it to play the pack in Russian.

## Where the strings come from

Some strings are taken from five Russian translation packs on the mod portal:

| Pack | Version | Author | License |
| --- | --- | --- | --- |
| [russianlocalizationpalnet](https://mods.factorio.com/mod/russianlocalizationpalnet) | 1.0.3 | weydarkend | MIT |
| [ru-planets-and-more](https://mods.factorio.com/mod/ru-planets-and-more) | 1.12.0 | Derneder | MIT |
| [rus-perevod](https://mods.factorio.com/mod/rus-perevod) | 1.11.1 | Severeniys | MIT |
| [RULocale_fromSLL](https://mods.factorio.com/mod/RULocale_fromSLL) | 1.2.0 | S-L-L | The Unlicense |
| [locale_ru](https://mods.factorio.com/mod/locale_ru) | 0.0.19 | KeySiVi | MIT |

At build time, a generated string is included only when neither the mod itself nor Razi Protocol has its own Russian for it, so the packs never replace translations that ship with the mods. Strings that none of the packs cover are translated by hand, and some pack strings are revised by hand. Hand-written strings can also replace a mod's own Russian where it differs from the rest of the pack, like tier names with MK in Latin.

## Files

| File | Contents |
| --- | --- |
| `locale/ru/<pack>--<file>.cfg` | strings from a pack, generated and overwritten on every rebuild |
| `locale/ru/*.cfg` without `--` | hand-written strings. A key lives in one file only: a hand revision of a pack string moves here and the generated entry is removed. They can also replace the mod's own Russian for the same key |

Hidden optional dependencies `(?)` in `info.json` make this mod load after the listed mods whose Russian it completes, so its strings take effect.

Razi Protocol loads after this mod (`? razi-protocol-ru` in its `info.json`), so its own Russian wins over both kinds of strings.

## Checks and releases

Checks and releases run through [factorio-mod-tools](https://github.com/GreenTech-Solutions/factorio-mod-tools) (`.github/workflows/release.yml`). Run `factorio-mod-check` locally before a pull request. A pull request with a release-triggering commit needs a `changes/<name>.<type>` fragment or the `no-notes` label (details in the factorio-mod-tools README). The release workflow writes the version and `changelog.txt`, so do not edit them by hand.

The mod portal page is set from `info.json` and `tools/portal/` on a push to `master` that changes them and after a release (`portal.yml`). The gallery is set on a push that changes it (`gallery.yml`).

A wrong or missing translation: [open an issue](https://github.com/GreenTech-Solutions/razi-protocol-ru/issues).

## License

[MIT](LICENSE). The licenses and copyright notices of the translation packs are in the same file.
