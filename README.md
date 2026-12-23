# GigShield mobile verification

Flutter companion to GigShield for demonstrating a delivery worker’s claim-verification flow.

This Guidewire hackathon project pairs a [Flutter client](gigshield_verify/lib) with a [FastAPI service](backend/app). The [GigShield web project](https://github.com/ashokkumar272/GigShield) covers the wider policy and disruption simulation.

## Follow a verification

Start a verification session in the Android app, observe the rotating session code and use a test screen recording to exercise the upload. Check the response in the app and compare it with the local API documentation. Use synthetic content for the recording.

## Run the backend

Use Python 3.11+, Docker Compose and a local virtual environment. On Windows activate it with `.\.venv\Scripts\Activate.ps1` in PowerShell.

~~~sh
cd backend
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
docker compose up -d postgres
cp .env.example .env
~~~

Set a fresh local `SECRET_KEY` and match the database URL to [Docker Compose](backend/docker-compose.yml). Once PostgreSQL is ready, continue in the same directory.

~~~sh
alembic upgrade head
uvicorn app.main:app --reload --port 8000
~~~

Open http://localhost:8000/docs to inspect the request and response schemas.

## Run the Android client

Start an Android emulator with the Flutter SDK installed. From a second terminal at the repository root, run the following.

~~~sh
cd gigshield_verify
flutter pub get
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8000
~~~

The emulator reaches the host through `10.0.2.2`. The [client configuration](gigshield_verify/lib/app/constants.dart) reads the URL at build time.

## 📄 License
MIT License - Developed for the Guidewire Hackathon.
