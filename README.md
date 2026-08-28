# WeatherGPT - SIH 20068 Mini Project

WeatherGPT is a mini-project implementation of the SIH 20068 idea:
**Conversational AI for Weather Forecasting, Alerts, and Climate Information.**

## Features

- Real-time weather information
- Location search using geocoding
- 7-day forecast
- GFS-based forecast request
- Weather risk indicators
- Conversational weather queries
- English, Hindi and Kannada responses
- Browser voice input
- Historical weather/climate analysis
- Interactive climate chart
- Mobile-friendly frontend
- FastAPI backend

## Technology

- Python
- FastAPI
- HTTPX
- HTML/CSS/JavaScript
- Chart.js
- Open-Meteo Weather API
- Open-Meteo Geocoding API

## Project structure

```text
WeatherGPT/
├── backend/
│   ├── __init__.py
│   ├── main.py
│   ├── weather_service.py
│   └── chatbot.py
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Step 1 - Create virtual environment

Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

If PowerShell blocks activation, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
venv\Scripts\Activate.ps1
```

## Step 2 - Install packages

```bash
pip install -r requirements.txt
```

## Step 3 - Run

From the `WeatherGPT` root folder:

```bash
uvicorn backend.main:app --reload
```

Open:

```text
http://127.0.0.1:8000
```

## Example chatbot questions

```text
Weather in Bengaluru
Forecast for Mysuru
What is the weather in Delhi?
Give me the forecast in Mumbai
```

## API endpoints

```text
GET  /api/health
POST /api/location
GET  /api/weather
GET  /api/forecast
GET  /api/climate
POST /api/chat
```

## Important note

This is a **mini-project prototype**, not an official meteorological warning system.

The alert module creates simple risk indicators from weather values. For an actual SIH production solution, integrate official Indian meteorological warning feeds such as IMD data and authenticated government systems.

The project currently uses Open-Meteo, so a weather API key is not required.

## Future SIH-level upgrades

1. OpenAI/Llama/Gemini LLM integration
2. IMD official warning integration
3. WIS2.0/MQTT ingestion
4. PostgreSQL/PostGIS
5. WRF/NWP model ingestion
6. Satellite image analysis
7. Crop-specific agricultural advisory
8. Cyclone/flood prediction
9. Push notifications
10. Android/iOS application
11. Full Indian-language translation
12. Authentication and role-based dashboards
13. Docker deployment
14. Kubernetes scaling
15. Disaster-management dashboard
