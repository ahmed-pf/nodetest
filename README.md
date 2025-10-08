# Express.js Application

A basic Express.js application with essential routes and functionality.

## Features

- JSON and URL-encoded body parsing
- Health check endpoint
- Dynamic user routes with parameters
- POST endpoint for creating users with validation
- 404 handler for undefined routes
- Error handling middleware
- Configurable PORT environment variable

## Routes

- `GET /` - Welcome message with timestamp
- `GET /health` - Health check status
- `GET /users/:id` - Get user by ID
- `POST /users` - Create a new user

## Setup

1. Clone or download the repository
2. Install dependencies: `npm install`
3. Start the application: `npm start` or `npm run dev`

## Environment Variables

- `PORT` - Port number for the server (defaults to 3000)

## Development

- Use `npm run dev` to start the server with auto-restart on file changes