# Climate Shift

A five-page site about climate change, with a live weather search.

## Overview

Climate Shift explains the causes, impacts and solutions of climate change across five pages, and ends with a weather tool that looks up any city. It was my final project for PathLine Training Academy's Web Development Level 2 course, which covered multi-page sites and working with real APIs.

All five pages share one script that builds the navigation bar, highlights the current page, remembers the light or dark theme, and runs the scroll animations. The weather page calls the Open-Meteo APIs, which need no API key.

## Technical deep dive

**Autocomplete that doesn't flood the API.** Typing in the weather search waits 250 ms after the last keystroke before asking the Open-Meteo Geocoding API for up to six matching places. Each new keystroke aborts the previous request with an `AbortController`, so a slow old response can never overwrite a newer one. Nothing is sent until the query is at least two characters long.

**One forecast call per search.** Picking a suggestion, or pressing search without one, takes that place's coordinates to the Forecast API in a single request for current temperature, humidity, wind and weather code, plus a three-day high/low forecast in the place's own time zone.

**One script for five pages.** `script.js` builds the navigation bar, works out the current page from the URL to highlight it, and applies the saved theme, so none of that is repeated in the HTML files.

**Animations that respect the user.** Sections fade in through an `IntersectionObserver` with a small staggered delay. If the browser asks for reduced motion, or has no `IntersectionObserver`, everything is shown immediately instead.

## Features

- Five pages: Home, Causes, Impacts, Solutions, Weather
- Navigation bar that highlights the current page
- Light and dark theme saved in `localStorage`
- Live city suggestions while typing
- Current weather and a three-day forecast
- Celsius and Fahrenheit switch, also remembered
- Scroll progress bar and reveal animations
- Responsive layout for desktop, tablet and mobile

## Tech

HTML5 · CSS3 · JavaScript (ES6+) · Open-Meteo Geocoding API · Open-Meteo Forecast API · Google Fonts

## At a glance

- 5 pages
- 2 live weather APIs, no key needed
- 2 themes

## How to run

Open `index.html` in a browser, or serve the folder locally:

```bash
npx serve .
```

## Repo contents

- `index.html`, `causes.html`, `impacts.html`, `solutions.html`, `weather.html`: the five pages
- `styles.css`: all styles, including both themes
- `script.js`: navigation, theme, animations and the weather search

## Credits

Weather data from [Open-Meteo](https://open-meteo.com/). Images from [Unsplash](https://unsplash.com/).

---

Part of [Zeiad Abogebba's portfolio](https://github.com/zeiadabogebba). The full write-up is on the portfolio site.
