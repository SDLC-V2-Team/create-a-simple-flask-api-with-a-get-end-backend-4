# Simple Flask API

This project is a simple Flask API with two endpoints:
- `GET /` - Returns "Hello World"
- `GET /health` - Returns 200 OK

## Requirements

- Python 3.8+
- Flask

## Setup

1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

2. Run the application:
   ```
   python app.py
   ```

3. Access the API at `http://localhost:5000`

## Docker

Build and run with Docker:
```
docker build -t simple-flask-api .
docker run -p 5000:5000 simple-flask-api
```
