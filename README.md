# JWT Authentication with Spring Boot and React

## Project Structure
- `backend/` - Spring Boot application with JWT authentication
- `frontend/` - React application with protected routes and RBAC

## Pre-configured Users
- **User 1**: username: `user`, password: `password`, role: `ROLE_USER`
- **User 2**: username: `admin`, password: `admin`, role: `ROLE_ADMIN`

## Backend Setup (Spring Boot)

### Prerequisites
- Java 17+
- Maven

### Run Backend
```bash
cd backend
mvn spring-boot:run
```
Backend runs on `http://localhost:8080`

### API Endpoints
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login and get JWT token
- `GET /api/dashboard` - Protected endpoint (requires JWT)

## Frontend Setup (React)

### Prerequisites
- Node.js 16+
- npm

### Install Dependencies
```bash
cd frontend
npm install
```

### Run Frontend
```bash
npm start
```
Frontend runs on `http://localhost:3000`

## Testing the Application

1. **Start Backend**: Run Spring Boot application (port 8080)
2. **Start Frontend**: Run React application (port 3000)
3. **Login as User**: Use `user/password` - Dashboard shows without admin section
4. **Login as Admin**: Use `admin/admin` - Dashboard shows "Admin Only" button and text
5. **Test Protected Route**: Try accessing `/dashboard` without login - redirects to login
6. **Test JWT**: Login creates token in localStorage, used for API calls

## Features Implemented

### Backend (35%)
- ✅ Spring Security configuration
- ✅ In-memory users (ROLE_USER, ROLE_ADMIN)
- ✅ JWT generation on login
- ✅ JWT validation filter
- ✅ Protected /api/dashboard endpoint

### Frontend (35%)
- ✅ Login component with form
- ✅ Token storage in localStorage
- ✅ Protected route wrapper
- ✅ Dashboard component
- ✅ Client-side routing with react-router-dom

### RBAC (15%)
- ✅ Dashboard UI adapts based on role
- ✅ "Admin Only" button visible only for ROLE_ADMIN
- ✅ Role-specific text block for admins

### Integration (15%)
- ✅ CORS configuration for React-Spring Boot communication
- ✅ JWT sent as Bearer token in Authorization header
- ✅ Seamless API integration

## Security Features
- Passwords encrypted with BCrypt
- Stateless JWT authentication
- Token expiration (24 hours)
- Protected routes on both frontend and backend
