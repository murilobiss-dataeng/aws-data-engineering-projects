# syntax=docker/dockerfile:1.7
FROM apache/airflow:3.1.6-python3.11

COPY requirements.txt /opt/airflow/requirements.txt

USER root
RUN apt-get update \
  && apt-get install -y --no-install-recommends gcc python3-dev \
  && apt-get clean \
  && rm -rf /var/lib/apt/lists/*

USER airflow

RUN --mount=type=cache,target=/home/airflow/.cache/pip \
  pip install -r /opt/airflow/requirements.txt