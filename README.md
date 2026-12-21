# Studio Clock

A full-screen virtual studio clock in a single self-contained `index.html`. No build step and no backend.

The layout follows the classic PiClock arrangement:

- **Left half:** a large analog clock face with numerals 0 through 11 (0 at the top), a 24-hour inner ring, and a thin red second hand
- **Top-right:** a red seven-segment LED digital clock with the date
- **Bottom-right:** live weather with colored forecast tiles and a details panel

## Running it

Open `index.html` in any modern browser, or serve this repository with GitHub Pages (Settings, then Pages, then deploy from the `main` branch). Everything is inline, including the LED font, so the clocks work offline. Only the weather needs a network connection.

## Features

- Tap the corner tally to light **ON AIR**
- Fullscreen button, plus a wake-lock request so the display does not dim where the browser supports it
- Settings (gear icon) for the studio label, clock-face label, weather location by city search or coordinates, Fahrenheit/Celsius, hourly or daily forecast, and 12/24-hour time
- The state line on the analog face follows the selected weather location automatically (Atlanta shows GEORGIA, Sarasota shows FLORIDA). Typing your own text into the state field overwrites the automatic value and stays put through reloads and location changes; the Auto button, or clearing the field, returns to the current location's state
- Settings are saved in the browser's `localStorage`, so each monitor keeps its own setup
- Weather refreshes about every 15 minutes; if a refresh fails, the clocks keep running and the last good forecast stays up

## Weather data

Current conditions and forecast come from [MET Norway](https://api.met.no/) (locationforecast 2.0), and city search uses [Open-Meteo geocoding](https://open-meteo.com/en/docs/geocoding-api). Coordinates entered by hand are reverse-geocoded with [BigDataCloud](https://www.bigdatacloud.com/) to find their state or region. All are keyless. The default location is Sale Creek, Tennessee.

Inspired by [PiClock](https://github.com/n0bel/PiClock) by Kevin Uhlir (n0bel).
