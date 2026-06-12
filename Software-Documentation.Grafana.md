[Doku](https://grafana.com/docs/grafana/latest/) on grafana.com <br/>
[Doku](https://hub.docker.com/hardened-images/catalog/dhi/grafana) on docker
# Install Docker Image
```
docker pull grafana/grafana
docker run -d --restart always --name=grafana -p 3000:3000 grafana/grafana
```

# [Export](https://medium.com/@stefan4all/grafana-export-import-of-dashboards-39cc502faa2c) dashboards
A token is needed to use the Grafana API:


glsa_yUa2osQXHPDa3GdfaTAIe65YvJYQRXZC_645640ca