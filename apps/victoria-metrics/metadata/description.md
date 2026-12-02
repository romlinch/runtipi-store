# VictoriaMetrics

Base de séries temporelles de [VictoriaMetrics](https://docs.victoriametrics.com/victoriametrics/single-server-victoriametrics/), compatible Prometheus : un seul binaire, peu de RAM, forte compression, requêtes en PromQL/[MetricsQL](https://docs.victoriametrics.com/victoriametrics/metricsql/), interface web intégrée (`/vmui`). Utilisable comme source de données « Prometheus » dans Grafana.

L'interface et l'API sont protégées par une authentification basique : utilisateur `admin`, mot de passe choisi dans les réglages de l'app, ou à défaut celui généré à l'installation (`VM_PASSWORD` dans `app.env`).

## Collecte

L'app collecte elle-même les cibles Prometheus listées dans `data/scrape.yml` (format `scrape_configs` de Prometheus), relu chaque minute. Le fichier n'est copié qu'à la première installation : l'éditer ensuite dans le dossier de données de l'app. Ses propres métriques sont collectées toutes les minutes (`-selfScrapeInterval`).

Elle accepte aussi l'écriture directe : `remote_write` Prometheus (`/api/v1/write`), format texte (`/api/v1/import/prometheus`), InfluxDB line protocol (`/write`).

Source : https://github.com/VictoriaMetrics/VictoriaMetrics
