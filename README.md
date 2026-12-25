# Project 04 — Live Weather Dashboard with Fetch API

A responsive weather dashboard built with HTML, CSS and vanilla JavaScript. It uses the free Open-Meteo Geocoding and Forecast APIs; no API key is required.

## Features
- Search for a city anywhere in the world
- Fetch live current weather conditions
- Show temperature, condition, wind speed, humidity and feels-like temperature
- Show a five-day forecast with daily high and low temperatures
- Weather-code mapping for clear, cloudy, fog, rain, snow and thunderstorms
- Loading, empty-input, city-not-found and network/API error states
- Disable the search button while requests are running
- Remember the last searched city using localStorage
- Responsive layout for mobile and desktop
- Uses `textContent` for user-provided and API text instead of `innerHTML`

## Run locally
Open `index.html` in a browser, or use VS Code with the Live Server extension. The app needs an internet connection to request live data.

## APIs used
- Geocoding: `https://geocoding-api.open-meteo.com/v1/search`
- Forecast: `https://api.open-meteo.com/v1/forecast`

## How error handling works
The app validates the city input before sending a request. Both API calls use `fetch()` and check `response.ok` before parsing JSON. If geocoding returns no results, the app shows a friendly “City not found” message. Network failures are caught and displayed as a connection message. The search button is disabled during loading and restored in a `finally` block so it becomes usable even after an error.

## Publish with GitHub Pages
1. Create a **public** GitHub repository named `ritesh-weather-dashboard`.
2. Upload `index.html`, `style.css`, `app.js` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then Save.
6. Your website URL will look like:
   `https://YOUR-GITHUB-USERNAME.github.io/ritesh-weather-dashboard/`

## Test checklist
- Search a valid city such as Pune, Delhi or Mumbai.
- Search an unknown city and check the error message.
- Submit an empty search.
- Turn off internet briefly to check the network error.
- Confirm current conditions and all five forecast days appear.
- Refresh the page and confirm the last searched city is restored.
- Test the layout on a narrow mobile screen.
