# Sports Turf Booking & Community App

A platform for booking sports turfs and connecting with local sports communities.

---

## Overview

This app allows users to discover and book sports turfs near them while also engaging with a sports community — find teammates, join events, and stay updated on local sports activities.

---

## Features

### Turf Booking
- Browse and search sports turfs by location, sport type, and availability
- Real-time slot availability and instant booking
- Hourly and full-day booking options
- Booking history and upcoming reservations dashboard
- Online payment with multiple payment gateway support
- Cancellation and refund management
- Turf ratings and reviews

### Community
- Create and join local sports communities by sport type or area
- Post and discover local pickup games and events
- Player profiles with sport preferences and skill levels
- Team formation and player matching
- Event RSVP and attendance tracking
- In-app messaging between players and team organizers

### Turf Owner / Admin
- Turf registration and profile management
- Manage time slots, pricing, and availability
- View and manage bookings
- Revenue analytics and reporting
- Respond to reviews

---

## Tech Stack

| Layer        | Technology              |
|--------------|-------------------------|
| Frontend     | React Native (iOS & Android) |
| Backend      | Node.js / Express       |
| Database     | PostgreSQL               |
| Auth         | JWT + OAuth 2.0          |
| Payments     | Stripe / Razorpay        |
| Maps         | Google Maps API          |
| Storage      | AWS S3                   |
| Realtime     | Socket.io                |
| Hosting      | AWS / GCP                |

---

## Getting Started

### Prerequisites

- Node.js >= 18.x
- PostgreSQL >= 14
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/rajathecoder/mysportsproject.git
cd mysportsproject

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration

# Run database migrations
npm run migrate

# Start the development server
npm run dev
```

### Environment Variables

```env
DATABASE_URL=postgresql://user:password@localhost:5432/sportsapp
JWT_SECRET=your_jwt_secret
STRIPE_SECRET_KEY=your_stripe_key
GOOGLE_MAPS_API_KEY=your_maps_key
AWS_ACCESS_KEY_ID=your_aws_key
AWS_SECRET_ACCESS_KEY=your_aws_secret
AWS_S3_BUCKET=your_s3_bucket
```

---

## Project Structure

```
mysportsproject/
├── client/                 # React Native frontend
│   ├── screens/
│   │   ├── booking/        # Turf browsing & booking screens
│   │   ├── community/      # Community & events screens
│   │   └── profile/        # User profile screens
│   ├── components/         # Reusable UI components
│   └── navigation/         # App navigation config
│
├── server/                 # Node.js backend
│   ├── routes/             # API route handlers
│   ├── controllers/        # Business logic
│   ├── models/             # Database models
│   ├── middleware/         # Auth, validation middleware
│   └── services/           # External service integrations
│
├── database/
│   └── migrations/         # DB migration files
│
└── docs/                   # Additional documentation
```

---

## API Overview

| Method | Endpoint                      | Description                  |
|--------|-------------------------------|------------------------------|
| GET    | `/api/turfs`                  | List all turfs               |
| GET    | `/api/turfs/:id`              | Get turf details             |
| GET    | `/api/turfs/:id/slots`        | Get available time slots     |
| POST   | `/api/bookings`               | Create a booking             |
| GET    | `/api/bookings/:id`           | Get booking details          |
| DELETE | `/api/bookings/:id`           | Cancel a booking             |
| GET    | `/api/community/events`       | List community events        |
| POST   | `/api/community/events`       | Create an event              |
| POST   | `/api/community/events/:id/rsvp` | RSVP to an event          |
| GET    | `/api/users/:id/profile`      | Get user profile             |

---

## Roadmap

- [ ] MVP: Turf search, booking, and payment
- [ ] User profiles and reviews
- [ ] Community posts and events
- [ ] Team and player matching
- [ ] Push notifications
- [ ] Admin dashboard for turf owners
- [ ] Analytics and reporting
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

---

## Contact

For questions or support, open an issue on [GitHub](https://github.com/rajathecoder/mysportsproject/issues).
