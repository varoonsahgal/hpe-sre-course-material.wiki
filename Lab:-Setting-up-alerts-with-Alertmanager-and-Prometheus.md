We can write alerts in Prometheus.  But alerting is only half of the puzzle - we need to send those alerts somewhere so that meaningful action can be taken!  

For instance, maybe once an alert is triggered (perhaps a service is down for more than 1 minute or our website's response time is considerably slow) we want to send out an email to our engineers, or send alerts to PagerDuty.  That way someone can take action and actually remedy the situation.

This is why we have Alert Manager in Prometheus - so we can send out notifications when alerts are triggered!  Alert Manager is a side project from Prometheus.

So, in this lab we will configure Prometheus to ensure that the notifications go the right user(s) with the right information and at the correct frequency.

Here are the steps to follow for the lab:


# Add a Rules File:

```bash
sudo $EDITOR /etc/prometheus/prometheus.yml
```

Then inside the prometheus.yml file add this:

```bash
rule_files:
  - "rules.yml"
```

Save and exit that file after making the edit.

Create and then open the rules.yml file:

```bash
sudo $EDITOR /etc/prometheus/rules.yml
```



# Add an alert to track uptime:

Before we create the alert, let's create a recording of the desired metric:


```bash
groups:
  - name: uptime
    rules:
      - record: job:uptime:average:ft
        expr: avg without (instance) (up{job="forethought"})
```

Now, based on the recording, let's create an alert:


```bash
groups:
  - name: uptime
    rules:
      - record: job:uptime:average:ft
        expr: avg without (instance) (up{job="forethought"})
      - alert: ForethoughtApplicationDown
        expr: job:uptime:average:ft < .75
        for: 30s
        labels:
          severity: page
          team: devops
```

Go ahead and save then exit. 

Now, restart Prometheus:

```bash
sudo systemctl restart prometheus
sudo systemctl status prometheus
```


# Configure Alertmanager to Use an SMTP Smarthost

Go ahead and open the Alertmanager configuration file:

```bash
sudo $EDITOR /etc/alertmanager/alertmanager.yml
```

Then, define the global settings:

```bash
global:
  resolve_timeout: 5m
  smtp_smarthost: 'localhost:25'
  smtp_from: 'prometheus'
```

# Setup Alert manager routing

Set up the backup route:

```bash
route:
  receiver: 'email_backup'
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1m
```

Then, setup the route for critical alerts:

```bash
route:
  receiver: 'email_backup'
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1m
  routes:
    - match:
        severity: 'critical'
      group_by: ['team']
      receiver: 'email_pager'
```

Finally, setup the route for team alerts:

```bash
route:
  receiver: 'email_backup'
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1m
  routes:
    - match:
        severity: 'critical'
      group_by: ['team']
      receiver: 'email_pager'
      routes:
        - match:
            team: devops
            receiver: 'email_devops'
```


# Create the needed Receivers:

Go ahead and create the receivers - these are the actual email addresses you want to send the alerts to

```bash
receivers:
- name: 'email_backup'
  email_configs:
    - to: 'alerts@forethoughtapp.io'
- name: 'email_pager'
  email_configs:
    - to: 'oncall@forethoughtapp.io'
- name: 'email_devops'
  email_configs:
    - to: 'devops@forethoughtapp.io'
```

Save and exit.  Then, go ahead and restart Alertmanager:


```bash
sudo systemctl restart alertmanager
```








