Our very first step is to learn how to select data in PromQL. Let's see how to select and filter data based on its metric name and labels at a single timestamp or over a range over time, and how to select data in a time-shifted way.

This query will return all series that have the metric name `demo_api_request_duration_seconds_count`:

```code
demo_api_request_duration_seconds_count
```

You can paste that into the Prometheus expression browser to run the query.

This will return many series that all share the same metric name, but have different label value combinations for the instance, job, method, path and status labels. The output of running that query will look like this:


<img width="1040" alt="Screen Shot 2023-02-13 at 1 13 08 AM" src="https://user-images.githubusercontent.com/25653204/218384101-29f2b1bb-11f3-4856-b961-27fb9a5de41a.png">

## Using labels

To query only those series of the `demo_api_request_duration_seconds_count` metric that have the method="POST" label, append that condition in curly braces right after the metric name:

```code
demo_api_request_duration_seconds_count{method="POST"}
```

You can then also add more label matchers using commas - note that when combining multiple matchers, all of them need to apply in order to select a series.


```promql
demo_api_request_duration_seconds_count{method="POST", path="/api/bar"}
```

The result may look like this:

<img width="1033" alt="Screen Shot 2023-02-13 at 1 24 06 AM" src="https://user-images.githubusercontent.com/25653204/218385814-57fef5b5-92ba-4441-904a-5a9b18107757.png">'

You can even omit the metric name completely and retrieve all series whose path label starts with /api:

```code
{path=~"/api.*"}
```

Go ahead and run that and you will see different metric names returned in the result set!  Including counters, sums, etc..
