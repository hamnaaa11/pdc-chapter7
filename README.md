# pdc-chapter7

A small Flask web page for a hospital, packaged with Docker.

## Run with Docker

```bash
docker build -t hospital-app .
docker run -p 5000:5000 hospital-app
```

## Run without Docker

```bash
python -m pip install -r requirements.txt
python dockerize.py
```

Then open http://localhost:5000
