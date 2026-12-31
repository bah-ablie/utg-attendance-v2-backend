# UTG Attendance System V2: Backend

REST API for a **QR code based student attendance management system**, built as my final-year project at the University of The Gambia (UTG).

Lecturers open a class session and get a QR code. Students scan it to mark their attendance. The system keeps the records and produces attendance reports per student and per course.

The React frontend is in [utg-attendance-v2-frontend](https://github.com/bah-ablie/utg-attendance-v2-frontend).

## Features

- Login with **JWT** authentication and bcrypt-hashed passwords
- **Role-based access control** with three roles: student, lecturer and admin
- **QR code sessions** with time-based one-time codes (TOTP); lecturers can regenerate a session's QR code or close the session
- IP tracking for attendance records
- Attendance reports for students (their own) and for lecturers and admins (per session and per course)
- Course management and student enrolment
- Email notifications (Nodemailer)
- User management by admins, including deactivating accounts

## Roles

| Role | Can do |
|---|---|
| **Student** | Mark attendance, view their own attendance and report, view their courses |
| **Lecturer** | Create, close and delete sessions, regenerate QR codes, view attendance and reports for their courses, enrol or remove students |
| **Admin** | Manage courses, users and enrolment, view all sessions and reports |

## Tech stack

Node.js, Express 5, MongoDB with Mongoose, JSON Web Tokens, bcryptjs, speakeasy (TOTP), qrcode, Nodemailer.

## Project structure

```
backend/
├── config/        database connection
├── controllers/   request handling: auth, courses, sessions, attendance
├── middleware/    authentication and role checks
├── models/        User, Course, Session, Attendance
├── routes/        API routes
├── utils/         QR code generation, email sending
└── server.js      entry point
```

## Getting started

You need Node.js 18 or newer and a MongoDB database (a free MongoDB Atlas cluster works).

```bash
git clone https://github.com/bah-ablie/utg-attendance-v2-backend.git
cd utg-attendance-v2-backend
npm install
```

Create a `.env` file in the project folder with these settings:

| Name | What it is |
|---|---|
| `PORT` | Port the server listens on |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Long random text used to sign login tokens |
| `JWT_EXPIRE` | How long a login stays valid |
| `EMAIL_HOST` | SMTP server used to send email |
| `EMAIL_PORT` | SMTP port |
| `EMAIL_USER` | Email account used to send |
| `EMAIL_PASS` | Password or app password for that account |
| `CLIENT_URL` | Address of the frontend app |

Never commit `.env`. It is listed in `.gitignore`.

Start the server:

```bash
npm run dev    # development, restarts on changes
npm start      # production
```

## API routes

Routes are listed by route file. The prefix for each group is set in `server.js`.

**Auth** (`routes/authRoutes.js`)

| Method | Route | Access |
|---|---|---|
| POST | `/register` | Public |
| POST | `/login` | Public |
| GET | `/me` | Logged in |
| PUT | `/change-password` | Logged in |

**Courses** (`routes/courseRoutes.js`)

| Method | Route | Access |
|---|---|---|
| GET | `/` | Logged in |
| GET | `/:id` | Logged in |
| GET | `/my-courses/lecturer` | Lecturer |
| GET | `/my-courses/student` | Student |
| POST | `/` | Admin |
| PUT | `/:id` | Admin |
| DELETE | `/:id` | Admin |
| PUT | `/:id/enroll` | Admin |
| PUT | `/:id/unenroll` | Admin, lecturer |
| PUT | `/:id/lecturer-enroll` | Lecturer |

**Sessions** (`routes/sessionRoutes.js`)

| Method | Route | Access |
|---|---|---|
| POST | `/` | Lecturer |
| GET | `/` | Admin |
| GET | `/my-sessions` | Lecturer |
| GET | `/:id` | Admin, lecturer |
| PUT | `/:id/regenerate-qr` | Lecturer |
| PUT | `/:id/close` | Lecturer |
| DELETE | `/:id` | Lecturer |

**Attendance** (`routes/attendanceRoutes.js`)

| Method | Route | Access |
|---|---|---|
| POST | `/` | Student |
| GET | `/my-attendance` | Student |
| GET | `/my-report` | Student |
| GET | `/session/:sessionId` | Lecturer, admin |
| GET | `/course/:courseId` | Lecturer, admin |
| GET | `/report/:courseId` | Lecturer, admin |

**Users** (`routes/userRoutes.js`)

| Method | Route | Access |
|---|---|---|
| GET | `/` | Admin |
| GET | `/students` | Admin, lecturer |
| GET | `/role/:role` | Admin |
| GET | `/:id` | Admin |
| PUT | `/:id` | Admin |
| DELETE | `/:id` | Admin |
| PUT | `/:id/deactivate` | Admin |

## Author

**Abdoulie Bah**, Computer Science graduate of the University of The Gambia.
GitHub: [@bah-ablie](https://github.com/bah-ablie)
