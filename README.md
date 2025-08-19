# Landing Page

This is the landing page for The Program - a sports management platform. It provides a clean entry point for users to learn about the platform and authenticate into the main application.

## Features

- Modern, responsive design
- Professional sports management theme
- Integration with existing authentication system
- OAuth support (Google, Apple)
- Smooth animations and UI/UX
- Independent deployment from main app

## Development

### Prerequisites
- Node.js 18+
- npm 9+

### Getting Started

1. Install dependencies:
```bash
npm install
```

2. Start development server:
```bash
npm run dev
```

The landing page will be available at `http://localhost:4000`.

### Environment Variables

Create a `.env` file in the landing directory with:

```env
VITE_API_URL=http://localhost/api
VITE_APP_URL=http://localhost/app
```

## Production Build

```bash
npm run build
```

The built files will be in the `dist` directory.

## Docker

The landing page is containerized and runs on nginx in production:

```bash
# Build the Docker image
docker build -t landing-page .

# Run the container
docker run -p 80:80 landing-page
```

## Routing

- `/` - Main landing page with hero section and features
- `/login` - Login page that redirects to main app after authentication

## Architecture

The landing page is completely separate from the frontend application:
- Landing page serves at `/` (root)
- Main app serves at `/app/*`
- API serves at `/api/*`

This separation allows for independent development and deployment of the landing experience.
