# PromQL Operators

PromQL gives us a number of comparison operators that we can use with our time series to filter:

* == : equal to
* != : not equal to
* < : less than
* <= : less than or equal to
* \> : greater than
* \>= : greater than or equal to

## Using comparison operators with time series data

The reason we would typically use these operators is so that we can apply numeric thresholds in alerting rules


For example, suppose we want to see if our http error rate is larger than .1 over the last 5 minutes, we could write some PromQL using the `>` operator like so:

```sql
rate(http_requests_total{status="500"}[5m]) > 0.1
```

Recall that HTTP 500 is an internal server error.
 

## Challenge exercise


The `process_resident_memory_bytes` metric measures the amount of memory used by a process

Write a query that shows monitored targets that use less than 5MB of resident memory.

<!-- SOlution:
process_resident_memory_bytes / 1024^2 < 5

-->
