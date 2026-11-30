# Linux Infrastructure Monitoring and Alerting

A hands-on Core DevOps project that monitors Linux system resources,
visualizes infrastructure metrics, and detects resource or service
issues using Prometheus, Node Exporter, Grafana, Docker Compose, and
Alertmanager.

**Environment:** Ubuntu on WSL2, Docker Desktop, Windows.\
**Project directory:** `~/devops-project-5`

## 1. Objectives

-   Run a monitoring stack with Docker Compose.
-   Collect Linux metrics using Node Exporter.
-   Scrape and query metrics with Prometheus.
-   Visualize infrastructure metrics in Grafana.
-   Define CPU, memory, disk, and exporter-availability alert rules.
-   Integrate Alertmanager for alert handling.
-   Generate controlled CPU and memory load using `stress-ng`.
-   Test Node Exporter failure and recovery.
-   Document and publish the project using Git and GitHub.

This is a **Core DevOps / Infrastructure Monitoring** project, not a
DevSecOps project.

## 2. Technology stack

  -----------------------------------------------------------------------
  Technology                          Purpose
  ----------------------------------- -----------------------------------
  Ubuntu on WSL2                      Linux environment

  Docker Desktop                      Container runtime

  Docker Compose                      Multi-container management

  Prometheus                          Metrics scraping, storage, queries,
                                      and alert evaluation

  Node Exporter                       Linux system metrics

  Grafana                             Dashboards and visualization

  Alertmanager                        Alert grouping, routing, and
                                      notification handling

  stress-ng                           Controlled CPU and memory load

  Git / GitHub                        Version control and project hosting
  -----------------------------------------------------------------------

## 3. Architecture

The latest project screenshots show Node Exporter running as a Docker
Compose service and Prometheus scraping `node-exporter:9100`.

``` text
Ubuntu / WSL2 host
       |
       v
Node Exporter container (:9100/metrics)
       |
       v
Prometheus container (:9090)
       |                 |
       v                 v
    Grafana          Alertmanager
    (:3000)             (:9093 internal)
       |
       v
Monitoring dashboards
```

Data flow: 1. Node Exporter exposes system metrics. 2. Prometheus
scrapes the exporter endpoint. 3. Prometheus stores time-series data and
evaluates alert rules. 4. Grafana queries Prometheus and displays
dashboards. 5. Prometheus sends firing alerts to Alertmanager when that
integration is configured.

The actual `docker-compose.yml`, `prometheus/prometheus.yml`, and
`prometheus/alert.rules.yml` files are authoritative for service names,
ports, mounts, and thresholds.

## 4. Repository layout

``` text
devops-project-5/
├── alertmanager/
│   └── alertmanager.yml
├── prometheus/
│   ├── prometheus.yml
│   └── alert.rules.yml
├── grafana/
│   └── dashboards/
│       └── <exported-dashboard>.json
├── documentation/
│   └── testing-results.md
├── screenshots/
├── backups/
├── docker-compose.yml
├── README.md
└── .gitignore
```

Keep the actual dashboard JSON filename and any additional project
files. The layout above is the intended organization, not a claim that
every path already exists.

## 5. Prerequisites

-   Windows with WSL2 enabled.
-   Ubuntu installed in WSL2.
-   Docker Desktop running, with WSL integration enabled for Ubuntu.
-   Git and a web browser.

Check the environment:

``` bash
lsb_release -a
uname -a
docker --version
docker compose version
git --version
```

If Docker cannot connect to its daemon, start Docker Desktop in Windows
and verify WSL integration for Ubuntu.

## 6. Start and manage the stack

Run commands from the project directory:

``` bash
cd ~/devops-project-5
```

Validate the Compose file:

``` bash
docker compose config
```

List configured services:

``` bash
docker compose config --services
```

Start services in the background:

``` bash
docker compose up -d
```

Check service status:

``` bash
docker compose ps
```

Follow all service logs:

``` bash
docker compose logs -f
```

Follow an individual service:

``` bash
docker compose logs -f prometheus
docker compose logs -f grafana
docker compose logs -f node-exporter
```

Use the actual service names shown by
`docker compose config --services`.

Restart a service:

``` bash
docker compose restart prometheus
```

Stop and remove containers and the Compose network:

``` bash
docker compose down
```

