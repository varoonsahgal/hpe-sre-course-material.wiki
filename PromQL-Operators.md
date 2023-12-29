# PromQL Operators

PromQL gives us a number of comparison operators that we can use with our time series:

* == : equal to
* != : not equal to
* < : less than
* <= : less than or equal to
* \> : greater than
* \>= : greater than or equal to

## Using comparison operators with time series data


For example, suppose we want to see if our http error rate is larger than .1 over the last 5 minutes, we could write some PromQL using the `>` operator like so:

```sql
rate(http_requests_total{status="500"}[5m]) > 0.1
```

Recall that HTTP 500 is an internal server error.
 

 
