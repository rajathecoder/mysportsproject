# Sports Turf Booking & Community App

A multi-tenant platform for booking sports turfs and connecting with local sports communities — available on Web, iOS, Android, Windows, macOS, and Linux.

---

## Architecture Overview

```
mysportsproject/
├── user_app/           # Flutter app for end users (players)
├── turf_owner_app/     # Flutter app for turf owners / admins
└── api/                # Python backend with multi-tenant support
```

The platform is built on a **multi-tenant architecture** where each tenant represents an independent sports organization or turf business. All tenants share the same infrastructure but have fully isolated data via tenant-scoped schemas in PostgreSQL.

---

## Tech Stack

| Layer          | Technology                                      |
|----------------|-------------------------------------------------|
| Frontend       | Flutter (Web, iOS, Android, Windows, macOS, Linux) |
| Backend        | Python (FastAPI)                                |
| Database       | PostgreSQL (per-tenant schema isolation)        |
| Auth           | JWT + OAuth 2.0 (Google, Apple)                 |
| Payments       | Stripe / Razorpay                               |
| Maps           | Google Maps (Flutter plugin)                    |
| Storage        | AWS S3 / Supabase Storage                       |
| Realtime       | WebSockets (FastAPI + asyncio)                  |
| Task Queue     | Celery + Redis                                  |
| Hosting        | Docker + AWS / GCP                              |

---

## Apps

### 1. `user_app` — Player App
Flutter app for end users. Supports all 6 platforms.

**Features:**
- Browse and search turfs by location, sport, and availability
- Real-time slot booking with online payment
- Booking history and upcoming reservations
- Community feed — post, discover local pickup games and events
- Player profiles with sport preferences and skill levels
- Team formation and player matching
- In-app messaging

**Supported Platforms:** Web, iOS, Android, Windows, macOS, Linux

---

### 2. `turf_owner_app` — Turf Owner / Admin App
Flutter app for turf owners to manage their business.

**Features:**
- Turf registration and profile management (photos, amenities, location)
- Manage time slots, pricing, and availability calendar
- View, confirm, and cancel bookings
- Revenue analytics and financial reporting
- Respond to player reviews
- Multi-turf management under a single owner account

**Supported Platforms:** Web, Android, iOS, Windows, macOS, Linux

---

### 3. `api` — Python Backend (Multi-Tenant)
FastAPI-based REST API with PostgreSQL and multi-tenant schema isolation.

**Features:**
- Tenant provisioning and onboarding
- Per-tenant schema isolation in PostgreSQL
- Shared authentication service with tenant context
- Turf, booking, payment, and community endpoints
- Background jobs (reminders, reports) via Celery

---

## Multi-Tenant Design

Each tenant (sports organization / turf business) gets an isolated PostgreSQL schema:

```
public schema     → shared: tenants, plans, global config
tenant_{id}       → isolated: turfs, bookings, users, events, payments
```

Tenant resolution is done via:
- **Subdomain**: `tenant-slug.sportsapp.com`
- **Header**: `X-Tenant-ID: <tenant_id>`
- **JWT claim**: `tenant_id` embedded in the auth token

---

## Project Structure

```
mysportsproject/
│
├── user_app/                        # Flutter — Player App
│   ├── lib/
│   │   ├── main.dart
│   │   ├── core/
│   │   │   ├── api/                 # API client & interceptors
│   │   │   ├── auth/                # Auth state management
│   │   │   └── theme/               # App theme
│   │   ├── features/
│   │   │   ├── booking/             # Turf search & booking
│   │   │   ├── community/           # Events, feed, teams
│   │   │   ├── profile/             # User profile
│   │   │   └── payments/            # Payment flow
│   │   └── shared/
│   │       ├── widgets/             # Reusable widgets
│   │       └── models/              # Shared data models
│   ├── android/
│   ├── ios/
│   ├── web/
│   ├── windows/
│   ├── macos/
│   ├── linux/
│   └── pubspec.yaml
│
├── turf_owner_app/                  # Flutter — Turf Owner App
│   ├── lib/
│   │   ├── main.dart
│   │   ├── core/
│   │   │   ├── api/
│   │   │   ├── auth/
│   │   │   └── theme/
│   │   ├── features/
│   │   │   ├── dashboard/           # Overview & analytics
│   │   │   ├── turf_management/     # Turf CRUD, slots, pricing
│   │   │   ├── bookings/            # Booking management
│   │   │   └── reports/             # Revenue & reports
│   │   └── shared/
│   │       ├── widgets/
│   │       └── models/
│   ├── android/
│   ├── ios/
│   ├── web/
│   ├── windows/
│   ├── macos/
│   ├── linux/
│   └── pubspec.yaml
│
└── api/                             # Python — FastAPI Backend
    ├── app/
    │   ├── main.py                  # FastAPI app entry point
    │   ├── core/
    │   │   ├── config.py            # Settings & env vars
    │   │   ├── database.py          # DB engine & session
    │   │   ├── tenant.py            # Tenant resolution middleware
    │   │   └── security.py          # JWT & auth helpers
    │   ├── tenants/
    │   │   ├── router.py            # Tenant onboarding endpoints
    │   │   ├── service.py           # Tenant provisioning logic
    │   │   └── schema_manager.py    # PostgreSQL schema creation per tenant
    │   ├── routers/
    │   │   ├── auth.py
    │   │   ├── turfs.py
    │   │   ├── bookings.py
    │   │   ├── payments.py
    │   │   ├── community.py
    │   │   └── users.py
    │   ├── models/                  # SQLAlchemy ORM models
    │   │   ├── user.py
    │   │   ├── turf.py
    │   │   ├── booking.py
    │   │   ├── event.py
    │   │   └── payment.py
    │   ├── schemas/                 # Pydantic request/response schemas
    │   ├── services/                # Business logic layer
    │   ├── tasks/                   # Celery background tasks
    │   └── migrations/              # Alembic migrations
    ├── tests/
    ├── Dockerfile
    ├── docker-compose.yml
    ├── requirements.txt
    └── .env.example
```

