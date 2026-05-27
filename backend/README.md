# 🎫 Backend Admin - Sistem Tiket Konser Indie

Backend REST API service for the Concert Ticketing System.

## Tech Stack
- Node.js + Express.js
- MySQL (Sequelize ORM)
- JWT Authentication
- QR Code Generation

## Setup Local
```bash
npm install
cp .env.example .env
# Edit .env with your database credentials
npm run dev
```

## Deploy to Cloud Run
This branch is configured for automatic deployment via Cloud Build trigger.

```bash
gcloud builds submit --config cloudbuild.yaml
```

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/auth/register` | Register user |
| POST | `/api/v1/auth/login` | Login user |
| POST | `/api/v1/auth/logout` | Logout user |
| GET | `/api/v1/events` | Get all events |
| GET | `/api/v1/events/:id` | Get event by ID |
| POST | `/api/v1/events` | Create event |
| PUT | `/api/v1/events/:id` | Update event |
| DELETE | `/api/v1/events/:id` | Delete event |
| POST | `/api/v1/tickets` | Create ticket category |
| GET | `/api/v1/tickets/event/:eventId` | Get tickets by event |
| PUT | `/api/v1/tickets/:id` | Update ticket |
| DELETE | `/api/v1/tickets/:id` | Delete ticket |
| POST | `/api/v1/orders` | Create order |
| GET | `/api/v1/orders` | Get user orders |
| GET | `/api/v1/orders/:id` | Get order detail |
| PUT | `/api/v1/orders/:id/status` | Update order status |
| GET | `/api/v1/attendees/user` | Get user tickets (QR) |
| GET | `/api/v1/attendees/qr/:qrCode` | Validate QR |
| PUT | `/api/v1/attendees/checkin/:qrCode` | Check-in attendee |
