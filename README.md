# E-Library Management System

A full-stack MERN application designed to streamline library operations, including book management, user borrowing records, fine calculation, overdue notifications, and administrative workflows.

## Project Structure

```text
├── client/                         # React frontend (Vite, Tailwind CSS, Redux Toolkit)
│   ├── src/
│   │   ├── assets/                 # UI images and icons
│   │   ├── components/             # Dashboard and management views
│   │   ├── layout/                 # Header and sidebar navigation
│   │   ├── pages/                  # Login, Register, OTP, Password Reset, Home
│   │   ├── popups/                 # Add Book, Borrow, Return, and Details modals
│   │   ├── store/                  # Redux Toolkit store and slices
│   │   └── utils/                  # API base URL configuration
│   └── package.json
│
├── server/                         # Express.js backend
│   ├── config/                     # Environment configuration
│   ├── controller/                 # Authentication, Book, Borrow, and User logic
│   ├── database/                   # MongoDB connection setup
│   ├── middlewares/                # Authentication, Authorization, Error Handling
│   ├── models/                     # Mongoose schemas (User, Book, Borrow)
│   ├── routes/                     # Express API routes
│   ├── services/                   # Automated cron jobs and notifications
│   ├── utils/                      # Email templates, JWT, and fine calculator
│   └── server.js                   # Server entry point
│
└── package.json                    # Root scripts for client and server
```

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB (local installation or MongoDB Atlas)
- Git
- SMTP credentials for email services
- Cloudinary account (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/Ayushb690/Outr_New_library_repo.git

cd Outr_New_library_repo
```

### 2. Environment Configuration

Copy the example environment file:

```bash
cp server/config/config.env.example server/config/config.env
```

Configure the following environment variables in `server/config/config.env`:

```env
PORT=4000
FRONTEND_URL=http://localhost:5173

MONGO_URI=mongodb://127.0.0.1:27017/LibraryDB

SMTP_HOST=smtp.gmail.com
SMTP_SERVICE=gmail
SMTP_PORT=465
SMTP_MAIL=your_email@gmail.com
SMTP_PASSWORD=your_app_password

JWT_SECRET_KEY=your_jwt_secret_key
JWT_EXPIRE=3d
COOKIE_EXPIRE=3

CLOUDINARY_CLIENT_NAME=your_cloudinary_name
CLOUDINARY_CLIENT_API=your_cloudinary_api
CLOUDINARY_CLIENT_SECRET=your_cloudinary_secret
```

**Note:** Replace the placeholder values with your actual credentials. Cloudinary configuration is optional for the initial admin registration flow, as the application supports a fallback when credentials are unavailable.

### 3. Install Dependencies

Install backend dependencies:

```bash
cd server
npm install
```

Install frontend dependencies:

```bash
cd ../client
npm install
```

### 4. Run the Development Servers

Open two terminals from the project root directory.

**Terminal 1 – Backend**

```bash
npm run server:dev
```

Backend runs on port `4000`.

**Terminal 2 – Frontend**

```bash
npm run client
```

Frontend runs on port `5173`.

### 5. Build for Production

Build the frontend application:

```bash
npm run client:build
```

---

## Key Fixes and Improvements

The project includes several structural improvements, backend corrections, frontend fixes, and authentication enhancements.

### 1. Project Structure and Configuration

- Renamed the `backend/` directory to `server/` and updated internal imports and configuration paths.
- Removed Git merge-conflict markers from `server/config/config.env`.
- Implemented directory-independent environment configuration loading using `path.join(__dirname, ...)`.
- Centralized frontend API endpoint configuration through the `VITE_API_URL` environment variable.

### 2. Authentication and Admin Setup

- Resolved the initial administrator registration deadlock, allowing the first admin to register without an existing authenticated admin session.
- Added an Admin Setup modal accessible directly from the Login page.
- Implemented an optional Cloudinary fallback to prevent admin registration failures when Cloudinary credentials are unavailable.
- Improved email verification and error handling by awaiting `sendVerificationCode` and `sendEmail` operations.
- Added a safe fallback for cookie expiration settings in `sendToken.js`.

### 3. Backend Bug Fixes

- Corrected the `/my-borrowed-books` endpoint in `borrowRouter.js` to invoke `borrowedBooks` instead of `getBorrowedBooksForAdmin`.
- Fixed the server listening configuration and port fallback in `server.js`.
- Improved cross-origin resource sharing (CORS) configuration through normalized URL matching.
- Strengthened error handling across email and authentication workflows.

### 4. Frontend and UI Improvements

- Corrected CSS utility class typos across multiple modal components.
- Removed the global horizontal overflow restriction that interfered with data-table scrolling.
- Improved Login, Register, and OTP page responsiveness using a consistent split-screen layout.
- Repositioned Back buttons in `OTP.jsx` and `ResetPassword.jsx` to prevent off-screen rendering.
- Corrected the Login button label from `VERIFY` to `SIGN IN` and implemented active loading states.
- Fixed the My Borrowed Books sidebar navigation visibility and incorrect destination.
- Restored the missing click handler for the Update Credentials button.

### 5. Book Management and Data Handling

- Restored the missing ISBN field in `AddBookPopup.jsx`.
- Corrected the quantity input handling, which previously overwrote the book title.
- Fixed the BookManagement table rendering issue involving `{book.quantity}` in the action buttons cell.
- Resolved the `useBorrowedBooks` / `userBorrowedBooks` naming inconsistency in `MyBorrowedBooks.jsx`.
- Fixed the `data.getFullyear()` reference error that caused the My Borrowed Books component to crash.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Styling | Tailwind CSS |
| State Management | Redux Toolkit |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt |
| Email Services | SMTP |
| Media Management | Cloudinary |
| Background Jobs | Node Cron |
| Configuration | dotenv |

## Security and Configuration

- Keep sensitive credentials in environment variables.
- Never commit `config.env` or other files containing secrets.
- Use strong JWT secrets and secure database credentials.
- Restrict administrative operations through appropriate authorization middleware.
- Configure production frontend and backend URLs before deployment.

## Future Enhancements

- Advanced book search and filtering.
- Library usage analytics and reporting.
- Enhanced inventory management.
- Improved overdue notification workflows.
- Book recommendation functionality.
- Performance and scalability improvements.

## Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement and test your changes.
4. Commit your changes.
5. Submit a pull request.

## License

Refer to the repository's LICENSE file for licensing information.

---

**Developed for Odisha University of Technology and Research (OUTR), Bhubaneswar.**
