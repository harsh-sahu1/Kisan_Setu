# Kisan Setu — National Farmer Procurement & Queue Management Portal

Kisan Setu is a full-stack smart Mandi (APMC) procurement, slot-booking, and real-time queue management prototype. It connects farmers, mandi centre operators, and state administrators to reduce gate congestion, automate token workflows, monitor yard vehicle load with YOLOv8 edge AI, and track procurement feedback.

---

## Key Features

### 1. Role-Based Portal (`index.html`)
- **Farmer Portal**:
  - **Live Queue**: Real-time token status and "Now Serving" updates via WebSockets.
  - **WhatsApp Assistant**: Interactive assistant view for booking and queue updates.
  - **Mandi Feedback**: Submit structured feedback on staff behaviour, quality checking, weighing, facilities, and extra-payment alerts.
  - **Payment Status**: Track procurement payment progress.
  - **Gate QR Pass**: Digital gate entry pass with QR code generation.
- **Centre / Mandi Operator Portal**:
  - **Live Queue Manager**: Advance tokens, manage check-ins, and monitor yard load.
  - **Gate CCTV & AI Yard Monitor**: Live vehicle count and congestion status (`low` / `medium` / `high`).
  - **Operator QR Scanner**: Client-side QR scanning (`jsQR`) for farmer gate check-in.
  - **SMS Notification Logs & Farmer Feedback**: View notifications and resolve centre-level feedback.
- **State Admin Portal**:
  - **State Analytics & Centre Overview**: Statewide procurement capacity, throughput, and centre comparisons.
  - **State CCTV Surveillance & System Audit Trail**: Monitor yard load and system events across centres.
  - **Feedback Management**: Cross-centre feedback analytics, extra-payment alert tracking, and resolution status.

### 2. Onboarding & Slot Booking (`landing.html`, `login.html`)
- **Environment Verification Splash (`landing.html`)**: Entry verification screen leading into the portal.
- **Farmer Registration & Slot Booking (`login.html`)**: Register farmer details, select crops (`Wheat`, `Mustard`, `Bajra`, `Chana`), pick procurement time windows, and generate a printable Gate QR Pass.

### 3. Smart Congestion & Reallocation (`main.py`)
- **Dynamic Load & Peak Forecasting**: Tracks `daily_capacity`, `expected_quantity`, `truck_count`, and `dynamic_throttle`.
- **Alternative Centre Suggestions**: Recommends nearby lower-load centres (e.g., `bassi`, `chomu`, `dudu`) when a mandi approaches capacity, and supports one-click centre switching.
- **No-Show Detection & Reallocation**: Detects no-shows and issues reallocation offers to waiting farmers.

### 4. Edge AI Yard Monitor (`edge_monitor.py`)
- Uses **YOLOv8 (`yolov8n.pt`)** and **OpenCV** to count vehicles (`car`, `bus`, `truck`) from an RTSP stream or local webcam.
- Computes a 60-second rolling average to classify yard congestion (`low`, `medium`, `high`) and pushes updates to `POST /api/center/load`.
- Automatically falls back to **Smart Simulation Mode** if no physical camera or RTSP stream is available.

---

## Project Structure

```text
.
├── api/
│   └── index.py           # Vercel serverless entrypoint wrapping FastAPI app
├── main.py                # FastAPI backend, WebSocket manager, and in-memory DB (MEM_DB)
├── edge_monitor.py        # YOLOv8 + OpenCV edge CCTV vehicle counter & simulator
├── index.html             # Main multi-role dashboard (Farmer, Centre, Admin)
├── login.html             # Farmer registration, MSP slot booking & QR pass portal
├── landing.html           # Entry splash / verification screen
├── yolov8n.pt             # YOLOv8 nano weights for edge vehicle detection
├── requirements.txt       # Python dependencies for backend/Vercel deployment
├── vercel.json            # Vercel Python build and routing configuration
└── *.jpg / *.png          # Kisan Setu branding and illustration assets
```

---

## Tech Stack

