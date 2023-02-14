## Lab Overview

In this lab,  we will scrape a demo service and then configure example alerting rules for it. 

We have a demo service in a Docker image that you can run locally.

Let's scrape three instances of our local demo service that exposes synthetic metrics about HTTP API calls, resource usage, and more.

You can run three instances of the demo service by running these commands in 3 separate windows

```code
docker run -p 8080:8080  varoon10/prometheus-demo-service
docker run -p 8081:8080  varoon10/prometheus-demo-service
docker run -p 8082:8080  varoon10/prometheus-demo-service
```

Set the contents of your prometheus.yml Prometheus configuration file to:

```
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'demo'
    static_configs:
      - targets:
        - 'localhost:8080'
        - 'localhost:8081'
        - 'localhost:8082'
```

This way we have multiple targets to scrape.

This instructs Prometheus to scrape the three demo service targets every 15 seconds, and it also sets the global rule evaluation interval to the same duration.

Reload the Prometheus configuration by sending a HUP signal to the Prometheus process:

```code
killall -HUP prometheus
```

Navigate to your Prometheus server's status page at http://<machine-ip>:9090/targets and verify that the three demo service targets are being scraped successfully.


