# VERA32 nel guscio inferiore dell'Atari 130XE

Il guscio inferiore dell'Atari 130XE è rifatto per ospitare la scheda **VERA32** con la scheda **VERA-HDMI-Expansion** sopra, e
il coperchio superiore dell'Atari resta quello originale (nessuna modifica). Aperture sul retro: due finestre USB da pannello, due DB9 per joystick da pannello sul retro (le porte sul fianco sono chiuse), la finestra HDMI
e l'asola dell'interruttore dell'adattatore (sul retro); distanziali e viti come in `Atari130XE-layout.json`.

## Filmato di presentazione

[![Filmato di presentazione](Vera-Module-RBL-XE-VERA32.png)](https://github.com/gianlucarenzi/Vera-Module-RBL-XE/blob/master/enclosure/VERA32/Vera-Module-RBL-XE-VERA32.mp4)

* **MP4** (1920x1080, 35 s): [Vera-Module-RBL-XE-VERA32.mp4](https://github.com/gianlucarenzi/Vera-Module-RBL-XE/blob/master/enclosure/VERA32/Vera-Module-RBL-XE-VERA32.mp4) — download diretto: [raw](https://github.com/gianlucarenzi/Vera-Module-RBL-XE/raw/master/enclosure/VERA32/Vera-Module-RBL-XE-VERA32.mp4)
* GIF (640 px, 10 fotogrammi al secondo, più leggera dell'originale del workflow): [Vera-Module-RBL-XE-VERA32.gif](https://github.com/gianlucarenzi/Vera-Module-RBL-XE/blob/master/enclosure/VERA32/Vera-Module-RBL-XE-VERA32.gif)

Si vedono il guscio inferiore, la scheda VERA32 che arriva dall'alto, i quattro distanziali per la scheda HDMI e le viti
di H5 e H6, la scheda HDMI, le quattro viti M3x6, il coperchio superiore con la tastiera originale, poi un giro di
360° della camera a 45° dall'alto. Lo fa il workflow **VERA32 video** (*Actions > VERA32 video > Run workflow*;
`tools/vera32_video.py`, `tools/vera32_timeline.py`, `tools/make_vera32_video.sh`): i fotogrammi sono resi con
Blender Cycles in job paralleli, poi ffmpeg fa MP4 e GIF. Il risultato si scarica anche dall'artefatto `vera32-video`
del run; `VERA32-board.wrl.gz` e `vera32-board.json` sono la scheda VERA32 per la scena.

## File

| file | cosa è |
| --- | --- |
| `Atari130XE-bottom-VERA32.stl` | il guscio inferiore, intero |
| `Atari130XE-bottom-left-VERA32.step`, `Atari130XE-bottom-right-VERA32.step` | lo stesso guscio in STEP, in due metà tagliate a X = 0 (lato sinistro di chi scrive = +X): intero sarebbe di 175 MB, più del limite di GitHub per un file |
| `Atari130XE-layout.json` | posizioni di scheda, porte, distanziali e viti; si rifà con `tools/computer_bottom/make_bottom.py` del progetto VERA32 |
| `Vera-Module-RBL-XE-VERA32.mp4`, `.gif`, `.png` | il filmato di presentazione (35 s, 1920x1080), la versione GIF e il fotogramma finale usato come copertina |
| `VERA32-board.wrl.gz`, `vera32-board.json` | la scheda VERA32 (VRML) e i contorni delle due schede, per il filmato |

Gli STEP sono fatti da FreeCAD dalle mesh degli STL (ogni triangolo una faccia, un solo solido chiuso; `tools/computer_bottom/stl_to_step.py`
del progetto VERA32): copie a facce triangolari per le misure e le quote, non modelli da modificare.
Le due metà STEP sommano il volume dell'STL (312346 mm³); il taglio a X = 0 chiude ogni metà con una faccia piana.

