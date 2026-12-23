# ISS Tracker Web App

A small Flask-based project for tracking the International Space Station (ISS), showing live position updates, displaying ISS facts, and listing upcoming visible ISS passes over Zurich.

## Features

- Multi-page Flask web application
- Live ISS latitude and longitude updates
- ISS facts page
- Launch and tracking page
- Zurich ISS pass prediction using `skyfield`
- Static assets organized with standard Flask `templates/` and `static/` folders

## Project structure

```text
iss-tracker-repo/
├── app.py
├── run_original.py
├── zurich.py
├── requirements.txt
├── .gitignore
├── README.md
├── templates/
│   ├── index.html
│   ├── iss_facts.html
│   └── launch_and_track.html
├── static/
│   ├── ISS_emblem.png
│   ├── iss.gif
│   ├── map.gif
│   ├── xingkong.jpg
│   └── iss_position.json
├── data/
│   ├── iss.txt
│   ├── stations.txt
│   └── ISS Trajectory Data.txt
└── archive_Homepage.html
```


## Run locally

1. Create and activate a virtual environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Start the Flask app:

```bash
flask --app app run --port 8000
```

4. Open the browser at:

```text
http://127.0.0.1:8000/
```

## Important notes

- Running `python app.py` directly starts Flask on port `80` and listens on all network interfaces. The command above avoids both and is better for local development.
- `run_original.py` uses `turtle`, so it needs a GUI environment.
- `zurich.py` needs an [OpenWeatherMap](https://openweathermap.org/api) API key. Set it as the environment variable `OPENWEATHER_API_KEY` before starting the app.
- `start_iss.command` was not included because it references `iss_server.py`, which is not present in the uploaded files.
- `Homepage.html` appears to be an older standalone page and was placed in the archive area instead of the main app flow.