**Warning:** This command removes containers and the Compose network but
normally retains named volumes. The following command also removes
Compose-managed named volumes and can delete stored Grafana or
Prometheus data:

``` bash
docker compose down -v
```

Only use `-v` when you intentionally want to reset persistent data.

## 7. Web interfaces

Use the host ports configured in `docker-compose.yml`.

  Component      Local URL
  -------------- ----------------------------------------------------
  Prometheus     http://localhost:9090
  Grafana        http://localhost:3000
  Alertmanager   http://localhost:9094, if mapped to host port 9094

The project setup previously used host port `9094` mapped to
Alertmanager's internal port `9093`. Confirm the current mapping using:

``` bash
docker compose ps
```

Use the Grafana credentials configured in Compose. Do not publish
passwords or secret environment values.

## 8. Prometheus configuration

Main configuration:

``` text
prometheus/prometheus.yml
```

Important settings: - `scrape_interval`: how often Prometheus collects
metrics. - `evaluation_interval`: how often Prometheus evaluates
rules. - `scrape_configs`: endpoints Prometheus scrapes. - `rule_files`:
alert rule files loaded by Prometheus. - `alerting.alertmanagers`:
Alertmanager endpoint used by Prometheus.

This project has used 15-second scrape and evaluation intervals.

Example target configuration for the current Docker Compose topology:

``` yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["prometheus:9090"]

  - job_name: "node-exporter"
    static_configs:
      - targets: ["node-exporter:9100"]
```

If Node Exporter is installed directly on the WSL host instead of
running as a Compose service, the target must use a host address
reachable from the Prometheus container, such as
`host.docker.internal:9100` where supported. Do not mix both target
styles unless intentionally scraping two exporters.

When Alertmanager is a Compose service, Prometheus should use its
Compose service name and internal port, for example:

``` yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager:9093
```

Use the internal Docker port for container-to-container communication,
not the host-mapped port `9094`.

### Verify targets

Open:

http://localhost:9090/targets

`UP` means Prometheus successfully scraped the target. `DOWN` indicates
a scrape or connectivity problem.

### Verify alert rules

Open:

http://localhost:9090/alerts

The four project rules are: - `HighCPUUsage` - `HighMemoryUsage` -
`HighDiskUsage` - `NodeExporterDown`

Rule states: - **INACTIVE:** the condition is not currently active. -
**PENDING:** the condition is true but the configured `for` duration has
not elapsed. - **FIRING:** the condition has remained true for the
required duration.

### Runtime and configuration status

Open:

http://localhost:9090/status

This page displays Prometheus build/runtime information and
configuration reload status.

## 9. Alert rules

Rules are stored in:

``` text
prometheus/alert.rules.yml
```

  Rule                 Purpose
  -------------------- -------------------------------------------
  `HighCPUUsage`       Detects sustained high CPU utilization
  `HighMemoryUsage`    Detects high memory utilization
  `HighDiskUsage`      Detects high disk utilization
  `NodeExporterDown`   Detects when Node Exporter is unavailable

The project configuration has used thresholds of 80% CPU, 85% memory,
and 80% disk. Resource alerts have used a 2-minute `for` duration, and
`NodeExporterDown` has used 1 minute. Check the actual rule file before
changing or publishing threshold details:

``` bash
cat prometheus/alert.rules.yml
```

Ensure `prometheus.yml` references the correct rule file path and that
Compose mounts the file at that path.

## 10. Alertmanager

Configuration file:

``` text
alertmanager/alertmanager.yml
```

If Alertmanager is enabled in Compose, check it with:

``` bash
docker compose ps
docker compose logs --tail=100 alertmanager
```

Open the host URL configured in Compose. In the earlier setup this was:

http://localhost:9094

An empty alert-groups page is normal when no active alerts have reached
Alertmanager.

**Notification limitation:** A running Alertmanager and a receiver
configuration do not prove that email delivery works. SMTP or another
notification integration must be configured and tested separately. Never
commit SMTP passwords, tokens, or other secrets.

## 11. Grafana dashboard

Open:

http://localhost:3000

The captured dashboard is named `CPU Utilization (%)`. The screenshots
show CPU-related charts, Ubuntu disk utilization, and network receive
traffic. The exact panels depend on the dashboard JSON exported from
Grafana.

