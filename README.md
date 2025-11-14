# Chatbot Frontend

A modern, responsive chat interface built with Next.js that provides a ChatGPT-like experience for interacting with the chatbot backend.

## Features

- 🎯 **ChatGPT-like Interface**: Clean, modern design similar to ChatGPT and open-webui
- 📱 **Fully Responsive**: Works seamlessly on desktop, tablet, and mobile devices
- 🔄 **Fresh Conversations**: Each chat is a new conversation with no persistent storage
- ⚡ **Real-time Responses**: Live chat with loading indicators and smooth animations
- 🌙 **Dark Mode Support**: Built-in dark mode support via Tailwind CSS
- 🚀 **Fast Loading**: Optimized Next.js application with server-side rendering
- 🎨 **Beautiful UI**: Modern styling with Tailwind CSS and Lucide React icons

## Getting Started

### Development

1. Install dependencies:
   ```bash
   npm install
   ```

2. Set up environment variables:
   ```bash
   # Create .env.local and set API_BASE_URL
   echo "API_BASE_URL=http://localhost:8000" > .env.local
   ```

3. Run the development server:
   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production

Build and start the production server:
```bash
npm run build
npm start
```

### Docker

Build and run with Docker:
```bash
docker build -t chatbot-frontend .
docker run -p 3000:3000 -e API_BASE_URL=http://your-api-url:8000 chatbot-frontend
```

Or use Docker Compose from the project root:
```bash
docker-compose up frontend
```

## Configuration

### Environment Variables

- `API_BASE_URL`: Base URL for the chatbot API (default: `http://localhost:8000`)

### API Integration

The frontend communicates with the FastAPI backend through the `/api/chat` route, which proxies requests to the backend's `/ask` endpoint.

## Architecture

- **Framework**: Next.js 14 with App Router
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **Type Safety**: Full TypeScript support
- **State Management**: React hooks (useState, useEffect)

## Components

- `Chat.tsx`: Main chat interface component
- `/api/chat/route.ts`: Next.js API route for backend integration

## Mobile Support

The interface is fully responsive and optimized for mobile devices with:
- Touch-friendly input areas
- Optimized message layouts
- Responsive typography and spacing
- Mobile-specific UI adjustments
