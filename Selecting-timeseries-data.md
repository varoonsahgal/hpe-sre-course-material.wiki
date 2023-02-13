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

You can then also add more label matchers using commas:

```promql
demo_api_request_duration_seconds_count{method="POST", path="/api/bar"}
```

The result may look like this:


<img width="1576" alt="Screen Shot 2023-02-13 at 1 23 16 AM" src="https://user-images.githubusercontent.com/25653204/218385689-e5910c06-4d54-4d51-8654-f896c58ce3d1.png">