To export: 1. Open the dashboard. 2. Open its dashboard menu or Share
option. 3. Choose the export/download JSON option. 4. Save the JSON
under `grafana/dashboards/`. 5. Check the JSON for sensitive values
before committing it.

Grafana must have a Prometheus data source. When both containers share
the Compose network, the data source URL is normally:

``` text
http://prometheus:9090
```

Inside the Grafana container, `localhost` refers to Grafana itself, not
the Prometheus container.

## 12. Load testing with stress-ng

Install:

``` bash
sudo apt update
sudo apt install stress-ng -y
```

Check version:

``` bash
stress-ng --version
```

CPU test (two workers for three minutes):

``` bash
stress-ng --cpu 2 --timeout 180s
```

Memory test (one worker, 30% memory request, two minutes):

``` bash
stress-ng --vm 1 --vm-bytes 30% --timeout 120s
```

Check available memory before testing:

``` bash
free -h
```

Optional disk I/O test:

``` bash
stress-ng --hdd 1 --hdd-bytes 256M --timeout 60s
```

This generates disk I/O; it is not intended to fill the filesystem.

While a test runs: 1. Open Grafana and select a suitable time range,
such as Last 15 minutes. 2. Refresh the dashboard. 3. Observe CPU or
memory panels. 4. Check Prometheus alert states if the threshold is
exceeded for long enough.

A successful stress test does not by itself prove that an alert fired.
Record only states actually observed.

## 13. Node Exporter failure and recovery

The project screenshots demonstrate the target becoming `DOWN` and then
returning to `UP`.

### Docker Compose installation

Stop Node Exporter:

``` bash
docker compose stop node-exporter
```

Check:

http://localhost:9090/targets

After the next scrape, the target should show `DOWN`.

Restart:

``` bash
docker compose start node-exporter
```

Refresh `/targets`. The target should return to `UP` after successful
scraping.

### Native Ubuntu service installation (alternative only)

Use these commands only if Node Exporter was installed as a native
systemd service:

``` bash
sudo systemctl stop prometheus-node-exporter
sudo systemctl status prometheus-node-exporter
sudo systemctl start prometheus-node-exporter
sudo systemctl status prometheus-node-exporter
```

Do not mix the native systemd procedure with the Docker Compose
procedure. Use the method matching the actual installation.

## 14. Troubleshooting

### Docker daemon unavailable

**Cause:** Docker Desktop may be stopped or WSL integration may be
disabled.

**Fix:** 1. Start Docker Desktop in Windows. 2. Confirm the engine is
running. 3. Enable WSL integration for the Ubuntu distribution. 4.
Check:

``` bash
docker info
docker compose ps
```

### Prometheus target is DOWN

**Possible causes:** Node Exporter is stopped, the target hostname is
wrong, containers are not on the same network, or port `9100` is not
listening.

**Checks:**

``` bash
docker compose ps
docker compose logs --tail=100 prometheus
docker compose logs --tail=100 node-exporter
```

Open `http://localhost:9090/targets`. For the current Compose topology,
verify the target uses the Compose service name, such as
`node-exporter:9100`.

### Connection refused on port 9100

Prometheus reached the configured address, but no process accepted the
connection.

-   Confirm Node Exporter is running.
-   Confirm the scrape target points to the correct service or host.
-   Confirm port `9100` is correct.
-   For a Compose deployment, use the service name on the Compose
    network.

### Prometheus cannot load alert rules

Possible causes include invalid YAML indentation, incorrect file path,
missing volume mount, or a mismatch between `rule_files` and the mounted
path.

Inspect:

``` bash
cat prometheus/prometheus.yml
cat prometheus/alert.rules.yml
docker compose logs --tail=100 prometheus
```

Correct the configuration, restart or reload Prometheus, then inspect
`http://localhost:9090/alerts`.

### Alert remains PENDING

The condition may be true, but the configured `for` duration has not
elapsed. Check the rule duration and expression, allow enough time for
evaluation, and inspect the alert details at `/alerts`.

### Alertmanager shows no alert groups

There may be no firing alerts, or Prometheus may not be connected to
Alertmanager.

Check:

``` bash
docker compose ps
docker compose logs --tail=100 alertmanager
docker compose logs --tail=100 prometheus
```

