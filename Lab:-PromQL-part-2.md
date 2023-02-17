## Working with Histograms

Let's learn how to interpret histogram metrics and how to calculate quantiles (a generalized form of percentiles) from them.

## Histogram representation in Prometheus

Prometheus client libraries support tracking and exposing histogram metrics, which allow a service to record the distribution of a stream of numeric values into a set of ranged buckets. Histograms usually track measurements like request latencies or response sizes, but can fundamentally track any value that fluctuates in magnitude according to some distribution. Prometheus histograms sample data on the client-side, meaning that they count observed values using a number of configurable (e.g. latency) buckets and then expose those buckets as individual counter time series.

An example of a non-cumulative histogram tracking the number of requests for several latency ranges (buckets) could look like this:


<img width="1028" alt="Screen Shot 2023-02-17 at 7 12 01 AM" src="https://user-images.githubusercontent.com/25653204/219650619-e0a110f8-9393-442e-9b82-4213bcb01b06.png">


Each bar represents a ranged bucket, indicating how many requests have been recorded for that latency range so far. Note how there is a final bucket whose range stretches all the way to infinity (+Inf), acting as a catch-all bucket to count any requests that take too long to be counted into any of the previous buckets.

Internally in Prometheus, histograms are implemented as a group of counter time series that each represent the current count for a given bucket (e.g. "no. of requests under 25ms", "no. of requests under 50ms", "no. of requests under 100ms", and so on). The per-bucket counters are cumulative in Prometheus, meaning that buckets for larger ranges include the counts for all lower-ranged buckets as well. To indicate which bucket a series represents, each histogram bucket time series has an le label. The le stands for "less than or equal" and specifies the bucket's upper value boundary as a number encoded in a string label value (e.g. le="0.05" for an upper boundary of 0.05 seconds). This label adds an additional cardinality dimension to any existing labels you are already tracking on the same histogram metric.

The same histogram as above would look like this in Prometheus' cumulative representation:

<img width="1122" alt="Screen Shot 2023-02-17 at 7 14 12 AM" src="https://user-images.githubusercontent.com/25653204/219651037-433c98b1-c67e-4f68-8652-1d32c56e8d7a.png">

The above histogram might get serialized into Prometheus' metrics exposition format like this:


```go
# HELP http_request_duration_seconds A histogram of the request duration.
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{le="0.025"} 20
http_request_duration_seconds_bucket{le="0.05"} 60
http_request_duration_seconds_bucket{le="0.1"} 90
http_request_duration_seconds_bucket{le="0.25"} 100
http_request_duration_seconds_bucket{le="+Inf"} 105
http_request_duration_seconds_sum 21.322
http_request_duration_seconds_count 105
```

Our demo service exports a histogram demo_api_request_duration_seconds_bucket that tracks the distribution of API request durations. Since this histogram exports 26 buckets per tracked sub-dimension, this metric has a lot of time series. Let's first look at the raw histogram for only one combination of request dimensions, from one instance:

```go
demo_api_request_duration_seconds_bucket{instance="localhost:8080",method="POST",path="/api/bar",status="200",job="demo-service"}
```

You should see 26 series that each represent one observation bucket, identified by the le label:

<img width="1629" alt="Screen Shot 2023-02-17 at 7 22 01 AM" src="https://user-images.githubusercontent.com/25653204/219652513-cc1a2e57-766d-4730-b745-211737437a3f.png">

## Approximating quantiles from histograms

