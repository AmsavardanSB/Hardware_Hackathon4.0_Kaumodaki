# KAUMODAKI — Team Asthras

Vision-guided 5-DOF robotic arm for automated PCB loading, unloading, and return verification (PCB Cupid Hardware Hackathon 4.0).

## Problem & Target Users
* **Problem:** Manual PCB loading, unloading, and placement checks before CNC routing or testing are repetitive and prone to human alignment error in small labs.
* **Target Users:** College electronics labs, small-scale PCB prototyping workshops, and hardware teams looking for low-cost benchtop automation.

## Hackathon Deliverables
* **PCB Files & Gerbers:** [`Kaumodaki_PCB.zip`](./Kaumodaki_PCB.zip) — full Gerber set
* **CAD `.STEP` & `.STL` Kit:** [`ArcFit_Kit.zip`](./ArcFit_Kit.zip) — full `ArcFit_Assembly.step`, subassemblies, parts, `ArcFit_Guide.pdf`, and `ArcFit_Viewer.html`
* **FirmGen / CraftifAI Exported Chats:**
  * [`Flashing_Esp32_Cam.html`](./Flashing_Esp32_Cam.html) — GC2145 RGB565 QVGA `/capture` camera firmware export
  * [`Glyph_Code.html`](./Glyph_Code.html) — OV2640 MJPEG streaming firmware export
* **FirmGen Task List Screenshots:** Uploaded in repo root (`KAUMODAKI Firm...`)
* **Presentation / Deck:** Uploaded in repo root (`KAUMODAKI_AST...`)
* **Demo Video (1–2 min):** [Add YouTube / Google Drive Link Here]

## Limitations
* Open-loop positional servos (no encoder or grip-force feedback; angles are last commanded values).
* No physical machine interlock, collision sensing, or person detection; always supervise operation.
* Overhead vision accuracy depends on camera rigidity, lighting, and tray-to-PCB contrast.
