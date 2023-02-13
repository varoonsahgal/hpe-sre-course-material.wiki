Counter metrics can only increase since they maintain a running count of the given metric - so you pretty much never care about the absolute value of a counter metric.

For example, if you just graph demo_api_request_duration_seconds_count, it will look something like this:


<img width="891" alt="Screen Shot 2023-02-13 at 3 24 35 AM" src="https://user-images.githubusercontent.com/25653204/218406970-d65494ce-bfab-4a9b-91a3-cf1d1d5080e6.png">


But this information is not that useful.  Instead, you typically want to know how fast a counter increases. PromQL has different functions for this.


## Rate function

The most common function for calculating the rate of change is rate(). rate() calculates the per-second increase of a counter as averaged over a specified window of time. To tell rate() the window of time to average over, we have to add a range selector after the series selector, like [5m] for a five-minute window. 

For example, this tells us the per-second increase of all the `demo_api_request_duration_seconds_count` series as averaged over a five-minute window:

```code
rate(demo_api_request_duration_seconds_count[5m])
```

This is a lot more useful:

<img width="1267" alt="Screen Shot 2023-02-13 at 3 35 47 AM" src="https://user-images.githubusercontent.com/25653204/218409304-fb845200-fba6-4e43-81d4-7c021c99cb5f.png">

rate() and related functions have two behaviors that are important to understand:

Counter metrics can reset to 0 when a scraped process restarts, but rate() automatically handles this by assuming that any decrease in a counter value is a reset. It can then adjust subsequent samples for this.
Rates are extrapolated from the first and last samples under the window boundary to the actual window edges. Thus you may get non-integer rates even for counters that only increase by integer amounts.
The diagram below illustrates these aspects:

<img width="843" alt="Screen Shot 2023-02-13 at 3 44 28 AM" src="https://user-images.githubusercontent.com/25653204/218411124-e74f585f-9280-4ee6-8a77-2702e7d058a9.png">



<img width="879" alt="Screen Shot 2023-02-13 at 3 47 01 AM" src="https://user-images.githubusercontent.com/25653204/218411711-4e74151e-f3e2-467d-a24b-5da7fe795a76.png">



Instead of calculating the per-second rate, you can also query the total increase over a given time window using the increase() function:

increase(demo_api_request_duration_seconds_count{job="demo"}[1h])


## Rate only works with counter metrics
The rate(), irate(), and increase() functions only work for counter metrics, since they treat any decrease in value as a counter reset and can only output non-negative results. 

For gauge metrics that track a value that can go up or down (like temperatures or used memory or disk space), use the delta() and deriv() functions instead.

The deriv() function calculates the per-second derivative of a set of series under a specified time window. For example, to calculate by how much disk usage is going up or down per-second when looking at a 15-minute window, query:

```
deriv(demo_disk_usage_bytes{job="demo"}[15m])
```

The result should look like this:

<img width="912" alt="Screen Shot 2023-02-13 at 3 49 44 AM" src="https://user-images.githubusercontent.com/25653204/218412293-3416a0ea-fd9c-485a-9bce-92d007fd8856.png">


The predict_linear() function is an extension to this that allows you to predict what the value of a gauge will be in a given amount of time in the future. For example, the following query will try to predict what the disk usage is in one hour, based on its development in the last 15 minutes:

```
predict_linear(demo_disk_usage_bytes{job="demo"}[15m], 3600)
```

This can be useful for building alerts that tell you if the disk is about to fill up in several hours.

## Challenge Exercises
1. The demo_cpu_usage_seconds_total metric counts the number of seconds spent in different CPU modes since process start time. Build a query that calculates the CPU usage in number of cores, as averaged over the last 10 minutes.

Hint: A single CPU core can spend at most 1 second per second in a given CPU mode (otherwise it would have to bend time!). Note that each demo service instance simulates having 4 cores, but does not split up the metric demo_cpu_usage_seconds_total by each core. Thus, this metric aggregates all four cores into a single time series for each mode, and the per-second increase for each mode can be at most 4, with 4 being equivalent to 100% usage of all four cores in a given mode, and 0 being equivalent to 0% usage.

2. Build a query that calculates by how much the gauge metric process_resident_memory_bytes is going up or down per second for all monitored processes, averaged over the last minute.






