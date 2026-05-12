FROM prom/prometheus:latest

COPY prometheus.yml /etc/prometheus/prometheus.yml

USER root

RUN mkdir -p /prometheus && chown -R 65534:65534 /prometheus

USER 65534
