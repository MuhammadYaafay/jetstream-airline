# JetStream Airline

A consolidated monorepo for the JetStream airline booking system, bringing together the UI and backend services that were previously split across separate repositories. Each service keeps its original commit history, imported as a subtree.

## Architecture

```
jetstream-airline/
├── ui/               Next.js frontend (flight search, booking, check-in, account)
├── flight-service/   Node.js/Express microservice: flights, airplanes, airports, cities
└── booking-service/  Node.js/Express microservice: bookings and payments
```

The two backend services communicate over REST (`booking-service` calls `flight-service` to validate flights/seats). Each has its own database connection and runs independently.

## Stack

- **UI**: Next.js, TypeScript, shadcn/ui (Radix + Tailwind CSS)
- **Services**: Node.js, Express, Sequelize ORM, MySQL
- **Logging**: Winston
- **Inter-service calls**: Axios

## Running locally

Each folder is set up independently — install and configure each before running:

```bash
cd ui && npm install && npm run dev

cd flight-service && npm install
# set up a MySQL database and environment variables (see src/config), then:
npm run dev

cd booking-service && npm install
# set up a MySQL database and environment variables (see src/config), then:
npm run dev
```

`booking-service` needs `flight-service` running and reachable to validate bookings.

## Project background

Built solo as a learning project exploring a microservices architecture for an airline booking flow. All commits across the original repositories were authored by the same account, so this was not a team effort.

## Note on history

This repo merges three previously separate repositories (UI, flight service, booking service) via `git subtree`, keeping each one's commit history intact. A fourth repo, `JetStream-Airline_Management_System_MicroServices_API`, aggregated the flight and booking services into one place but was identical in content to the two standalone service repos — it wasn't imported separately to avoid duplicating the same code and history twice.
