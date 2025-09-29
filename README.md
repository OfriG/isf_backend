# ISF Backend API

## Overview
This is the Strapi backend API for the ISF project, providing content management and API endpoints for the frontend application.

## Technology Stack
- **Strapi v5.24.1** - Headless CMS
- **SQLite** - Database (development)
- **Node.js** - Runtime environment

## Project Structure
```
├── config/          # Strapi configuration files
├── src/
│   ├── api/         # API routes and controllers
│   ├── components/  # Reusable components
│   └── extensions/  # Strapi extensions
├── database/        # Database migrations
├── public/          # Static files and uploads
└── types/           # TypeScript definitions
```

## Setup and Installation

### Prerequisites
- Node.js (18.x or higher)
- npm or yarn

### Installation
1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   ```bash
   cp .env.example .env
   ```
   Update the `.env` file with your configuration.

4. Start the development server:
   ```bash
   npm run dev
   ```

The API will be available at `http://localhost:1337`

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run strapi` - Access Strapi CLI

## API Endpoints

### Content Types
- `/api/sections` - Website sections
- `/api/site-setting` - Site configuration and settings

### Admin Panel
Access the admin panel at `http://localhost:1337/admin`

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `HOST` | Server host | `0.0.0.0` |
| `PORT` | Server port | `1337` |
| `DATABASE_CLIENT` | Database type | `sqlite` |
| `JWT_SECRET` | JWT secret key | Required |
| `ADMIN_JWT_SECRET` | Admin JWT secret | Required |
| `APP_KEYS` | Application keys | Required |
| `FRONTEND_URL` | Frontend URL for CORS | `http://localhost:3000` |

## Production Deployment

1. Set production environment variables
2. Build the application:
   ```bash
   npm run build
   ```
3. Start the server:
   ```bash
   npm start
   ```

## CORS Configuration
The API is configured to accept requests from the frontend application. Update the `FRONTEND_URL` environment variable for production deployment.

## Support
For support and questions, please refer to the [Strapi documentation](https://docs.strapi.io/).
# isf_backend
