## Filtering by value and Thresholds
PromQL allows filtering a set of series based on their sample value, by providing a set of filtering binary operators (>, <, ==, etc.). The most common use case for this kind of filtering is to apply thresholds in alerting rules. For example, if we wanted to find all HTTP paths that have a status="500" error rate larger than 20% as measured over the last 15 minutes, we could add a > 0.2 filter operator to a rate expression:

(Note that you may have to change the job name to demo-service)

```go
rate(demo_api_request_duration_seconds_count{status="500",job="demo"}[15m]) > 0.2
```

This should result in only some of the error rates being shown, depending on if and when they were over the threshold:

<img width="1052" alt="Screen Shot 2023-02-17 at 6 28 28 AM" src="https://user-images.githubusercontent.com/25653204/219639822-38569b7b-316b-4086-a0e8-e8aa12362593.png">

This kind of filtering does not only work with a single number. PromQL allows you to filter one set of time series by another set of series. As with binary arithmetic operations between sets of series, the comparison operator automatically applies between series with identical label sets on both the left and right side of the comparison. The on() / ignoring() and group_left() / group_right() modifiers also work just like with the arithmetic binary operators we learned about earlier.

The following example selects the status="500" error rates for all label sets (path / method / ... combinations) where that error rate is more than 1/50th (or 2%) of the total request rate for the same label set:


```go
  rate(demo_api_request_duration_seconds_count{status="500",job="demo"}[5m]) * 50
> ignoring(status)
  sum without(status) (rate(demo_api_request_duration_seconds_count{job="demo"}[5m]))
```

Note that we have to ignore the status label in the matching since it is always 500 on one side and missing on the other.

This will also look a bit odd, since series appear and disappear based on their current error rate ratio at each step:

<img width="1051" alt="Screen Shot 2023-02-17 at 6 34 10 AM" src="https://user-images.githubusercontent.com/25653204/219641679-359a0bd4-4753-44e2-b852-f014c1f800dd.png">

You could also compute the predicted disk usages for the demo service instances in one hour, but filtered down to only those instances where the disk is predicted to be full:

This should produce an empty output for the demo job.

Prometheus supports the following filter operators:

```code
==

!=

<

<=

>

>=

```

Sometimes you may want to know the result of a comparison operator without actually removing any output series. To achieve this, you can add a bool modifier to the operator to keep all series, but set the output sample value into a 1 (comparison is true) or 0 (comparison is false).

For example, to simply show which request rates out of a set are above or below 0.2 per second, you could query for:

```go
rate(demo_api_request_duration_seconds_count{job="demo"}[5m]) > bool 0.2
```

This will show you a 0 or 1 for all label sets of the input series:


<img width="1066" alt="Screen Shot 2023-02-17 at 6 37 09 AM" src="https://user-images.githubusercontent.com/25653204/219642756-d561ed06-092d-4aff-b972-d713e3764faf.png">


This allows you to turn numeric conditions into boolean output values.

## Challenge Exercises

1. Build a query that shows monitored targets that use less than 20MB of resident memory (process_resident_memory_bytes metric).

Note that this time series outputs memory in raw number of bytes not MB - so you will have to convert to MB in order to compare.

FYI (not a hint) - in case you were wondering, `process_resident_memory_bytes` is a time series representing the physical memory occupied by the Prometheus process

2. Build a query that shows all HTTP handlers (handler label on the prometheus_http_requests_total metric) within the Prometheus server that have received no queries at all in the last 5 minutes.

## Set Operations

Often you need to filter or merge one set of time series with another set. For this, Prometheus provides three set binary operators that work between instant vectors:

* and (set intersection) — Example use case: Alert on high error rates, but only if the corresponding total rate is above some threshold.
* or (set union) — Example use case: Graph one set of series, but fill up missing values from another series.
unless (set difference / relative complement) — Example use case: Alert on low disk space, unless it's a read-only filesystem.
Similar to arithmetic and filtering binary operators, these set operators try to find matching series between the left and right side based on identical label sets, unless you provide an on() or ignoring() modifier to specify how matches should be found.





