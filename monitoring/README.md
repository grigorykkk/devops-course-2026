# Monitoring stack (Prometheus, Grafana, Node Exporter, cAdvisor)

All services listen on 127.0.0.1 only. Run on the VM from this directory:

```bash
sudo docker compose config -q
sudo docker compose up -d
sudo docker compose ps
```

Open an SSH tunnel from the control host:

```bash
ssh -N -L 127.0.0.1:9090:127.0.0.1:9090 -L 127.0.0.1:3000:127.0.0.1:3000 <user>@<vm>
```

Prometheus: http://127.0.0.1:9090, Grafana: http://127.0.0.1:3000 (change the default `admin` password on first login).

Import `dashboard.json` in Grafana (Dashboards → New → Import). Stop with `sudo docker compose down` (volumes are kept).