Confirm Prometheus uses the Alertmanager Compose service name and
internal port, normally `alertmanager:9093`.

### Grafana dashboard has no data

Possible causes: incorrect Prometheus data source URL, unavailable
Prometheus target, mismatched metric labels, or an unsuitable time
range.

1.  Test the Prometheus data source in Grafana.
2.  If using the Compose network, use `http://prometheus:9090`.
3.  Check `http://localhost:9090/targets`.
4.  Run this query in Prometheus:

``` promql
up
```

5.  Select a time range that includes recent data and refresh Grafana.

### Host port already allocated

Another application may be using the configured host port.

``` bash
sudo ss -ltnp
```

Change the host-side port mapping in Compose if required. Keep internal
service ports and container-to-container addresses correct.

### Configuration changes do not appear

``` bash
docker compose config
docker compose restart prometheus
docker compose logs --tail=100 prometheus
```

Then check Prometheus `/status` and `/alerts`.

### WSL2 becomes slow during stress testing

Reduce the number of stress workers, memory percentage, or test
duration. Avoid high memory allocations. Stop the test with `Ctrl+C` if
the environment becomes unresponsive.

## 15. Useful command reference

  Task                      Command
  ------------------------- -------------------------------------
  Enter project directory   `cd ~/devops-project-5`
  Validate Compose          `docker compose config`
  List Compose services     `docker compose config --services`
  Start stack               `docker compose up -d`
  Check containers          `docker compose ps`
  Follow all logs           `docker compose logs -f`
  Prometheus logs           `docker compose logs -f prometheus`
  Restart Prometheus        `docker compose restart prometheus`
  Stop stack                `docker compose down`
  Check disk space          `df -h`
  Check memory              `free -h`
  Check listening ports     `sudo ss -ltnp`
  View project structure    `tree -L 3`
  Check Git status          `git status`

## 16. Testing evidence

The `screenshots/` directory should contain genuine project captures
showing: - Prometheus alert rules in Pending state. - Node Exporter
target in DOWN state. - Prometheus runtime/build information. -
Successful CPU and memory stress-ng runs. - Node Exporter target
recovered to UP. - Alert rules returned to Inactive. - Grafana
dashboard. - Docker Compose services running. - Healthy Prometheus
targets. - Prometheus query interface.

Testing notes belong in:

``` text
documentation/testing-results.md
```

Do not include unrelated personal information or secrets in screenshots.

## 17. Git and GitHub

From the project directory:

``` bash
cd ~/devops-project-5
git status
```

Initialize Git if needed:

``` bash
git init
```

Stage and review files:

``` bash
git add .
git status
git diff --cached
```

Commit:

``` bash
git commit -m "Build Linux infrastructure monitoring and alerting stack"
```

Set the main branch:

``` bash
git branch -M main
```

Add your repository remote (replace with your actual GitHub username and
repository):

``` bash
git remote add origin https://github.com/YOUR_USERNAME/prometheus-grafana-infrastructure-monitoring.git
```

Push:

``` bash
git push -u origin main
```

If a remote already exists, inspect it before changing it:

``` bash
git remote -v
```

Never commit `.env` files, passwords, API tokens, private keys, cloud
credentials, or sensitive personal information. Review `.gitignore` and
`git status` before pushing.

## 18. Skills demonstrated

-   Linux fundamentals and service troubleshooting.
-   Docker and Docker Compose.
-   Node Exporter metrics collection.
-   Prometheus scraping, queries, and alert rules.
-   Grafana dashboards and data sources.
-   Alertmanager integration concepts.
-   Controlled load testing with stress-ng.
-   Failure detection and service recovery.
-   Git, GitHub, and technical documentation.

## 19. Future improvements

-   Configure and test email or other Alertmanager notifications.
-   Monitor multiple Linux servers.
-   Deploy the monitoring stack on AWS EC2.
-   Provision infrastructure using Terraform.
-   Add persistent storage and backup procedures.
-   Add dashboards for additional services and workloads.

## 20. Summary

This project demonstrates a practical monitoring workflow: collect Linux
metrics, store and query them in Prometheus, visualize infrastructure
health in Grafana, define alert rules, and test service availability
through controlled failure and recovery. The repository brings together
configuration, dashboard exports, testing documentation, and screenshots
to make the implementation understandable and reproducible.
