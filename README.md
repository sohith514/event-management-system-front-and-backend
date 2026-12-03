# Event Management System (Aura Events)

Aura Events is a full-stack web app for booking event services. Users can browse services, add them to a cart, and submit a booking. Administrators can review bookings and see the services and contact details associated with each one.

**Tech stack:** React, TypeScript, Tailwind CSS, Node.js, Express, MySQL, and JWT.

## My contribution

I worked on user and admin authentication, REST APIs, and MySQL integration. I also tested API requests and debugged authentication and database issues.

## Run locally

1. Install Node.js with npm, and start a local MySQL server.
2. Clone this repository and install the three sets of dependencies:

   ```bash
   git clone https://github.com/sohith514/event-management-system-front-and-backend.git
   cd event-management-system-front-and-backend/project
   npm install
   npm --prefix client install
   npm --prefix server install
   ```

3. Inside `project/server`, copy [`.env.example`](project/server/.env.example) to `.env`. Fill in your local MySQL settings and set a private `JWT_SECRET`. For local development, keep the API port at `5000` to match the Vite proxy. The server initializes the database and tables on startup, so the configured local MySQL account needs permission to create them.
4. From the `project` directory, run `npm run dev`. Open the URL printed by Vite (normally `http://localhost:5173`). The API listens on `http://localhost:5000`.

See the [project guide](project/README.md) for the database schema and API endpoints.
