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




