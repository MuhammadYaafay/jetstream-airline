# Flights Service

## Overview
Flights Service is a microservice component of the JetStream Airline Booking System, responsible for managing flight-related operations including flight schedules, airplane information, airports, and cities. This service provides RESTful APIs for the core flight management functionality.

## Features

- **Flight Management**: Create, read, update, and delete flight information
- **Airplane Management**: Manage airplane details and configurations
- **Airport Management**: Handle airport information and operations
- **City Management**: Manage city data for flight routes
- **RESTful API**: Standardized API endpoints following REST principles
- **Database Integration**: Built with Sequelize ORM for database operations
- **Environment Configuration**: Easy configuration through environment variables

## API Endpoints

### Flights
- `GET /api/v1/flights` - Get all flights
- `POST /api/v1/flights` - Create a new flight
- `GET /api/v1/flights/:id` - Get flight by ID
- `PATCH /api/v1/flights/:id` - Update flight details
- `DELETE /api/v1/flights/:id` - Delete a flight

### Airplanes
- `GET /api/v1/airplanes` - Get all airplanes
- `POST /api/v1/airplanes` - Add a new airplane
- `GET /api/v1/airplanes/:id` - Get airplane by ID
- `PATCH /api/v1/airplanes/:id` - Update airplane details
- `DELETE /api/v1/airplanes/:id` - Remove an airplane

### Airports
- `GET /api/v1/airports` - Get all airports
- `POST /api/v1/airports` - Add a new airport
- `GET /api/v1/airports/:id` - Get airport by ID
- `PATCH /api/v1/airports/:id` - Update airport details
- `DELETE /api/v1/airports/:id` - Remove an airport

### Cities
- `GET /api/v1/cities` - Get all cities
- `POST /api/v1/cities` - Add a new city
- `GET /api/v1/cities/:id` - Get city by ID
- `PATCH /api/v1/cities/:id` - Update city details
- `DELETE /api/v1/cities/:id` - Remove a city

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- MySQL database

### Installation

1. Clone the repository:
   ```bash
   git clone [repository-url]
   cd JetStream-Flights-Service
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   Create a `.env` file in the root directory with the following variables:
   ```
   DB_USERNAME=your_db_username
   DB_PASSWORD=your_db_password
   DB_NAME=your_database_name
   DB_HOST=localhost
   DB_DIALECT=mysql
   ```

4. Run migrations:
   ```bash
   npx sequelize db:migrate
   ```

5. Start the development server:
   ```bash
   npm run dev
   ```

   The server will start on `http://localhost:3000` by default.

## Development

### Running Tests
[Add test instructions here when tests are implemented]

### Linting
[Add linting instructions if applicable]

### Database Migrations
To create a new migration:
```bash
npx sequelize migration:generate --name your-migration-name
```

To run migrations:
```bash
npx sequelize db:migrate
```

To undo the last migration:
```bash
npx sequelize db:migrate:undo
```

## Environment Variables

- `PORT` - Port on which the server runs (default: 3000)
- `DB_USERNAME` - Database username
- `DB_PASSWORD` - Database password
- `DB_NAME` - Database name
- `DB_HOST` - Database host (default: localhost)
- `DB_DIALECT` - Database dialect (default: mysql)

## Dependencies

- express: ^4.17.1
- sequelize: ^6.6.2
- mysql2: ^2.2.5
- dotenv: ^8.2.0
- winston: ^3.3.3
- http-status-codes: ^2.1.4

## License

[Specify your license here]

## Contributing

[Add contribution guidelines here]