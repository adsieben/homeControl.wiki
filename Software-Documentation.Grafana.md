
https://grafana.com/docs/grafana/latest/
https://hub.docker.com/hardened-images/catalog/dhi/grafana

docker pull grafana/grafana
docker run -d --restart always --name=grafana -p 3000:3000 grafana/grafana
