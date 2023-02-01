We can write alerts in Prometheus.  But alerting is only half of the puzzle - we need to send those alerts somewhere so that meaningful action can be taken!  

For instance, maybe once an alert is triggered (perhaps a service is down for more than 1 minute or our website's response time is considerably slow) we want to send out an email to our engineers, or send alerts to PagerDuty.  That way someone can take action and actually remedy the situation.

This is why we have Alert Manager in Prometheus!

Here are the steps to follow:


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


# Add a Rules File:



