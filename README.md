# RideShare Backend Application

A comprehensive ride-sharing backend application built with Spring Boot and MongoDB, featuring JWT-based authentication and role-based access control.

## Features

- User registration and authentication with JWT
- Role-based authorization (USER and DRIVER roles)
- Ride request management
- Driver ride acceptance workflow
- Ride completion tracking
- Input validation with detailed error messages
- Global exception handling

## Tech Stack

- Java 17
- Spring Boot 3.2.0
- Spring Security
- Spring Data MongoDB
- JWT (JSON Web Tokens)
- Lombok
- Maven

## Project Structure

```
src/main/java/org/example/rideshare/
├── model/              # Entity classes (User, Ride)
├── repository/         # MongoDB repositories
├── service/            # Business logic layer
├── controller/         # REST API endpoints
├── config/             # Security and JWT configuration
├── dto/                # Data Transfer Objects with validation
├── exception/          # Custom exceptions and global handler
└── util/               # JWT utility class
```

## Prerequisites

- Java 17 or higher
- Maven 3.6+
- MongoDB running on localhost:27017

## Getting Started

### 1. Clone the repository

```bash
cd /path/to/SpringBoot
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env` and update with your credentials:

```bash
cp .env.example .env
```

Edit `.env` with your MongoDB Atlas credentials:
```properties
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/?appName=rideshare
MONGODB_DATABASE=rideshare
JWT_SECRET=your-secret-key-here
JWT_EXPIRATION=86400000
```

**Important:** Never commit `.env` to version control. It's already in `.gitignore`.

### 3. Build the project

```bash
mvn clean install
```

### 4. Run the application

**Option 1: Using the run script (loads .env automatically)**
```bash
./run.sh
```

**Option 2: Export environment variables manually**
```bash
export MONGODB_URI="your-mongodb-uri"
export MONGODB_DATABASE="rideshare"
mvn spring-boot:run
```

**Option 3: Use default localhost MongoDB**
```bash
mvn spring-boot:run
```

The application will start on `http://localhost:8081`

## API Endpoints

### Authentication

#### Register User
```bash
POST /api/auth/register
Content-Type: application/json

{
  "username": "john",
  "password": "1234",
  "role": "ROLE_USER"
}
```

#### Register Driver
```bash
POST /api/auth/register
Content-Type: application/json

{
  "username": "driver1",
  "password": "abcd",
  "role": "ROLE_DRIVER"
}
```

#### Login
```bash
POST /api/auth/login
Content-Type: application/json

{
  "username": "john",
  "password": "1234"
}
```

Response:
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "username": "john",
  "role": "ROLE_USER"
}
```

### Ride Operations (User)

#### Create Ride
```bash
POST /api/v1/rides
Authorization: Bearer <token>
Content-Type: application/json

{
  "pickupLocation": "Koramangala",
  "dropLocation": "Indiranagar"
}
```

#### Get My Rides
```bash
GET /api/v1/user/rides
Authorization: Bearer <token>
```

### Driver Operations

#### View Pending Ride Requests
```bash
GET /api/v1/driver/rides/requests
Authorization: Bearer <token>
```

#### Accept Ride
```bash
POST /api/v1/driver/rides/{rideId}/accept
Authorization: Bearer <token>
```

### Complete Ride

```bash
POST /api/v1/rides/{rideId}/complete
Authorization: Bearer <token>
```

## Ride Status Flow

```
REQUESTED → ACCEPTED → COMPLETED
```

- **REQUESTED**: Ride created by user
- **ACCEPTED**: Driver accepts the ride
- **COMPLETED**: Ride marked as complete

## Authentication Flow

1. User registers or logs in
2. Server returns JWT token
3. Client stores token
4. Client sends token in Authorization header for all subsequent requests
5. Server validates token and grants access based on user role

## Error Handling

The application uses global exception handling with structured error responses:

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Pickup location is required",
  "timestamp": "2025-01-20T12:00:00Z"
}
```

Error types:
- `VALIDATION_ERROR`: Input validation failures
- `NOT_FOUND`: Resource not found
- `BAD_REQUEST`: Invalid request or business logic violation
- `INTERNAL_SERVER_ERROR`: Unexpected errors

## Security

- Passwords are encrypted using BCrypt
- JWT tokens expire after 24 hours
- Role-based access control enforces permissions
- Stateless session management

## Testing with cURL

### Complete Workflow Example

```bash
# 1. Register a user
curl -X POST http://localhost:8081/api/auth/register \
-H "Content-Type: application/json" \
-d '{"username":"john","password":"1234","role":"ROLE_USER"}'

# 2. Register a driver
curl -X POST http://localhost:8081/api/auth/register \
-H "Content-Type: application/json" \
-d '{"username":"driver1","password":"abcd","role":"ROLE_DRIVER"}'

# 3. Login as user (save the token)
curl -X POST http://localhost:8081/api/auth/login \
-H "Content-Type: application/json" \
-d '{"username":"john","password":"1234"}'

# 4. Create a ride (replace <USER_TOKEN>)
curl -X POST http://localhost:8081/api/v1/rides \
-H "Authorization: Bearer <USER_TOKEN>" \
-H "Content-Type: application/json" \
-d '{"pickupLocation":"Koramangala","dropLocation":"Indiranagar"}'

# 5. Login as driver (save the token)
curl -X POST http://localhost:8081/api/auth/login \
-H "Content-Type: application/json" \
-d '{"username":"driver1","password":"abcd"}'

# 6. View pending rides (replace <DRIVER_TOKEN>)
curl -X GET http://localhost:8081/api/v1/driver/rides/requests \
-H "Authorization: Bearer <DRIVER_TOKEN>"

# 7. Accept a ride (replace <DRIVER_TOKEN> and <RIDE_ID>)
curl -X POST http://localhost:8081/api/v1/driver/rides/<RIDE_ID>/accept \
-H "Authorization: Bearer <DRIVER_TOKEN>"

# 8. Complete the ride (replace <DRIVER_TOKEN> and <RIDE_ID>)
curl -X POST http://localhost:8081/api/v1/rides/<RIDE_ID>/complete \
-H "Authorization: Bearer <DRIVER_TOKEN>"
```

## Configuration

### Environment Variables

The application uses environment variables for sensitive configuration:

| Variable | Description | Default |
|----------|-------------|---------|
| `MONGODB_URI` | MongoDB connection string | `mongodb://localhost:27017/rideshare` |
| `MONGODB_DATABASE` | Database name | `rideshare` |
| `JWT_SECRET` | Secret key for JWT signing | (default provided) |
| `JWT_EXPIRATION` | Token expiration time in ms | `86400000` (24 hours) |

### Security Best Practices

1. **Never commit `.env` to version control** - Already excluded in `.gitignore`
2. **Use strong JWT secrets** - Generate using: `openssl rand -base64 64`
3. **Rotate credentials regularly** - Update MongoDB password periodically
4. **Restrict MongoDB network access** - Whitelist specific IPs in MongoDB Atlas
5. **Use HTTPS in production** - Never send credentials over HTTP

## Development Notes

- The project follows clean architecture principles with separated concerns
- DTOs are used for request/response handling
- MongoDB is used for flexible schema design
- All endpoints are secured except authentication endpoints
- Comprehensive validation ensures data integrity

## License

This project is created for educational purposes.
