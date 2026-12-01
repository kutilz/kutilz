## Ilyasa Nafan Faza

AI engineer from Bandung, Indonesia. I build tools on LLM APIs, train computer
vision models, and take both all the way to devices that run in the real world.

Fresh graduate in Industrial Automation and Robotics Engineering Education,
Universitas Pendidikan Indonesia (2026). Co-author of three peer-reviewed papers
(Elsevier, IEEE Xplore, JNTETI).

### Featured

**[AuralAI SDK](https://github.com/kutilz/AuralAI-SDK)**: AI assistant on camera glasses for blind users.
On-device YOLO11 detection, plus scene description and QRIS payment reading through
OpenAI, Gemini, or Claude behind one adapter interface (`device/adapters/`).
Ran 25 hours over 5 days at a steady 51 FPS; cut the wait before speech starts from 6.7 s to 2.9 s.
<br><sub>Python · MaixCAM · OpenAI / Gemini / Claude APIs · Flask · Next.js</sub>

**[PKM Logbook Manager](https://github.com/kutilz/simbelmawa-updater)**: team web app where
Gemini reads receipt photos into structured line items, each flagged for human review before
it is saved, then syncs the logbook to the government grant portal. Deployed on Google
Compute Engine with GitHub Actions CD; used by a 5-person team.
<br><sub>Python · FastAPI · HTMX · SQLite · Gemini API · GCP</sub>

**[PKM Proposal Checker](https://github.com/kutilz/pkm-checker)** ([live app](https://pkm-checker.streamlit.app)):
checks Indonesian student grant proposals (PDF) against the official guidelines and
reports pass / warning / fail per rule, with an optional Gemini step that cross-checks
citations against the reference list.
<br><sub>Python · Streamlit · PDF parsing · Gemini API</sub>

**[6-DOF 3D-Printed Robot Arm](https://github.com/kutilz/robotic-arm)** ([live digital twin](https://robotic-arm-psi.vercel.app)):
my undergraduate thesis. Custom cycloidal drives, closed-loop encoder feedback, and a
browser digital twin that mirrors the real arm over WebSocket.
<br><sub>ESP32 · C++ · Python · Three.js · Onshape</sub>

**[EduVision](https://github.com/kutilz/eduvision)**: classroom computer vision on NVIDIA Jetson Nano
(early prototype code). The research version, a 2,600-image dataset with 5 YOLOv10
variants compared (best mAP@0.5 0.821), is published in JNTETI.
<br><sub>YOLO · TensorRT · Jetson Nano · OpenCV</sub>

### Private work

- **EduFlow**: one login for students' campus portals. TypeScript API and sync worker
  in one Docker image on Google Cloud Run.

### Contact

[LinkedIn](https://linkedin.com/in/ilyasa-nafan-faza)
