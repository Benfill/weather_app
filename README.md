# Weather App

A mobile weather app built with React Native, Expo and TypeScript. It shows the current weather and the forecast for your location or for a city you search. The weather data comes from [OpenWeatherMap](https://openweathermap.org/).

<div style="display: flex; flex-direction: row;">
  <img src="https://github.com/user-attachments/assets/e7df5773-cc45-43bd-bd1b-d3d0ebfe1d6c" width="300" alt="ScreenShot_1" />
  <img src="https://github.com/user-attachments/assets/28398d6f-ff98-4975-bfbb-c6f1602bcc5a" width="300" alt="ScreenShot_2" />
</div>

## Features

- **Current weather** for your location or a chosen city: temperature, conditions, wind and humidity
- **City search on a map**, with a marker on the place found
- **Hourly forecast**: the next five entries, in three-hour steps
- **Daily forecast**: seven days
- **Conditions panel**: the bell icon opens a panel inside the app with the current conditions

### Not finished

- The app sends no weather alerts and no push notifications. The entries under "Earlier" in the conditions panel are examples.
- The "Recent search" entry on the search screen is an example. Searches are not saved.
- The settings and calendar icons on the forecast screen do nothing yet.
- The month shown at the top of the forecast screen is fixed to September.
- There is no dark mode.
- There are no automated tests, and the TypeScript check still reports errors.

## Tech stack

- [React Native](https://reactnative.dev/) and [Expo](https://expo.dev/) (SDK 52)
- TypeScript
- [NativeWind](https://www.nativewind.dev/), Tailwind CSS for React Native
- [React Navigation](https://reactnavigation.org/)
- [react-native-maps](https://github.com/react-native-maps/react-native-maps) and Expo Location
- [OpenWeatherMap API](https://openweathermap.org/api)

## Project structure

```text
weather_app/
├── assets/            App icons and splash screen
├── src/
│   ├── api/           Requests to OpenWeatherMap
│   ├── components/    Map, search bar, weather and conditions panel
│   ├── navigation/    Screen navigation
│   ├── screens/       Home, Search and Details (forecast)
│   └── utils/         Local storage and weather helpers
├── App.tsx            Entry point
├── app.json           Expo configuration
└── .env.example       List of environment variables
```

## Installation

You need Node.js and an [OpenWeatherMap API key](https://openweathermap.org/api).

1. Clone the repository:

   ```bash
   git clone https://github.com/Benfill/weather_app.git
   cd weather_app
   ```

2. Install the dependencies:

   ```bash
   npm install
   ```

3. Copy `.env.example` to `.env`, then put your key in `EXPO_PUBLIC_WEATHER_MAP_APP_ID`:

   ```bash
   cp .env.example .env
   ```

4. Start the development server:

   ```bash
   npx expo start
   ```

Notes:

- The forecast screen uses the daily forecast endpoint (`/forecast/daily`). Check that your OpenWeatherMap plan includes it. If it does not, the forecast screen shows an error.
- `EXPO_PUBLIC_` variables are included in the built app, so anyone who has the app can read the key. Use a key made for this app only. The `.env` file is ignored by Git.
- A standalone Android build needs a Google Maps key for the map.

## Author

[Anass Benfillous](https://github.com/Benfill)

## Credits

- Weather data: [OpenWeatherMap](https://openweathermap.org/)
- Interface design based on this [Figma Community template](<https://www.figma.com/design/nmHRw2o3yBQL49R07nib6d/Weather-Forecast-App-(Community)?node-id=0-1&t=ZtQXK6uumVvpy0wQ-1>)

No licence has been chosen for this repository.
