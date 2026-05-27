# 🎫 Sistem Tiket Konser Indie

Penjualan tiket acara musik skala kecil dengan kode QR unik.

## Architecture

| Platform | Branch | Deploy Target |
|----------|--------|---------------|
| Backend API (Node.js + Express) | `be_admin_concert` | Cloud Run |
| Web Admin (React) | `fe_admin_concert` | App Engine |
| Mobile User (Flutter) | `fe_user_concert` | - (APK) |

## Branch Structure

```
main                  → Overview: semua kode + schema SQL + README
be_admin_concert      → Backend REST API (Cloud Run)
fe_admin_concert      → Frontend Admin Dashboard (App Engine)
fe_user_concert       → Flutter Mobile App
```

## Project Structure (main)

```
projecttcc/
├── backend/                    # Backend REST API
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── Dockerfile
│   ├── cloudbuild.yaml
│   └── package.json
├── frontend-web/               # Web Admin Dashboard
│   ├── src/
│   ├── public/
│   ├── app.yaml
│   ├── cloudbuild.yaml
│   └── package.json
├── concert_ticketing_app/      # Flutter Mobile
│   ├── lib/
│   ├── android/
│   ├── ios/
│   └── pubspec.yaml
├── schema.sql
└── README.md
```

## Database
- **MySQL** — 6 tabel (users, events, tickets, orders, attendees, notifications)
- Schema: `schema.sql`

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Node.js + Express.js |
| Web Frontend | React + Material UI |
| Mobile | Flutter |
| Database | MySQL (Sequelize ORM) |
| Auth | JWT |
| QR Code | qrcode library |
| Deployment | Google Cloud (Cloud Run + App Engine) |
