# CyberSage — AI-Powered Web Security Auditing Platform

> Scan any website for security misconfigurations in seconds. Get a security score, severity-based findings, AI-powered explanations, and a downloadable PDF report.

**🔗 Live Demo:** [https://cybersage.vercel.app](https://cybersage.vercel.app)  
**⚙️ Backend API:** [https://cybersage-backend.onrender.com/health](https://cybersage-backend.onrender.com/health)

---

## What is CyberSage?

CyberSage is a full-stack web security configuration auditor. It performs a **passive HTTP scan** on any website URL and checks it against **29 OWASP-based security rules** — covering HTTP headers, cookie security, HTTPS configuration, SSL certificate details, CORS policy, and server information leakage.

It is **not a penetration testing tool**. It does not inject payloads or exploit vulnerabilities. It only reads what the website sends back in its HTTP response.

---

## Features

- **29-Rule Security Engine** — Detects misconfigurations across 6 categories
- **Weighted Scoring (0–100)** — Severity-based deductions with grades A+ to F
- **SSL Certificate Analysis** — Expiry, TLS version, self-signed detection
- **AI-Powered Explanations** — Google Gemini API explains each finding in plain English
- **PDF Report Generation** — 4-page downloadable audit report (pdf-lib)
- **Interactive Dashboard** — Score trend (7-day) and severity distribution charts
- **Scan History** — Full history with filtering and search
- **Role-Based Access** — User and Admin roles with protected routes
- **JWT Authentication** — Secure login with bcrypt password hashing

---

## Security Categories Analyzed

| Category | Rules |
|----------|-------|
| HTTPS & Transport Security | HTTPS enabled, HTTP→HTTPS redirect, HSTS |
| Security Headers | CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, COOP, COEP, CORP, Cache-Control |
| SSL Certificate | Expiry, self-signed, TLS version (1.0/1.1 weak detection) |
| Cookie Security | Secure flag, HttpOnly flag, SameSite attribute |
| Information Disclosure | Server header, X-Powered-By header, X-XSS-Protection |
| CORS Security | Wildcard Access-Control-Allow-Origin |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React.js (Vite), Tailwind CSS, Chart.js, React Router v6 |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs (salt rounds: 12) |
| AI | Google Gemini API (gemini-1.5-flash) |
| PDF | pdf-lib |
| HTTP Scanning | Axios, Node.js tls module |
| Security | Helmet.js, express-rate-limit, CORS |
| Logging | Winston |
| Deployment | Vercel (frontend), Render (backend), MongoDB Atlas |

---

## System Architecture

```
User (Browser)
     │
     ▼
React + Vite (Vercel)
     │  Axios API calls
     ▼
Express API (Render)
  │   JWT Auth + URL Validation
  ├──▶ Passive Scanner (Axios GET + TLS module)
  │         │
  │         ▼
  │    Rule Engine (29 rules)
  │         │
  │         ▼
  │    Score Calculator (weighted deduction)
  │         │
  ├──▶ Gemini AI API (explanations)
  │
  ├──▶ MongoDB Atlas (store results)
  │
  └──▶ PDF Generator (pdf-lib)
```

---

## Scoring System

| Grade | Score | Label |
|-------|-------|-------|
| A+ | 90–100 | Excellent |
| A | 80–89 | Good |
| B | 70–79 | Good |
| C | 55–69 | Fair |
| D | 40–54 | Poor |
| F | 0–39 | Critical |

**Deduction weights:**
- Critical finding → −20 pts
- High finding → −10 to −15 pts
- Medium finding → −5 to −8 pts
- Low finding → −3 to −4 pts

---

## Local Development Setup

### Prerequisites
- Node.js 18+
- MongoDB (local) or MongoDB Atlas
- Google Gemini API key

### Backend Setup

```bash
cd backend
cp .env.example .env
# Fill in your values in .env
npm install
node server.js
```

### Frontend Setup

```bash
cd frontend
cp .env.example .env
# Set VITE_API_URL=http://localhost:5000/api
npm install
npm run dev
```

### Environment Variables

**Backend `.env`:**
```
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/cybersage
JWT_SECRET=your_jwt_secret_min_32_chars
JWT_EXPIRES_IN=7d
JWT_REFRESH_SECRET=your_refresh_secret
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-1.5-flash
FRONTEND_URL=http://localhost:5173
SCANNER_TIMEOUT=10000
SCANNER_MAX_REDIRECTS=5
```

**Frontend `.env`:**
```
VITE_API_URL=http://localhost:5000/api
VITE_APP_NAME=CyberSage
```

---

## API Endpoints

| Group | Endpoints |
|-------|-----------|
| Auth | POST /api/auth/signup, /login, /logout, /forgot-password, /reset-password |
| Scan | POST /api/scan, GET /api/scan/:id, /api/scan/history |
| Dashboard | GET /api/dashboard/stats |
| AI | POST /api/ai/explain/:scanId |
| Report | GET /api/report/:scanId |
| Admin | GET /api/admin/users, /api/admin/scans, /api/admin/stats |

---

## Deployment

| Service | Platform | URL |
|---------|----------|-----|
| Frontend | Vercel | https://cybersage.vercel.app |
| Backend | Render | https://cybersage-backend.onrender.com |
| Database | MongoDB Atlas | Cluster0 (Mumbai) |

---

## Project Structure

```
Cybersage/
├── backend/
│   ├── ai/                 # Gemini API service + prompt builder
│   ├── controllers/        # Route controllers
│   ├── database/           # MongoDB connection
│   ├── middlewares/        # Auth, error handler, validation
│   ├── models/             # User and Scan Mongoose models
│   ├── ruleEngine/         # 29 security rules + engine + score calculator
│   ├── routes/             # Express route definitions
│   ├── scanner/            # HTTP scanner (Axios + TLS)
│   ├── services/           # PDF report generation
│   └── server.js           # Express app entry point
│
└── frontend/
    ├── src/
    │   ├── components/     # Reusable UI components
    │   ├── context/        # Auth context (React Context API)
    │   ├── hooks/          # Custom React hooks
    │   ├── pages/          # All page components
    │   ├── services/       # Axios API service layer
    │   └── utils/          # Constants, helpers
    └── vercel.json         # Vercel SPA routing config
```

---

## Author

**Muktesh Korde**  
BTech Computer Science & Engineering  
Jawaharlal Nehru Engineering College, MGM University  

---

## License

MIT License — feel free to use this project for learning and reference.
