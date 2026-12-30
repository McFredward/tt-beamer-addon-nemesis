# Nemesis & Nemesis Lockdown Add-on for TableTop Beamer

Official add-on for **Nemesis** and **Nemesis: Lockdown** (Boards A &amp; B) in [TableTop Beamer](https://github.com/McFredward/TableTop-Beamer).

- **Version:** `1.0.4`
- **Format:** SDK Add-on
- **Includes:** Nemesis Boards A &amp; B, Nemesis: Lockdown Boards A &amp; B, room polygons &amp; clusters, fire / malfunction / slime / power-section animations, dynamic ship ambience, German &amp; English announcements, local camera piece recognition, and the optional AI Intruder Player.

<div align="center">
  <img
    src="https://raw.githubusercontent.com/McFredward/TableTop-Beamer/master/readme-assets/example_board.gif"
    width="360"
    alt="Nemesis live camera-reactive tabletop scene: moving a physical fire token extinguishes the projected fire and ignites it in the new room"
  />
  <br />
  <sub><em>Camera-reactive fire and room effects projected onto a physical Nemesis board.</em></sub>
</div>

---

## Installation

1. Open [TableTop Beamer](https://github.com/McFredward/TableTop-Beamer) and go to **Settings → Add-ons**.
2. Click **Install** on **Nemesis &amp; Nemesis Lockdown** (or add `https://github.com/McFredward/tt-beamer-addon-nemesis` manually under **Add Custom**).
3. Select any of the four boards (**Nemesis Board A / B**, **Nemesis: Lockdown Board A / B**) in the **Boards** dropdown.

TableTop Beamer tracks the `main` branch and notifies you automatically whenever `version` in `index.mjs` changes.

---

## Included Boards & Effects

- **All 4 official board sides:** `Nemesis` (Boards A &amp; B) and `Nemesis: Lockdown` (Boards A &amp; B, with high-resolution board art and editable outside areas).
  ([Lockdown A reference](https://awakenrealms.com/images/download/Nemesis_Lockdown/DE/DE_Nemesis_LD_Rulebook_280x280mm_bleed3mm-32-pages.pdf#page=4) ·
  [Lockdown B reference](https://www.nemesisgames.eu/documents/lockdown/Rulebook.pdf#page=31))
- **Room, cluster, and ship-wide animations:** Fire, malfunction, slime, Lockdown power-section lighting (`S01`–`S03`), hull flicker, alarms, endgame breakup/hyperspace sequences, and outside space parallax.
- **Audio, ambience, and movable objects:** Dynamic ship hull ambience, camera-driven alien shrieks, announcements in German and English, and the movable/camera-tracked Lockdown Elevator.

---

## Board Camera & Piece Recognition AI (Optional)

With a USB camera mounted above the board, piece recognition runs locally on your PC (no cloud required). ONNX model weights are hosted directly on this repository's [GitHub Releases](https://github.com/McFredward/tt-beamer-addon-nemesis/releases) and downloaded on demand under **Settings → AI → Piece Recognition**, where you can also choose the accelerator (CUDA, DirectML, MIGraphX, CoreML, or CPU) and switch model versions.

> [!IMPORTANT]
> **All current real Nemesis training and test photos still come from one setup** (supplemented by synthetic 3D renders), including its table, camera angle, lighting, and projector. Piece recognition may miss or misclassify more pieces on other tables. Real photos from your setup help improve it across different rooms and lighting:
> [How to contribute camera photos](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/BOARD-VISION.md#submit-labeled-camera-scenes) ·
> [Nemesis camera dataset on Hugging Face](https://huggingface.co/datasets/McFredward/tt-beamer-nemesis-board-vision)

- **Automatic projection calibration:** Clear the board and run **Projection → Auto calibrate**. The projector displays test patterns while the camera fits the projection to the printed room outlines automatically and saves it as `autocalibrated`. Tested on Nemesis (A &amp; B) and Nemesis: Lockdown (A &amp; B).

<div align="center">
  <img
    src="https://raw.githubusercontent.com/McFredward/TableTop-Beamer/master/readme-assets/auto-calibration.gif"
    width="340"
    alt="Nemesis auto-calibration recording cutting from projected measurement points to the illuminated room outlines"
  />
</div>

- **Automatic piece-reactive effects:** The local model detects 24 piece classes including miniatures, fire/malfunction/noise/exploration tokens, damage cubes, Lockdown power slots, the moving Elevator, and the round, time, and self-destruct tracks. Fire, malfunction, power, alert, and endgame sequences trigger automatically.
- **Live camera inspector:** Open the dashboard on the server PC via `localhost` to inspect the live camera feed, zoom in, filter detected pieces by class, and check track readings.

<div align="center">
  <img
    src="https://raw.githubusercontent.com/McFredward/TableTop-Beamer/master/readme-assets/camera-recognition.gif"
    width="760"
    alt="Game observations showing miniatures and tokens on a real Nemesis table and the round counter at 9, 1, and 0"
  />
  <br />
  <sub><em>Recorded sequences from a real Nemesis table with live detections under active projection and track readings in the sidebar.</em></sub>
</div>

---

## AI Intruder Player (Optional)

> [!NOTE]
> **Optional and Nemesis-only.** If you prefer regular tabletop Nemesis, leave the **AI Intruder Player** switch off or disable it under **Settings → AI**. Requires a connected board camera.

For **Nemesis** and **Nemesis: Lockdown** (Boards A &amp; B, standard Intruders), this add-on includes an optional AI opponent that plays the official *Intruder Player* variant (Rulebook p. 27) directly on the table:

<div align="center">
  <img
    src="https://raw.githubusercontent.com/McFredward/TableTop-Beamer/master/readme-assets/ai-xeno-player.gif"
    width="600"
    alt="Live tabletop demo of the AI Intruder Player: dropping a red cube triggers a projected board scan, the AI highlights Intruder movement and special-effect targets directly on the Nemesis Lockdown board, and scans physical Event cards laid on the table"
  />
  <br />
  <sub><em>Dropping a red cube scans the board, the AI projects its chosen card and highlights Intruder moves directly on the board, and scans physical Event cards placed in the projected slots.</em></sub>
</div>

- **Reads the board and remembers the match:** Combines overhead camera photos, detected pieces, and the Intruder/Event card decks across the full game to plan legal moves, attacks, and ambushes in three playstyles (*Ruthless*, *Tactical*, *Cinematic Horror*).
- **Projected HUD and board highlights:** Position and scale the Intruder HUD from the dashboard so it projects next to your board, showing hand/discard counts, the active card, spotlight focus, and glowing target rooms or corridors (including the Mars Surface Crossroads on Lockdown B).
- **Physical trigger pad and card scanner:** Drop a red cube onto the projected pad to start the AI's turn (or trigger turns from the dashboard). When an Event or Attack card choice is needed, lay the physical cards into the projected slots for the camera to scan.
- **Use your own AI subscription or API key:** Configure **Google Antigravity**, **Claude Code**, **OpenAI Codex**, or your **Anthropic**, **OpenAI**, or **Google Gemini** API key under **Settings → AI**.
- **Audio, optional voice, and table controls:** Includes scan/action sound effects, optional spoken narration (local models like Qwen3-TTS, Chatterbox, Kokoro, Piper, or OpenAI/Gemini TTS), **Undo / Redo**, a **Chat with Intruder** box for corrections, and session resume after restarts.

Full setup and gameplay guide: [**TableTop Beamer USAGE.md — AI Intruder Player**](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/USAGE.md#ai-intruder-player-nemesis-only-optional).

---

## Watch it in Action

- [v2.2 update &amp; how it's built](https://www.reddit.com/r/NemesisCrew/comments/1yhsgte/update_to_my_animated_nemesis_project_lockdown/) (Lockdown automation, 3D training data, ambience, AI Intruder Player)
- [Camera-reactive Nemesis board](https://www.reddit.com/r/NemesisCrew/comments/1yavxyi/my_animated_nemesis_board_now_reacts_to_the/) (projection reacting automatically to tokens, miniatures, and tracks)
- [Original Nemesis showcase](https://www.reddit.com/r/NemesisCrew/comments/1ti1x4c/i_turned_nemesis_into_a_live_animated_board_game/)

---

## License & Third-Party Assets

The add-on source code and original assets are licensed under the
[GNU General Public License v3.0](LICENSE).

This add-on is an unofficial, non-commercial fan project meant to be used with
physical copies of *Nemesis* and *Nemesis: Lockdown*, and is not affiliated with
or endorsed by any publisher. All trademarks, board artwork, and card artwork
remain the sole property of **Awaken Realms** and are explicitly excluded from
the GPL v3.0 license. Optional downloadable camera-vision model weights in
GitHub Releases carry their own third-party license and notice files.