- **Backend**: Python, FastAPI, Uvicorn, Pydantic, HTTPX, WebSockets
- **Frontend**: HTML5, CSS3 (Light/Dark theme), Vanilla JavaScript, `qrcodejs`, `jsQR`
- **Edge AI**: Ultralytics YOLOv8 (`yolov8n.pt`), OpenCV (`cv2`)
- **Deployment**: Vercel (`@vercel/python`)

---

## Getting Started (Local Development)

### 1. Clone & Create a Virtual Environment
```bash
python -m venv venv
# Windows (PowerShell)
.\venv\Scripts\Activate.ps1
# Linux / macOS
source venv/bin/activate
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

> **Note:** If you also want to run `edge_monitor.py` locally, install the edge computer-vision dependencies (kept out of `requirements.txt` for lightweight Vercel deployments):
> ```bash
> pip install ultralytics opencv-python
> ```

### 3. Run the FastAPI Server
```bash
python main.py
```
Or with auto-reload:
```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Open your browser at:
- **Landing / Portal Entry**: `http://127.0.0.1:8000/`
- **Registration & Slot Booking**: `http://127.0.0.1:8000/login.html`
- **Main Dashboard**: `http://127.0.0.1:8000/index.html`
- **API Docs (Swagger UI)**: `http://127.0.0.1:8000/docs`

### 4. (Optional) Run the Edge Yard Monitor
In a separate terminal with the virtual environment activated:
```bash
python edge_monitor.py
```
If no RTSP stream (`rtsp://localhost:8554/yard`) or webcam is detected, it automatically starts in **Smart Simulation Mode** and streams simulated vehicle counts to `http://localhost:8000/api/center/load`.

---

## Environment Variables (Optional)

The prototype runs out-of-the-box using an in-memory store (`MEM_DB`) with pre-seeded demo farmers (`FID-88214`, `FID-71630`) and centres (`bassi`, `chomu`, `dudu`). Optional environment variables supported in `main.py`:

| Variable | Default | Description |
| --- | --- | --- |
| `MONGO_URI` | `mongodb://localhost:27017` | MongoDB connection URI |
| `DB_NAME` | `kisan_setu` | Database name |
| `REDIS_URL` | `redis://localhost:6379/0` | Redis connection URL |
| `WHATSAPP_TOKEN` | `""` | Meta WhatsApp Cloud API bearer token |
| `WHATSAPP_PHONE_ID` | `""` | WhatsApp Business Phone Number ID |
| `WHATSAPP_VERIFY_TOKEN` | `kisan_setu_verify` | Webhook verification token |

---

## Key API Endpoints

- `GET /health` — Service health check
- `GET /api/centers` — List all procurement centres
- `GET /api/center/status` — Current centre status and active serving token
- `GET /api/centers/{center_id}/load` — Detailed capacity and vehicle load metrics
- `GET /api/centers/{center_id}/forecast` — Peak load forecast
- `GET /api/centers/{center_id}/alternatives` — Suggested low-congestion alternative centres
- `POST /api/book` — Book a procurement slot and generate a queue token
- `POST /api/advance` — Advance the active queue token
- `POST /api/center/load` — Ingest vehicle count & load factor from `edge_monitor.py`
- `POST /api/bookings/{booking_id}/check-in` — Operator QR check-in
- `POST /api/bookings/{booking_id}/switch-centre` — Switch booking to an alternative centre
- `POST /api/bookings/detect-no-shows` — Detect no-shows and trigger reallocation offers
- `GET /api/farmers/{farmer_id}/reallocation-offers` — Fetch reallocation offers for a farmer
- `POST /api/reallocations/{offer_id}/respond` — Accept or decline a reallocation offer
- `POST /api/feedback` | `GET /api/feedback/my` | `GET /api/feedback/centre/{centre_id}` | `GET /api/feedback/admin` | `PATCH /api/feedback/{feedback_id}` — Farmer & centre feedback intelligence
- `WS /ws/{center_id}` — Real-time queue, load, and feedback WebSocket stream
- `GET /webhook/whatsapp` — WhatsApp Cloud API webhook verification

---

## Deployment (Vercel)

This repository includes `vercel.json` and `api/index.py` configured for `@vercel/python`:
```bash
vercel deploy

