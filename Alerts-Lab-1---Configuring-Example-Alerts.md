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


