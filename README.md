# AeroCare AI — Urban Air Quality & Winter Smog Assistant

A lightweight, accessible GenAI web application built to help families and urban communities navigate severe winter smog and air pollution with tailored low-emission routines, indoor air quality hacks, sustainable alternatives, and quantified environmental/health impact metrics.

## Key Features
- **Live Air Quality Telemetry:** Integrates the Open-Meteo Geocoding & Air Quality APIs to fetch real-time US AQI, PM2.5, and PM10 levels for any city worldwide.
- **GenAI Personalized Action Plans:** Uses **Google Gemini (`gemini-3.8-flash` with `gemini-3.5-flash-lite` fallback)** to generate household-specific routines, indoor filtration/ventilation hacks, sustainable swaps, and neighborhood multiplier actions—each paired with measurable CO₂ and PM2.5 impact estimates.
- **Resilient Offline Mode:** Includes a deterministic environmental rule-engine fallback so users and evaluators can test the full workflow immediately even without entering an API key.
- **Security-First Architecture:** Zero hardcoded API keys (`x-goog-api-key` supplied at runtime in browser session memory only) and strict DOM text sanitization (`sanitizeText`) to prevent XSS.
- **Accessibility & Testing:** Semantic HTML5 landmarks, `aria-live` status regions, keyboard focus indicators, skip-navigation link, and a built-in browser unit-test suite (`tests.html`).

## Project Structure
- `index.html` — Single-page responsive application (HTML5, CSS3, Vanilla ES6+).
- `tests.html` — Automated unit and security verification suite.
- `README.md` — Architecture, setup, and evaluation documentation.
