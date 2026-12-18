FROM python:3.12-slim-bookworm

WORKDIR /app

COPY requirements-docker.txt ./
RUN pip install --no-cache-dir --timeout=100 --retries=5 -r requirements-docker.txt

COPY app.py ./
RUN mkdir -p /app/data

EXPOSE 5001

CMD ["gunicorn", "--bind", "0.0.0.0:5001", "app:app"]