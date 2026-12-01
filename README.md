<div align="center">

# PlayChrono — Backend

### REST API for a sports ground scheduling and booking application, powered by Node.js, Express, Firebase Authentication, and Cloud Firestore.

![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-5-000000?logo=express&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Admin%20SDK-FFCA28?logo=firebase&logoColor=black)
![Firestore](https://img.shields.io/badge/Database-Cloud%20Firestore-FFCA28?logo=firebase&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-CommonJS-F7DF1E?logo=javascript&logoColor=black)

</div>

---

## Overview

PlayChrono is a sports ground scheduling and booking system. This repository contains the Node.js and Express backend that provides REST API endpoints for user registration and login, sports-ground availability, booking management, notices, captain information, and administrator dashboard statistics.

Firebase Authentication is used to manage user accounts, while Cloud Firestore stores user profiles, bookings, and notices. The backend is designed to work with the companion Expo/React Native mobile application.

## Key Features

- **User Registration:** Creates user accounts using Firebase Authentication and stores additional profile information in Firestore.
- **User Login:** Authenticates users through the Firebase Authentication REST API and returns an ID token with user details.
- **Role-aware Profiles:** Supports student/player, captain, and admin-related application workflows; captain profiles can include sport and team information.
- **Sports Ground Availability:** Generates grounds and time slots based on the selected sport and checks confirmed bookings for availability.
- **Booking Management:** Creates bookings, retrieves captain booking history, retrieves daily/all bookings, and supports booking deletion.
- **Booking Conflict Checks:** Uses Firestore transaction logic to check for overlapping confirmed time slots before creating a booking.
- **Notice Management:** Creates notices and retrieves the latest notices for application users.
- **Captain Listing:** Provides a list of registered captain profiles.
- **Admin Dashboard Statistics:** Returns registered captain count, total bookings, and today's confirmed bookings.
- **Configurable Ground Schedule:** Defines the number of grounds and operating hours for each supported sport.

## Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express 5 | REST API framework |
| Firebase Admin SDK | Server-side Firebase access |
| Firebase Authentication | User account creation and identity |
| Cloud Firestore | Users, bookings, and notices data |
| dotenv | Environment variable configuration |
| CORS | Cross-origin API access |

## Application Modules

| Module | Responsibility |
|---|---|
| `authController` | Registration, login, and profile updates |
| `bookingsController` | Availability, booking creation, booking history, and booking administration |
| `noticesController` | Create and retrieve notices |
| `usersController` | Retrieve captain profiles |
| `adminController` | Dashboard statistics |
| `groundConfig` | Sport-specific grounds and time-slot generation |
| `firebase` | Firebase Admin SDK and Firestore initialization |

## API Routes

All endpoints are mounted under the following base paths.

| Area | Method | Endpoint | Purpose |
|---|---|---|---|
| Health check | GET | `/` | Check whether the backend is running |
| Authentication | POST | `/api/auth/register` | Register a user |
| Authentication | POST | `/api/auth/login` | Log in a user |
| Profile | PUT | `/api/auth/update-profile/:uid` | Update user profile details |
| Availability | GET | `/api/bookings/available?sport=...&date=...` | Get available grounds and slots |
| Bookings | POST | `/api/bookings` | Create a booking |
| Bookings | GET | `/api/bookings/my-bookings/:captainId` | Get a captain's bookings |
| Bookings | GET | `/api/bookings/today` | Get today's bookings |
| Bookings | GET | `/api/bookings/all` | Get all bookings |
| Bookings | DELETE | `/api/bookings/:bookingId` | Delete a booking |
| Users | GET | `/api/users/captains` | List captains |
| Notices | GET | `/api/notices` | Retrieve notices |
| Notices | POST | `/api/notices` | Create a notice |
| Admin | GET | `/api/admin/stats` | Retrieve dashboard statistics |

## Supported Sports and Scheduling

The ground configuration currently includes:

- Rugby
- Elle
- Cricket
- Football
- Track Events
- Volleyball
- Badminton
- Table Tennis

Ground counts and operating hours are configured in `src/utils/groundConfig.js`. Most configured sports use two-hour time slots. Availability is calculated against confirmed bookings stored in Firestore.

## Project Structure

```text
PlayChrono_Backend/
├── server.js
├── src/
│   ├── app.js
│   ├── config/
│   │   └── firebase.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── bookingsController.js
│   │   ├── noticesController.js
│   │   ├── usersController.js
│   │   └── adminController.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── bookingRoutes.js
│   │   ├── noticeRoutes.js
│   │   ├── userRoutes.js
│   │   └── adminRoutes.js
│   └── utils/
│       └── groundConfig.js
├── package.json
└── package-lock.json
```

## Getting Started

### Prerequisites

- Node.js (LTS recommended)
- npm
- A Firebase project with Authentication and Cloud Firestore enabled
- Firebase service-account credentials
- Firebase Web API key for the login flow

### 1. Clone the repository

```bash
git clone https://github.com/Mathu2103/PlayChrono_Backend.git
cd PlayChrono_Backend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure Firebase credentials

The backend initializes Firebase Admin using:

```text
src/config/firebase-key.json
```

Create/download a service-account key from your Firebase project and place it at that path. **Do not commit this file or share it publicly.** Add it to `.gitignore` and provide credentials securely through your deployment environment.

The login controller also reads `FIREBASE_WEB_API_KEY` from environment variables. Create a `.env` file in the project root:

```env
PORT=5000
FIREBASE_WEB_API_KEY=your_firebase_web_api_key
```

Keep real credentials private. The repository's Firebase initialization currently expects the service-account JSON at the path shown above; adjust the implementation if you prefer environment-based credentials.

### 4. Start the backend

Development:

```bash
npm run dev
```

Or:

```bash
npm start
```

The server listens on port `5000` by default, or on the port supplied through `PORT`.

### 5. Check the server

Open:

```text
http://localhost:5000/
```

Expected response:

```json
{
  "message": "PlayChrono Backend is running!"
}
```

## Frontend Integration

The companion mobile application is maintained in a separate repository:

[PlayChrono Frontend](https://github.com/Mathu2103/PlayChrono_Frontend)

The frontend's `config.ts` currently points to a LAN address (`http://192.168.1.47:5000`). Update `API_BASE_URL` to the correct backend address for your own development device or deployment. A physical phone and computer must be able to reach each other over the network when using a local server.

## Security Notes

- Never commit `firebase-key.json`, `.env`, private keys, or other credentials.
- Configure Firebase Authentication and Firestore security rules for your application.
- Review authorization checks before deploying. The route definitions shown in this repository do not attach a general authentication middleware to every route.
- Use HTTPS and restrict CORS origins appropriately in production.
- Avoid logging sensitive request bodies in production.

## Credits

This repository is maintained as a fork/continuation for learning and further development. Preserve attribution to the original project contributors and follow the repository's license when reusing or distributing the code.

---

<div align="center">

**PlayChrono — Backend**

</div>