A histogram can help you answer questions like "How many of my requests take longer than 100ms to complete?" (provided the histogram has a bucket configured that has a 100ms boundary). On the other hand, you often would like to answer a related question like: "What is the latency under which 99% of my queries complete?". This is kind of value is called a [percentile](https://en.wikipedia.org/wiki/Percentile) or [quantile](https://en.wikipedia.org/wiki/Quantile). We use the two terms almost interchangeably in Prometheus, except that target percentiles are specified in the 0 - 100 range, while quantiles are expressed between 0 and 1. So the 99th percentile would be equivalent to a target quantile of 0.99.

If your histogram buckets are fine-grained enough, you can calculate quantiles from it using the histogram_quantile(φ scalar, b instant-vector) function. This function takes a target quantile (0 ≤ φ ≤ 1) and a histogram metric as inputs and outputs corresponding quantile values.

Mathematically, how does histogram_quantile() get from a histogram to a quantile? Take a look at the original example histogram again:

<img width="1251" alt="Screen Shot 2023-02-17 at 7 26 51 AM" src="https://user-images.githubusercontent.com/25653204/219653405-5866dac0-4b20-4477-99ed-946e28e03dad.png">


To calculate the 90th percentile latency, we would have to find the 94.5th item (90% * 105), when going through requests in increasing latency order. The 94.5th item would fall into the 4th bucket. Let's zoom into the 4th bucket and calculate:

<img width="1239" alt="Screen Shot 2023-02-17 at 7 27 38 AM" src="https://user-images.githubusercontent.com/25653204/219653550-ea3ca4ff-01fa-44bb-9c35-6c9126c30d6b.png">

Going back to our demo service, we could attempt to calculate the 90th percentile API latency over all time for all dimensions like this:

```go
# BAD!
histogram_quantile(0.9, demo_api_request_duration_seconds_bucket{job="demo"})
```
This is not very useful or reliable. The bucket counters reset when individual service instances are restarted, and you usually want to see what the latency is "now" (for example, as measured over the last 5 minutes), rather than over the entire time of the metric. You can achieve this by applying a rate() function to the underlying histogram bucket counters, which yields a derived histogram that only takes into account the most recent increments to the bucket counters within the last 5 minutes, while also dealing with counter resets correctly:


<img width="1141" alt="Screen Shot 2023-02-17 at 7 28 26 AM" src="https://user-images.githubusercontent.com/25653204/219653719-c0092278-e280-46c9-883f-bbc3f09f0f03.png">


<img width="1078" alt="Screen Shot 2023-02-17 at 7 28 39 AM" src="https://user-images.githubusercontent.com/25653204/219653767-de6835ac-fdc0-4831-a854-ee7a02bee877.png">

Note that the Y-axis unit of the derived histogram does not matter ("per second" for rate() or "per-5-minutes" if we had used increase()). Only the size ratios between buckets of the same derived histogram are relevant for the histogram_quantile() calculation.

Calculate the 90th percentile API latency over the last 5 minutes like this:

```go
# GOOD!
histogram_quantile(0.9, rate(demo_api_request_duration_seconds_bucket{job="demo"}[5m]))
```

This is much better and will look like this:

<img width="1100" alt="Screen Shot 2023-02-17 at 7 29 26 AM" src="https://user-images.githubusercontent.com/25653204/219653887-d769dc83-df15-4aef-a798-717d23636efd.png">


However, this shows you the 90th percentile for every sub-dimension (job, instance, path, method, and status). Again, we might not be interested in all of those dimensions and want to aggregate some of them away. Fortunately, you can compose Prometheus' sum aggregation operator with the histogram_quantile() function during query time to compute aggregated quantiles! Assuming that the histogram buckets are configured in the same way (same number of buckets with same upper bounds) between the dimensions we want to aggregate over, we can add buckets with identical le label values together between the different dimensions to get an aggregate histogram. We can then use that aggregate histogram as an input to the histogram_quantile() function.


The following query calculates the 90th percentile latency, but splits the result only by job, instance and path dimensions:

```go
histogram_quantile(
  0.9,
  sum without(status, method) (
    rate(demo_api_request_duration_seconds_bucket{job="demo-service"}[5m])
  )
)
```

The graph will now look like this:

<img width="1087" alt="Screen Shot 2023-02-17 at 7 31 09 AM" src="https://user-images.githubusercontent.com/25653204/219654203-2e3620ae-409d-4949-980b-0093c39aeca9.png">

Computing quantiles from histograms always introduces some amount of statistical error. This error depends on your bucket sizes, the distribution of the observed values, as well as the target quantiles you want to calculate. To learn more about this, read about [Errors of quantile estimation](https://prometheus.io/docs/practices/histograms/#errors-of-quantile-estimation) in the Prometheus documentation.

## Challenge exercises

1. Build a query that calculates the total percentage of demo API requests that finish within 0.0001 seconds as compared to the total number of all requests, averaged over the last 5 minutes.

2. Build a query that calculates the 50th percentile latency of demo API requests, split out by status code and method, as averaged over the last minute.




# Filtering by value and Thresholds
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

# Set Operations

Often you need to filter or merge one set of time series with another set. For this, Prometheus provides three set binary operators that work between instant vectors:

* and (set intersection) — Example use case: Alert on high error rates, but only if the corresponding total rate is above some threshold.
* or (set union) — Example use case: Graph one set of series, but fill up missing values from another series.
* unless (set difference / relative complement) — Example use case: Alert on low disk space, unless it's a read-only filesystem.
Similar to arithmetic and filtering binary operators, these set operators try to find matching series between the left and right side based on identical label sets, unless you provide an on() or ignoring() modifier to specify how matches should be found.

For the and operator, if a match is found, the left-hand-side series becomes part of the output. If no matching series exists on the right, the series is omitted from the output.

For example, you may want select any HTTP endpoints that have a 90th percentile latency higher than 50ms (0.05s) but only for the dimensional combinations that receive more than one request per second. We will use the histogram_quantile() function to calculate the 90th percentile latency for each sub-dimension. To filter the resulting bad latencies and retain only those that receive more than one request per second, we can query for:

```go 
  histogram_quantile(0.9, rate(demo_api_request_duration_seconds_bucket{job="demo"}[5m])) > 0.05
and
  rate(demo_api_request_duration_seconds_count{job="demo"}[5m]) > 1
```


<img width="1073" alt="Screen Shot 2023-02-17 at 7 07 02 AM" src="https://user-images.githubusercontent.com/25653204/219649716-d56f2731-0c0e-4002-bfd0-6dbbcfab9f3b.png">

Instead of taking the intersection, sometimes you want to build the union out of two sets of time series. Prometheus provides the or set operator for this. It results in the series of the left-hand side of the operation, as well as any series from the right-hand side which don't have matching label sets on the left. For example, to list all request rates which are either below 10 or above 30, query for:

```go
  rate(demo_api_request_duration_seconds_count{job="demo"}[5m]) < 10
or
  rate(demo_api_request_duration_seconds_count{job="demo"}[5m]) > 30
```

The result will look like this in a graph:


<img width="1079" alt="Screen Shot 2023-02-17 at 7 07 53 AM" src="https://user-images.githubusercontent.com/25653204/219649903-551b8f1b-a793-46a1-bf85-f7c912744976.png">


As you can see, using value filters and set operations in graphs can lead to time series appearing and disappearing within the same graph, depending on whether they match a filter or not at any time step along the graph. Generally, using this kind of filter logic is recommended only for alerting rules.

There is also an unless operator, which only keeps series from the left-hand side if equivalent label sets do not exist on the right-hand side (the right side "cuts out" elements from the left side).

You now know how to build set intersections, unions, and differences out of labeled time series.

## Exercises

1. Build a query that shows the demo API 95th percentile latency in seconds split out by path, method, status (averaged over 5 minutes), unless a dimensional combination receives less than 1 request per second (averaged over 5 minutes).


# Working with Timestamp Metrics

In this section, we will learn how to make use of metrics that contain timestamps.

Components in the Prometheus ecosystem frequently expose timestamps. For example, this might be the last time that a batch job completed successfully, the last time a configuration file was reloaded successfully, or when a machine was booted. By convention, times are represented as [Unix timestamps](https://en.wikipedia.org/wiki/Unix_time) in seconds since January 1, 1970 UTC.

For example, the demo service exposes the last time when a simulated batch job succeeded:

```go
demo_batch_last_success_timestamp_seconds{job="demo-service"}
```

This batch job is simulated to be run once per minute, but fails in 25% of all attempts. In the failure case, the demo_batch_last_success_timestamp_seconds metric keeps its last value until another successful run occurs.

If you graph the raw timestamp, it will look somewhat like this:
<img width="1157" alt="Screen Shot 2023-02-17 at 8 30 34 AM" src="https://user-images.githubusercontent.com/25653204/219665680-3fc2701e-6231-4b13-8b3a-35328d4d902b.png">


As you can see, the raw timestamp value is usually not very useful by itself. Instead, you often want to know how old the timestamp value is, so you can spot batch jobs that are long overdue. A common pattern is to subtract the timestamp in the metric from the current time, as provided by the time() function:

```go
time() - demo_batch_last_success_timestamp_seconds{job="demo"}
```

This yields the time in seconds since the last successful batch job run:


<img width="1174" alt="Screen Shot 2023-02-17 at 8 32 03 AM" src="https://user-images.githubusercontent.com/25653204/219665977-99863735-c5c6-400e-a8d2-5267259862a4.png">

If you wanted to convert this age from seconds into hours, you could divide the result by 3600:

```go
(time() - demo_batch_last_success_timestamp_seconds{job="demo"}) / 3600
```

An expression like this is useful for both graphing and alerting. When visualizing the timestamp age like above, you receive a sawtooth graph, with linearly increasing lines and regular resets to 0 when the batch job completes successfully. If a sawtooth spike gets too large, this indicates a batch job that has not completed in a long time. You can also alert on this by adding a > threshold filter to the expression and alerting on the resulting time series.

To simply list instances for which the batch job has not completed in the last 1.5 minutes, you can run the following query:

```go
time() - demo_batch_last_success_timestamp_seconds{job="demo"} > 1.5 * 60
```

<img width="1636" alt="Screen Shot 2023-02-17 at 8 34 21 AM" src="https://user-images.githubusercontent.com/25653204/219666473-2cd3160f-9f0b-4ea3-a25d-aea4d2ef05b6.png">

You now know how to transform raw timestamp metrics into relative ages, which is helpful both for graphing and alerting.

## Exercises

1. Build a query that shows the number of processed bytes (demo_batch_last_run_processed_bytes) for demo batch jobs that have had successful runs within the last 60 seconds.


2. Build a query that shows batch jobs for which the last run was successful (in addition to demo_batch_last_success_timestamp_seconds, there is a demo_batch_last_run_timestamp_seconds metric that gets updated on every run of the batch job, regardless of whether a run was successful or not).






