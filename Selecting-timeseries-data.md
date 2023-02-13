Our very first step is to learn how to select data in PromQL. Let's see how to select and filter data based on its metric name and labels at a single timestamp or over a range over time, and how to select data in a time-shifted way.

This query will return all series that have the metric name `demo_api_request_duration_seconds_count`:

```code
demo_api_request_duration_seconds_count
```

You can paste that into the 
