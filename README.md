# PaddleGauge

PaddleGauge is a river level monitoring application designed for whitewater kayakers, canoeists and other paddlers.

The application provides access to recent river level readings across England using the Environment Agency's flood-monitoring API, presenting gauge data through a simple, mobile-first interface.

**Status:** In active development.
<img width="2560" height="1313" alt="PaddleGauge application showing a search of the River Thames and the returned readings" src="https://github.com/user-attachments/assets/856eed3c-4769-4f77-af9f-29fa39d013c4" />

**Live application:** [paddlegauge.netlify.app](https://paddlegauge.netlify.app)

## Features

- Search for rivers across England with live autocomplete.
- View monitoring stations along a selected river.
- Display the latest available water level and flow readings.
- Classify readings using Environment Agency typical range data.
- Display five river level classifications: High, Nearly High, Normal, Nearly Low and Low.
- Responsive, mobile-first dark interface.

## Tech Stack

| Area | Technologies |
|---|---|
| Frontend | JavaScript, HTML, CSS |
| Data source | Environment Agency flood-monitoring REST API |
| Icons | Font Awesome |
| Typography | Google Fonts |
| Hosting | Netlify |
| Version control | Git, GitHub |

## Architecture

PaddleGauge is a client-side application built without frontend frameworks or build tools. It communicates directly with the Environment Agency's public API.

```text
User Interface
      |
JavaScript Application
      |
Environment Agency REST API
```

The application retrieves active monitoring stations, extracts unique river names and provides autocomplete functionality.

When a river is selected, individual station details are retrieved concurrently using `Promise.all()`. The returned data is normalised, processed and rendered as station cards containing readings and level classifications.

## Project Structure

```text
paddle-gauge/
├── index.html
├── index.js
├── styles.css
├── .gitattributes
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- A modern web browser
- Git
- An internet connection

### Clone the repository

```bash
git clone https://github.com/ToranMarriott/paddle-gauge.git
cd paddle-gauge
```

Open `index.html` in a browser or serve the application using a local development server, such as the VS Code Live Server extension.

No package installation, API keys or build steps are required.

## Data Source

PaddleGauge uses the Environment Agency's publicly available flood-monitoring API.

[Environment Agency API documentation](https://environment.data.gov.uk/flood-monitoring/doc/reference)

The application retrieves monitoring station information, latest available readings and typical range data.

## Roadmap

### Application functionality

- [x] River search and autocomplete
- [x] Monitoring station cards
- [x] Latest available gauge readings
- [x] River level classifications
- [ ] Reading timestamps and stale data indicators
- [ ] Reading trend indicators
- [ ] Historical river level graphs
- [ ] Favourite rivers and gauges
- [ ] Interactive gauge mapping
- [ ] UK-wide river monitoring

### Engineering improvements

- [ ] Improve reading selection and classification accuracy
- [ ] Improve API error handling and resilience
- [ ] Separate API, data processing and rendering logic
- [ ] Introduce automated testing
- [ ] Improve accessibility and responsive layouts
- [ ] Introduce backend data fetching and caching
- [ ] Implement continuous integration

## Long-Term Vision

The long-term ambition for PaddleGauge is to become a comprehensive river intelligence platform for paddlers, combining environmental data with community knowledge.

Potential future functionality includes:

- Community-recommended paddling levels
- River hazard and condition reports
- Personal paddling history
- River level alerts
- Rainfall correlation and level forecasting

The aim is to provide meaningful context around river readings, rather than simply displaying numerical data.

## Motivation

As a keen whitewater kayaker, I wanted to build an application that makes accessing and interpreting river level data easier.

PaddleGauge combines my interest in paddling with software engineering, providing an opportunity to solve a real-world problem whilst developing my technical skills.

## Data Attribution

This application uses Environment Agency flood and river level data from the real-time data API.

## Disclaimer

PaddleGauge is an independent application and is not affiliated with the Environment Agency.

River readings may be delayed, incomplete or inaccurate. Level classifications are indicative and do not determine whether a river is safe or suitable for paddling.

Users should independently assess river conditions, weather, hazards and their own abilities before entering the water.
