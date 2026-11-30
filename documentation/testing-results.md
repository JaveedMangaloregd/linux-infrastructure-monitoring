# Testing Results

## 1. Prometheus Target Monitoring
- Prometheus target successfully scraped.
- Node Exporter target successfully scraped.
- Node Exporter availability monitored through Prometheus.
- Scrape interval configured to 15 seconds.

## 2. CPU Stress Testing
- CPU load generated using stress-ng.
- Two CPU workers used.
- Test duration: 180 seconds.
- Test completed successfully with zero failures.

## 3. Memory Stress Testing
- Memory stress generated using stress-ng.
- One VM worker used.
- Memory allocation: 30% of available memory.
- Test duration: 120 seconds.
- Test completed successfully with zero failures.

## 4. Infrastructure Dashboard
Grafana dashboard visualizes:
- CPU utilization
- CPU load
- Disk utilization
- Network receive traffic

## 5. Alert Rules
Four Prometheus alert rules configured:
- HighCPUUsage
- HighMemoryUsage
- HighDiskUsage
- NodeExporterDown

## 6. Failure and Recovery Testing
- Node Exporter service stopped.
- Prometheus detected the Node Exporter target as DOWN.
- NodeExporterDown entered Pending state.
- Node Exporter service restarted.
- Prometheus detected the target as UP.
- Alert rules returned to Inactive.

## 7. Result
The monitoring stack successfully collected infrastructure metrics,
visualized system performance and detected Node Exporter unavailability.

Screenshots provide evidence of the monitoring, testing and recovery process.
