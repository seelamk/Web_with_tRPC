# Weather App - TypeScript + tRPC + Fastify + Zod

A modern weather application built with TypeScript, tRPC, Fastify, and Zod that fetches real-time weather data from OpenWeatherMap API.

## Features

- 🌤️ Real-time weather data from OpenWeatherMap API
- 🔒 Type-safe API with tRPC and Zod validation
- ⚡ Fast backend with Fastify
- 🎨 Clean and responsive UI
- 📍 Search weather by city name
- 🌡️ Display temperature, humidity, wind speed, and more

## Tech Stack

- **TypeScript** – type-safe application code on both server and client
- **tRPC v10** – end-to-end type-safe API layer between browser and server
- **Fastify v5** – HTTP server and static file hosting, with tRPC Fastify adapter
- **Zod** – runtime validation of third‑party API responses and tRPC inputs
- **OpenWeatherMap API** – external weather data provider
- **Node.js test runner (`node:test`) + `tsx`** – automation tests and scripts

## Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- OpenWeatherMap API key (free tier available)

## Setup Instructions

### 1. Get OpenWeatherMap API Key

1. Go to [OpenWeatherMap](https://openweathermap.org/api)
2. Sign up for a free account
3. Navigate to API keys section
4. Copy your API key

### 2. Install Dependencies

\`\`\`bash
npm install
\`\`\`

### 3. Configure Environment Variables

Create a \`.env\` file in the root directory:

\`\`\`bash
cp .env.example .env
\`\`\`

Edit \`.env\` and add your OpenWeatherMap API key:

\`\`\`
WEATHER_API_KEY=your_actual_api_key_here
PORT=3000
HOST=localhost
\`\`\`

### 4. Run the Application

**Development mode (with hot reload):**

\`\`\`bash
npm run dev
\`\`\`

**Production mode:**

\`\`\`bash
npm run build
npm start
\`\`\`

### 5. Access the Application

Open your browser and navigate to:
- **Frontend:** http://localhost:3000
- **tRPC endpoint:** http://localhost:3000/trpc
- **Health check:** http://localhost:3000/health

## Project Structure

\`\`\`
.
├── src/
│   ├── services/
│   │   └── weatherService.ts    # Weather API service calling OpenWeatherMap + Zod validation
│   ├── router.ts                # tRPC router (input validation + typed responses)
│   └── server.ts                # Fastify server + tRPC Fastify adapter + static hosting
├── public/
│   ├── index.html               # Frontend HTML + units toggle (SI / US)
│   └── weather-app.js           # Frontend JavaScript (tRPC client + UI)
├── tests/
│   └── weather-api.test.ts      # Automation test hitting real tRPC + OpenWeatherMap
├── scripts/
│   └── print-weather.ts         # Utility script to print sample weather JSON
├── .env.example                 # Environment variables template
├── package.json                 # Dependencies and npm scripts
├── tsconfig.json                # TypeScript configuration
└── README.md                    # This file
\`\`\`

## API Endpoints

### tRPC Procedures

1. **getWeatherByCity**
   - Input: `{ city: string; units?: 'metric' | 'imperial' }`
   - Calls `WeatherService.getCurrentWeather(city, units)` which in turn calls the
     OpenWeatherMap **Current Weather Data** endpoint with `units=metric` (SI) or
     `units=imperial` (US).
   - Returns a simplified, typed object:
     ```ts
     {
       location: string;
       country: string;         // ISO country code (e.g., 'GB')
       temperature: number;     // In °C or °F depending on units
       feelsLike: number;       // In °C or °F
       humidity: number;        // %
       pressure: number;        // hPa
       description: string;     // Human-readable description
       icon: string;            // OpenWeatherMap icon code
       windSpeed: number;       // m/s or mph
       clouds: number;          // % cloud cover
       coordinates: { lat: number; lon: number };
       units: 'metric' | 'imperial';
     }
     ```

2. **getWeatherByCoordinates**
   - Input: `{ lat: number; lon: number; units?: 'metric' | 'imperial' }`
   - Same behaviour as `getWeatherByCity`, but looks up by latitude/longitude.

## Usage Example

The frontend automatically loads weather for London on page load. You can:

1. Enter any city name in the search box
2. Click "Search" or press Enter
3. View real-time weather information including:
   - Current temperature
   - Feels like temperature
   - Humidity
   - Wind speed
   - Atmospheric pressure
   - Weather description and icon

## How tRPC, Fastify, and Zod work together

- **Fastify** (`src/server.ts`) hosts the HTTP server, serves the static frontend from
  `public/`, and mounts the tRPC Fastify plugin at `/trpc`.
- **tRPC** (`src/router.ts`) defines strongly-typed procedures (`getWeatherByCity`,
  `getWeatherByCoordinates`). It uses **Zod** schemas to validate inputs and returns
  a clean, typed DTO that the frontend consumes.
- The **frontend** (`public/weather-app.js`) uses a minimal tRPC HTTP client to call
  `/trpc/getWeatherByCity?input=...` and updates the DOM with the typed response.

## How we call the third-party OpenWeatherMap API

- `src/services/weatherService.ts` is responsible for talking to OpenWeatherMap.
  - Builds a URL like:
    `https://api.openweathermap.org/data/2.5/weather?q=<city>&appid=<API_KEY>&units=<units>`
  - Uses `fetch` to call the API.
  - Parses the JSON and validates it against `WeatherResponseSchema` (Zod).
  - Any schema mismatch throws a descriptive error so you never work with
    malformed data.
- The tRPC router converts this verbose API response into a compact object tailored
  for the UI (location, temperature, humidity, etc.) and includes the units used.

## Automation tests and tools

- **Weather API integration test** (`tests/weather-api.test.ts`)
  - Uses Node's built-in `node:test` framework and `appRouter.createCaller({})`.
  - Calls `getWeatherByCity` for 5 real cities in different countries
    (London, New York, Tokyo, Sydney, Mumbai).
  - Asserts that:
    - The country codes match expectations.
    - Temperatures and "feels like" values are finite numbers.
    - Coordinates and description are present.
  - Run via:
    ```bash
    npm test
    # or
    npm run test:weather
    ```

- **Weather inspection script** (`scripts/print-weather.ts`)
  - Calls the same tRPC router from a script and prints full JSON responses for
    sample cities to the console.
  - Useful for debugging or understanding the exact response shape.
  - Run via:
    ```bash
    npm run inspect:weather
    ```

## Development

### Type Checking

\`\`\`bash
npm run type-check
\`\`\`

### Build

\`\`\`bash
npm run build
\`\`\`

## License

MIT

