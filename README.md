# Spiele-Proben

Probeseiten für Tests am Handy. **Keine fertigen Spiele** – hier liegt nur, was gerade ausprobiert wird.
Die Spiele selbst: [Schmetterlingswiese](https://github.com/drpeterkalmar/schmetterlingswiese),
[Stuntbahn](https://github.com/drpeterkalmar/stuntbahn).

Seite: https://drpeterkalmar.github.io/spiele-probe/

## wiese-tal – Schmetterlingswiese im Painted-Valley-Tal

Stand: Zweig `tal` der Schmetterlingswiese, Commit `4f0d0a7`. Nur fliegen (keine Missionen, keine Menüs, kein Ton).
Stufen: `?q=mittel` (Standard), `?q=handy`, `?q=niedrig`, `?q=hoch`.

| Teil | Herkunft | Lizenz |
|---|---|---|
| Welt und Zeichner (Wiese, Himmel, Wolken, Berge, Dorf, Bäume, Malfinish) | [Painted Valley](https://patch.gg/blendi/painted-valley) von Patch, unverändert unter `wiese-tal/tal/ref/painted-valley/`, angepasste Kopien unter `wiese-tal/tal/src/pv/` | Code MIT, Kunst CC0 1.0 (`LICENSE`, `LICENCE-NOTES.md` dort) |
| Insekten | [Insect World](https://github.com/xr843/insect-world) von xr843, nach reinem three.js übertragen (`wiese-tal/tal/src/insektenwelt/`) | MIT (`LICENSE` dort) |
| Spielfigur, Tierbabys, Flugsteuerung, Kamera | Schmetterlingswiese (`wiese-tal/js/`) | MIT (`wiese-tal/LICENSE`) |
| three.js r186 | `wiese-tal/lib/` | MIT (`THREE_LICENSE.txt` dort) |

Herkunft im Einzelnen: `wiese-tal/tal/ref/HERKUNFT.md`.
