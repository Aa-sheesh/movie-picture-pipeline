FROM python:3.10-slim

ENV FLASK_RUN_HOST=0.0.0.0

WORKDIR /app

RUN adduser --uid 1000 app

RUN apt-get update && apt-get install -y \
    gcc \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

COPY Pipfile* ./

RUN pip install pipenv && \
    pipenv install --system --deploy --ignore-pipfile

COPY . /app/backend

RUN chown -R app:app /app

USER app

CMD ["gunicorn", "-b", "0.0.0.0:5000", "backend:app"]