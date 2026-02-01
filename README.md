# Flight Booking Service

A microservice for handling flight bookings and payments as part of the JetStream Airlines platform.

## Features

- Create new flight bookings
- Process payments for bookings
- RESTful API endpoints
- Built with Node.js, Express, and Sequelize ORM
- MySQL database support
- Structured project following clean architecture principles

## API Endpoints

### Bookings
- `POST /api/v1/bookings` - Create a new flight booking
- `POST /api/v1/bookings/payments` - Process payment for a booking

## Project Structure

```
src/
├── config/           # Configuration files and environment variables
├── controllers/      # Request handlers
├── middlewares/      # Custom middleware functions
├── migrations/       # Database migrations
├── models/           # Sequelize models
├── repositories/     # Database interaction layer
├── routes/           # API route definitions
├── services/         # Business logic
└── utils/            # Helper functions and utilities
```

## Prerequisites

- Node.js (v14 or higher)
- MySQL (v5.7 or higher)
- npm (v6 or higher)

## Setup Instructions

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd JetStream-Flights_Booking_Service
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   Create a `.env` file in the root directory with the following variables:
   ```env
   PORT=3000
   FLIGHT_SERVICE_URL=<flight-service-url>
   DB_USERNAME=<database-username>
   DB_PASSWORD=<database-password>
   DB_NAME=<database-name>
   DB_HOST=<database-host>
   DB_DIALECT=mysql
   ```

4. Initialize the database:
   ```bash
   npx sequelize db:create
   npx sequelize db:migrate
   ```

5. Start the development server:
   ```bash
   npm run dev
   ```
   The service will be available at `http://localhost:3000`

## Development

- The server will automatically restart when you make changes to the code (using nodemon)
- Follow the existing code structure and patterns when adding new features
- Make sure to write tests for new functionality

## Environment Variables

- `PORT` - Port on which the server will run (default: 3000)
- `FLIGHT_SERVICE_URL` - URL of the Flight Service for flight information
- `DB_*` - Database connection configuration
- `NODE_ENV` - Environment (development, test, production)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a pull request