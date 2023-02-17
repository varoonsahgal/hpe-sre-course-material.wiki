## Inspecting scrape health

In this step, we will learn how inspect the scrape health of our instances over time.

Whenever Prometheus scrapes a target, it stores a synthetic sample with the metric name up and the job and instance labels of the scraped instance. If the scrape was successful, the value of the sample is set to 1. It is set to 0 if the scrape fails. Thus, we can easily query which instances are currently "up" or "down" by querying for:

```go
up{job="demo-service"}
```

Currently, this should show a 1 (up) value for each of the three demo service instances.

If you were to stop an instance the same query would now show one instance as down with a value of 0.


To only show down instances, you could filter for the value 0 like so:

```go
up{job="demo-service"} == 0
```

You probably wont be seeing anything returned for that query.

To get the total count of down instances:

```go
count by(job) (up{job="demo"} == 0)
```

These kinds of queries are useful for basic scrape health alerting.

NOTE: When there are no down instances, this query returns an empty result instead of a single output series with a count of 0. This is because count() is an aggregation operator that expects a set of dimensional time series as its input and can group the output series according to a by or without clause. Any output groups could only be based on existing input series - if there are no input series at all, no output is produced.

## Exercises

1. Build a query that outputs jobs that have fewer than 50% of healthy instances.


2. Build a query that outputs jobs that have at least 2 healthy instances.














