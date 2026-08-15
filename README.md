# ONCLICK
# ONCLICK — Zero-Barrier Emergency SOS System

**ONCLICK** is a comprehensive emergency response platform designed to eliminate barriers in emergency reporting. It combines a web-based SOS system with AI-powered triage, real-time dispatch management, and hospital coordination—all optimized for low-connectivity environments.

**Version**: 3.0 (Production Upgraded)  
**License**: MIT

---

## 📋 Table of Contents

- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Running the Project](#running-the-project)
- [Key Components](#key-components)
- [Architecture](#architecture)
- [API Documentation](#api-documentation)
- [Contributing](#contributing)

---

## ✨ Features

### Core SOS System
- **Zero-Barrier Entry**: No app installation or login required—one-click emergency reporting
- **Progressive Web App (PWA)**: Works offline with service workers and cached assets
- **GPS Integration**: Instant location capture with Leaflet.js mapping
- **Real-time Updates**: WebSocket-based communication via Socket.io for live dispatch coordination

### AI-Powered Triage
- **Dual-Stage Triage**: LLM inference (Ollama) with deterministic keyword fallback
- **Incident Classification**: Categorizes disasters (floods, fires, etc.) and medical emergencies
- **Smart Resource Matching**: Haversine algorithm to find nearest hospitals with available resources
- **Auto-Reservation**: Critical incidents automatically reserve hospital beds/doctors

### Dashboard & Dispatch
- **Command Center Interface**: Real-time incident monitoring and dispatch management
- **Live Telemetry**: Track ambulance positions and responder GPS in real-time
- **Hospital Resource Management**: Monitor bed availability and doctor allocation
- **Incident Analytics**: Historical reporting and response metrics

### Hospital & Responder Coordination
- **Responder Terminal**: Mobile-friendly interface for ambulance crews
- **Resource Tracking**: Track available beds, doctors, and equipment per hospital
- **ETA Calculation**: Automatic arrival time estimation based on distance
- **First-Aid Guidance**: Context-aware medical instructions for responders

---

## 🛠️ Technology Stack

### Backend
| Technology | Version | Purpose |
|-----------|---------|---------|
| **Node.js** | 14.0.0+ | JavaScript runtime |
| **Express.js** | 4.18.2 | Web server & API |
| **Socket.io** | 4.7.4 | Real-time WebSocket communication |
| **LowDB** | 1.0.0 | JSON-based data storage |
| **Node-fetch** | 2.7.0 | HTTP client for AI services |
| **UUID** | 9.0.0 | Unique identifier generation |
| **PDFKit** | 0.18.0 | Report generation |

### Frontend
| Technology | Purpose |
|-----------|---------|
| **HTML5** | Semantic markup for accessibility |
| **Vanilla ES6+ JavaScript** | Lightweight, framework-free logic |
| **CSS3** | Glassmorphism design system |
| **Leaflet.js** | Open-source mapping & routing |
| **Google Fonts** | Typography (Epilogue, Spline Sans) |

### Modern Frontend (React)
| Technology | Purpose |
|-----------|---------|
| **React 19.2.5** | UI framework |
| **Vite** | Fast build tool |
| **Tailwind CSS** | Utility-first styling |
| **React Router** | Client-side navigation |
| **React-Leaflet** | React binding for Leaflet maps |
| **Lucide React** | Icon library |

### Backend API (Python)
| Technology | Version | Purpose |
|-----------|---------|---------|
| **FastAPI** | 0.100.0+ | High-performance async API |
| **SQLAlchemy** | 2.0.0+ | ORM for database operations |
| **Pydantic** | 2.0.0+ | Data validation |
| **PostgreSQL** | (via psycopg2) | Primary database |
| **Alembic** | 1.11.1+ | Database migrations |
| **OpenAI** | 1.0.0+ | AI model integration |

### AI & Intelligence
- **Ollama**: Local LLM server for on-device inference
- **Model Priority**: llama3.2, llama3.1, mistral, gemma2
- **Inference Endpoint**: `http://localhost:11434`

---

## 📁 Project Structure

```
onclick-upgraded/
├── 📄 server.js                 # Main Node.js Express server
├── 📄 astar-dispatch.js         # A* pathfinding for ambulances
├── 📄 routes-v4.js              # API route definitions
├── 📄 verify_test.js            # Test verification script
├── 📄 package.json              # Node.js dependencies
├── 📄 implementation_plan.md    # UI/UX upgrade roadmap
├── 📄 project_report.md         # Comprehensive tech documentation
│
├── 📁 backend/                  # Python FastAPI backend
│   ├── 📄 requirements.txt       # Python dependencies
│   └── 📁 app/
│       ├── __init__.py
│       ├── main.py              # FastAPI application entry
│       ├── 📁 api/
│       │   └── v1/
│       │       └── endpoints/    # API endpoint definitions
│       ├── 📁 core/
│       │   ├── config.py         # Configuration management
│       │   └── database.py       # Database setup
│       ├── 📁 models/
│       │   └── incident.py       # Data models
│       └── 📁 services/
│           └── ai_service.py     # AI triage logic
│
├── 📁 medikit-app/              # React frontend (Vite)
│   ├── 📄 package.json
│   ├── 📄 vite.config.js
│   ├── 📄 index.html
│   └── 📁 src/
│       ├── 📄 App.jsx            # Main React component
│       ├── 📄 main.jsx
│       ├── 📄 data.js            # Static data
│       ├── 📁 pages/             # Page components
│       ├── 📁 components/        # Reusable components
│       ├── 📁 services/          # API & utility services
│       ├── 📁 context/           # React context (state management)
│       └── 📁 utils/             # Helper functions
│
├── 📁 public/                   # Static web assets
│   ├── 📄 index.html            # SOS home page
│   ├── 📄 dashboard.html        # Dispatcher dashboard
│   ├── 📄 sos.html              # Emergency selection
│   ├── 📄 disaster.html         # Disaster triage form
│   ├── 📄 emergency.html        # Medical triage form
│   ├── 📄 confirm.html          # Confirmation & waiting screen
│   ├── 📄 responder.html        # Ambulance crew interface
│   ├── 📄 hospital.html         # Hospital resource view
│   ├── 📄 style.css             # Global styles
│   ├── 📄 sw.js                 # Service Worker (PWA)
│   └── 📁 lib/                  # Client libraries
│       ├── leaflet/
│       └── leaflet-routing-machine/
│
└── 📁 data/
    └── 📄 db.json               # LowDB persistent storage
```

---

## 🚀 Installation

### Prerequisites
- **Node.js** 14.0.0 or higher
- **Python** 3.8+ (for backend API)
- **Ollama** running locally (optional, for AI triage)
- **PostgreSQL** (for production database)

### Clone & Setup

```bash
# Clone the repository
git clone <repository-url>
cd onclick-upgraded

# Install Node.js dependencies
npm install

# Install Python backend dependencies
cd backend
pip install -r requirements.txt
cd ..

# Install React app dependencies
cd medikit-app
npm install
cd ..
```

### Environment Configuration

Create a `.env` file in the root directory:

```env
# Node.js Server
NODE_ENV=development
PORT=3000
OLLAMA_URL=http://localhost:11434

# Python Backend
DATABASE_URL=postgresql://user:password@localhost:5432/onclick
OPENAI_API_KEY=your_key_here
JWT_SECRET=your_jwt_secret

# Frontend
VITE_API_URL=http://localhost:8000
```

---

## ▶️ Running the Project

### Start Node.js Server
```bash
npm start
# or for development with auto-reload
npm run dev
```

The server will run at `http://localhost:3000`

### Start Python Backend
```bash
cd backend
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The API will be available at `http://localhost:8000`

### Start React Development Server
```bash
cd medikit-app
npm run dev
```

Development server runs at `http://localhost:5173`

### Build for Production
```bash
cd medikit-app
npm run build
```

---

## 🔑 Key Components

### SOS Incident Handling
- **Dual Entry Points**: Disaster (environmental) and Emergency (medical)
- **Triage Classification**: AI-powered or keyword-based
- **Geographic Matching**: Haversine distance calculation to find nearest resources
- **Real-time Broadcast**: Socket.io events notify dispatchers immediately

### Database Schema
- **Incidents**: SOS reports with triage data, GPS, and status
- **Hospitals**: Resource availability (beds, doctors, equipment)
- **Dispatches**: Assignment records linking incidents to responders
- **Users**: Dispatcher, responder, and hospital staff profiles

### Service Worker (PWA)
- **Offline-First Strategy**: Stale-while-revalidate caching
- **Instant Loading**: Critical assets precached on install
- **Network Resilience**: Falls back to cached HTML if network unavailable

---

## 🏗️ Architecture

### Request Flow
1. **User triggers SOS** → Client sends `send_sos` event via Socket.io
2. **AI Triage** → Backend queries Ollama (or uses keyword fallback)
3. **Resource Matching** → Haversine algorithm finds nearest hospitals
4. **Auto-Reservation** → Critical incidents reserve beds/doctors
5. **Dispatcher Alert** → Dashboard receives `new_sos_alert` event
6. **Dispatch & Tracking** → Dispatcher assigns responder, tracks GPS telemetry

### Socket.io Events

| Event | Direction | Purpose |
|-------|-----------|---------|
| `send_sos` | Client → Server | User submits emergency report |
| `new_sos_alert` | Server → Dashboard | Alert broadcast to dispatchers |
| `deploy_unit` | Dashboard → Server | Dispatcher assigns responder |
| `help_is_coming` | Server → Client | Confirmation sent to victim |
| `responder_gps` | Responder → Server | Location telemetry |
| `ambulance_position` | Server → Dashboard | GPS forwarded to map |
| `hospitals_updated` | Server → All | Resource availability changed |

---

## 📖 API Documentation

### Endpoints (Node.js)
- `POST /api/v1/sos` - Submit emergency report
- `GET /api/v1/hospitals` - List hospitals with resource availability
- `GET /api/v1/incidents` - Fetch incident history
- `POST /api/v1/dispatch` - Create dispatch assignment

### Endpoints (Python FastAPI)
- `POST /api/v1/incidents/` - Create incident
- `GET /api/v1/incidents/{id}` - Get incident details
- `PUT /api/v1/hospitals/{id}/resources` - Update hospital resources
- `GET /api/v1/analytics/response-time` - Performance metrics

See `project_report.md` for detailed API specifications.

---

## 🔗 Socket.io Protocol

Real-time communication protocol for coordination between SOS app, dispatchers, responders, and hospital systems.

Example usage:
```javascript
// Client-side: Send SOS
socket.emit('send_sos', {
  type: 'disaster',
  subtype: 'flood',
  lat: 28.7041,
  lon: 77.1025,
  notes: 'Help needed urgently'
});

// Server-side: Listen & respond
socket.on('send_sos', (data) => {
  const triageResult = await performAITriage(data);
  socket.emit('help_is_coming', triageResult);
});
```

---

## 📱 UI/UX Design

The system features a premium "tactical command center" aesthetic:

- **Glassmorphism 2.0**: Multi-layered panels with backdrop blur
- **Dark Theme**: Easy on eyes, professional appearance
- **Responsive Design**: Optimized for mobile & desktop
- **Micro-animations**: Smooth transitions and interactive feedback
- **High Contrast**: Semantic color coding (Critical, Urgent, Stable)

See `implementation_plan.md` for design system details.

---

## 🧪 Testing

Run verification tests:
```bash
node verify_test.js
```

---

## 📝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---



---


---

**Built with ❤️ for emergency response excellence.** 