---

## Getting Started

### Prerequisites

- Flutter SDK >= 3.x
- Python >= 3.11
- PostgreSQL >= 15
- Redis (for Celery task queue)
- Docker (optional)

---

### Backend Setup (`api/`)

```bash
cd api

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your credentials

# Run database migrations
alembic upgrade head

# Start the API server
uvicorn app.main:app --reload --port 8000
```

### Environment Variables (`api/.env`)

```env
DATABASE_URL=postgresql://user:password@localhost:5432/sportsapp
SECRET_KEY=your_jwt_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

STRIPE_SECRET_KEY=your_stripe_key
GOOGLE_MAPS_API_KEY=your_maps_key

AWS_ACCESS_KEY_ID=your_aws_key
AWS_SECRET_ACCESS_KEY=your_aws_secret
AWS_S3_BUCKET=your_bucket_name

REDIS_URL=redis://localhost:6379/0
```

---

### User App Setup (`user_app/`)

```bash
cd user_app

# Install Flutter dependencies
flutter pub get

# Run on a specific platform
flutter run -d chrome          # Web
flutter run -d android         # Android
flutter run -d ios             # iOS
flutter run -d windows         # Windows
flutter run -d macos           # macOS
flutter run -d linux           # Linux

# Build for production
flutter build web
flutter build apk
flutter build ios
flutter build windows
flutter build macos
flutter build linux
```

---

### Turf Owner App Setup (`turf_owner_app/`)

```bash
cd turf_owner_app

flutter pub get

flutter run -d chrome
flutter run -d android
# ... same platform commands as user_app
```

---

## API Overview

All endpoints are prefixed with `/api/v1` and require the `X-Tenant-ID` header.

| Method | Endpoint                            | Description                     | App          |
|--------|-------------------------------------|---------------------------------|--------------|
| POST   | `/auth/register`                    | Register a new user             | Both         |
| POST   | `/auth/login`                       | Login and get JWT token         | Both         |
| GET    | `/turfs`                            | List turfs for tenant           | User         |
| GET    | `/turfs/{id}`                       | Turf details                    | User         |
| GET    | `/turfs/{id}/slots`                 | Available time slots            | User         |
| POST   | `/bookings`                         | Create a booking                | User         |
| GET    | `/bookings/{id}`                    | Booking details                 | Both         |
| DELETE | `/bookings/{id}`                    | Cancel a booking                | User         |
| POST   | `/turfs`                            | Create a turf                   | Owner        |
| PUT    | `/turfs/{id}`                       | Update turf details             | Owner        |
| GET    | `/owner/bookings`                   | All bookings for owner's turfs  | Owner        |
| GET    | `/owner/analytics`                  | Revenue & booking analytics     | Owner        |
| GET    | `/community/events`                 | List events for tenant          | User         |
| POST   | `/community/events`                 | Create an event                 | User         |
| POST   | `/community/events/{id}/rsvp`       | RSVP to an event                | User         |
| POST   | `/tenants`                          | Provision a new tenant          | Platform     |

---

## Docker Setup

```bash
cd api
docker-compose up --build
```

`docker-compose.yml` spins up:
- FastAPI app
- PostgreSQL
- Redis
- Celery worker

---

## Roadmap

- [ ] Multi-tenant provisioning & onboarding flow
- [ ] User app MVP: turf search, booking, payment
- [ ] Turf owner app MVP: slot management, booking dashboard
- [ ] Community features: events, player matching
- [ ] Push notifications (FCM / APNs)
- [ ] Revenue analytics dashboard
- [ ] Admin super-tenant portal
- [ ] Multi-language support
- [ ] Loyalty points and rewards system

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a pull request

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
