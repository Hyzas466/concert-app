# 🎫 Frontend Admin - Sistem Tiket Konser Indie

Web dashboard untuk Admin/Promotor mengelola event, tiket, dan laporan penjualan.

## Tech Stack
- React 19 + React Router
- Material UI (MUI)
- Chart.js (Statistik)
- html5-qrcode (QR Scanner)
- Axios (API calls)

## Setup Local
```bash
npm install
cp .env.example .env
# Edit .env with backend API URL
npm start
```

## Deploy to App Engine
This branch is configured for automatic deployment via Cloud Build trigger.

```bash
npm run build
gcloud app deploy app.yaml
```

## Pages
| Page | Route | Description |
|------|-------|-------------|
| Login | `/login` | Admin login |
| Dashboard | `/dashboard` | Statistics overview |
| Events | `/events` | Event management (CRUD) |
| Event Detail | `/events/:id` | Event detail + ticket categories |
| Orders | `/orders` | Order/transaction list |
| QR Scanner | `/scan-qr` | QR code check-in scanner |
