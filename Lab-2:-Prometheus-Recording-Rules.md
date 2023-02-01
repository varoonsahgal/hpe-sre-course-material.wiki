Why do we use recording rules in Prometheus?

Well, the documentation states that recording rules `allow you to precompute frequently needed or computationally expensive expressions and save their result as a new set of time series. `

Basically, recording rules are the go-to approach for speeding up the performance of queries that take too long to return, and they are also commonly used to alias complex or repetitive PromQL subexpressions

Let's see how they work in this hands-on:


# Implement a Recording Rule to Pre-Calculate CPU Usage

Log in to the Prometheus server.

Create a directory to store rules files:

```bash
sudo mkdir -p /etc/prometheus/rules
```

Edit the Prometheus config and add a rules location:

```bash
sudo vi /etc/prometheus/prometheus.yml
```
Inside that file type:

```bash
rule_files:
  - "/etc/prometheus/rules/*.yml"
```


Create a rules file for hpe-gateway server metrics:

```bash
sudo vi /etc/prometheus/rules/hpe-gateway.yml
```

Implement a recording rule to pre-calculate CPU usage for the server:

```bash
groups:
- name: hpe_gateway
  rules:
  - record: hpe_gateway:cpu_usage
    expr: sum(rate(node_cpu_seconds_total{instance='hpe-gateway:9100',mode!='idle'}[5m])) * 100 / 2
```

Restart Prometheus to load the new configuration:

```bash
sudo systemctl restart prometheus
```

Access the expression browser (http://<PROMETHEUS_SERVER_PUBLIC_IP>:9090/graph) and run a query to verify you can see the pre-calculated data:

```bash
hpe_gateway:cpu_usage[5m]
```

# Add a Recording Rule to Pre-Calculate Memory Usage

Edit the rules file:

```bash
sudo vi /etc/prometheus/rules/hpe-gateway.yml
```

Add a recording rule to pre-calculate memory usage for the server:

```bash
groups:
- name: hpe_gateway
  rules:
  - record: hpe_gateway:cpu_usage
    expr: sum(rate(node_cpu_seconds_total{instance='hpe-gateway:9100',mode!='idle'}[5m])) * 100 / 2
  - record: hpe_gateway:memory_usage
    expr: 100 - (node_memory_MemAvailable_bytes{instance='hpe-gateway:9100'} / node_memory_MemTotal_bytes{instance='hpe-gateway:9100'}) * 100
```

Restart Prometheus to load the new configuration:

```bash
sudo systemctl restart prometheus
```

Access the expression browser (http://<PROMETHEUS_SERVER_PUBLIC_IP>:9090/graph) and run a query to verify you can see the pre-calculated data:

```bash
hpe_gateway:memory_usage[5m]
```

You can also check out the rules interface (http://<PROMETHEUS_SERVER_PUBLIC_IP>:9090/rules) to see the status of your rules.