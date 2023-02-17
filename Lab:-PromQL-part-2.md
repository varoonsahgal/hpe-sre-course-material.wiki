## Filtering by value and Thresholds
PromQL allows filtering a set of series based on their sample value, by providing a set of filtering binary operators (>, <, ==, etc.). The most common use case for this kind of filtering is to apply thresholds in alerting rules. For example, if we wanted to find all HTTP paths that have a status="500" error rate larger than 20% as measured over the last 15 minutes, we could add a > 0.2 filter operator to a rate expression:

```go
rate(demo_api_request_duration_seconds_count{status="500",job="demo-service"}[15m]) > 0.2
```

This should result in only some of the error rates being shown, depending on if and when they were over the threshold:

