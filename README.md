# Watchr AI — Enterprise Autonomous Surveillance Engine v3.0

Watchr AI is a high-performance, B2B-ready surveillance platform designed for retail, industrial, and high-security environments. It moves beyond simple detection by utilizing physics-gated heuristics and retail psychology models to distinguish between normal business operations and genuine security threats.

## 核心功能 (Core Features)

### 1. 🛡️ Advanced Theft Detection
- **Hybrid Heuristics**: Detects "Partial Theft" (shaving off items), "Snatch-and-Run" (velocity spikes), and concealment maneuvers.
- **Identity Consistency (ReID)**: Persistent across camera views using 2D color histogram torso fingerprinting.
- **Lockdown Protocols**: Audio intervention alarms and automated .mp4 evidence recording.

### 2. 🔥 Physics-Gated Fire & Safety
- **Anti-False-Positive Filter**: Uses flicker analysis and motion ratio gates to distinguish a real flame/smoke drift from red LEDs, heaters, or static white walls.
- **Automated Emergency Reporting**: Direct SMTP/SendGrid integration to notify store owners and local fire stations with live evidence attachments.

### 3. 📊 Retail Analytics & Insights
- **Staff Performance Tracking**: Automatically identifies staff via black uniforms + billing counter dwell time (>100s).
- **Checkout Bottlenecks**: Detects long queues or unserviced customers in real-time.
- **Business Intelligence**: Streams Footfall, Cart Abandonment, and Zone Heatmap data directly to a Supabase dashboard.

## 🛠️ Technology Stack
- **AI Engine**: Python 3.10+, YOLOv8/ONNX, BoT-SORT Tracker, OpenCV.
- **Backend API**: Flask (Python), Supabase SDK, SendGrid/SMTP.
- **Cloud/DB**: Supabase (Postgres with JSONB).
- **Frontend Dashboard**: Next.js 14, Tailwind CSS, Lucide, React Query.

## 🚀 Setup & Launch

### 1. Prerequisites
- Python 3.10+ installed.
- Node.js & npm installed.
- Supabase account with the required tables (see [schema.sql](./backend/database/schema.sql)).

### 2. Configuration
Create a `.env` file in **both** the `/backend/` and `/ai-engine/` folders:
```text
PORT=5050
STORE_ID=STR-001
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_service_role_key
MAIL_SENDER=your_email
FIRE_STATION_EMAIL=recipient_email
GMAIL_APP_PASSWORD=your_gmail_app_password
SENDGRID_API_KEY=your_api_key
```

### 3. Quick Start (Windows)
Double-click the `start_watchr.bat` in the root directory to launch the Backend, Frontend, and AI Inference Engine automatically in synchronization.

## 📂 Project Structure
- **/ai-engine**: YOLO inference, tracking, and the core theft/fire engines.
- **/backend**: Flask API, Supabase Database handling, and mail alerts.
- **/frontend**: Real-time React/Next.js monitoring dashboard.

---
Developed for **Enterprise Intelligence** by the **Watchr AI Team**.
