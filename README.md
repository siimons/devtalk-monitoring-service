# Dev Talk - Monitoring Service

## Описание

**devtalk-monitoring-service** — это сервис мониторинга для платформы **Dev Talk**, реализующий полноценный стек observability. Сервис включает в себя сбор метрик, логов и визуализацию данных для всех компонентов системы. Решение построено на основе современных open-source инструментов: Prometheus, Grafana, Loki и Promtail.

## Файловая структура сервиса

```
devtalk-monitoring-service/
│
├── prometheus/
│   └── prometheus.yml
│
├── grafana/
│   ├── provisioning/
│   │   ├── dashboards/
│   │   │   ├── dashboard.yml
│   │   │   └── devtalk-observability.json
│   │   └── datasources/
│   │       └── datasource.yml
│   └── config.ini
│
├── loki/
│   └── loki-config.yml
│
├── promtail/
│   └── promtail-config.yml
│
├── .env
├── .gitignore
├── docker-compose.yml
└── README.md
```
