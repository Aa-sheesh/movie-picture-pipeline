FROM public.ecr.aws/docker/library/python:3.10-alpine
ENV FLASK_RUN_HOST=0.0.0.0

WORKDIR /app

RUN adduser -u 1000 -D app

RUN apk update && apk add --no-cache \
  gcc \
  musl-dev \
  linux-headers \
  && rm -rf /var/cache/apk/*
  
COPY Pipfile* ./

RUN pip install pipenv && \
  pipenv install --system --deploy --ignore-pipfile

COPY . .

RUN chown -R app:app /app

USER app

CMD ["gunicorn", "-b", "0.0.0.0:5000", "app:app"]
