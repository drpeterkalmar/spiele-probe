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

## stuntbahn-ff – Stuntbahn mit dem Zeichner von Fast & Fable

Stand: Zweig `sb2` der Stuntbahn, Commit `d743970`. Aufruf mit `?ff=1` (ohne den Schalter zeichnet die Stuntbahn selbst).
Fahrbar ist die Strecke 4711-2-gp („Heulende Wirbelbahn“); Gegner, Geist und Effekte fehlen im neuen Bild.
Schalter: `ffscale=0.3…1` interne Auflösung, `fffps=30` Bildrate deckeln, `ffq=0…3` Grafikstufe.

| Teil | Herkunft |
|---|---|
| Strecke, Physik, Steuerung, Kamera, Oberfläche, Ton | [Stuntbahn](https://github.com/drpeterkalmar/stuntbahn) (Fassung 0.22.0, eigene Arbeit; Assets CC0, siehe `stuntbahn-ff/assets/LICENSES.md`) |
| Zeichner (Renderer, Shader, Himmel, Wetter, Automodelle, Bäume) | **Fast & Fable** von Chris Benjaminsen, [compo.tv/w/fast-fable](https://compo.tv/w/fast-fable), Fassung 10, Spielversion 1.151. compo.tv erlaubt Remixe, wenn sie auf das Werk verweisen; der Verweis steht in der Ecke des Bildes und hier. Die Seite `stuntbahn-ff/ff/proto/S2/out/index.html` enthält das Original mit einer Patch-Kette (Quelle: Zweig `sb2`, `ff/`). |

## wiese-talspiel/

Das ganze Spiel Schmetterlingswiese in der Welt von Painted Valley (Zweig `talspiel` des Spiels, Stand 338c25a, Etappe W2).
Aufruf mit `?welt=tal`; ohne den Schalter läuft das Spiel wie bisher. Herkunft und Lizenzen: `wiese-talspiel/tal/ref/HERKUNFT.md`.
