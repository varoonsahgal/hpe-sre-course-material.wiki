# Lab Overview

> :memo: **Note:** You will need to have Go installed for this lab

You can download Go from [here](https://go.dev/doc/install)

Here we will get some practice instrumenting a simple Go application.

Let's start with a simple Go program that just exposes the client library's default registry on the /metrics path on port 8085.

A metrics registry is just a collection of metrics that should all be exposed together as part of a scrape.

For example, you could create a counter and a gauge metric object, register them both with the client library's default registry, and then expose all metrics in that registry on the HTTP path /metrics. 

You can also call methods on the metric objects to update their current state (for example - incrementing a counter).

We will keep all of our Go instrumentation examples in a common parent directory (instr-example), to ease Go dependency handling.

Create the instr-example directory for your Go examples and switch to it:

```code
mkdir instr-example && cd instr-example
```

Initialize the Go module configuration in this new directory:

```code
go mod init instr-example
```

Within this directory, save the following in a file named minimal/main.go:

```go
package main

import (
	"log"
	"net/http"

	"github.com/prometheus/client_golang/prometheus/promhttp"
)

func main() {
	// Serve the default Prometheus metrics registry over HTTP on /metrics.
	http.Handle("/metrics", promhttp.Handler())
	log.Fatalln(http.ListenAndServe(":8085", nil))
}
```

This minimal example only uses the promhttp package from the Go instrumentation client library so far. This package helps us expose Prometheus metrics registries over HTTP to Prometheus.

The promhttp.Handler() function returns a Go HTTP handler that automatically exposes the metrics of the client library's global default registry. We then register this handler with an HTTP server listening on port 8085.

Let's see what metrics output this program produces.

Fetch the client library dependencies:

```go
go get ./...
```

Run the program:

```go
go run ./main.go
```

When navigating to http://localhost:8085/metrics, you should see something like this:

```go
# HELP go_gc_duration_seconds A summary of the pause duration of garbage collection cycles.
# TYPE go_gc_duration_seconds summary
go_gc_duration_seconds{quantile="0"} 0
go_gc_duration_seconds{quantile="0.25"} 0
go_gc_duration_seconds{quantile="0.5"} 0
go_gc_duration_seconds{quantile="0.75"} 0
go_gc_duration_seconds{quantile="1"} 0
go_gc_duration_seconds_sum 0
go_gc_duration_seconds_count 0
# HELP go_goroutines Number of goroutines that currently exist.
# TYPE go_goroutines gauge
go_goroutines 8

# [...omitted lines...]

# HELP process_start_time_seconds Start time of the process since unix epoch in seconds.
# TYPE process_start_time_seconds gauge
process_start_time_seconds 1.62504608706e+09
# HELP process_virtual_memory_bytes Virtual memory size in bytes.
# TYPE process_virtual_memory_bytes gauge
process_virtual_memory_bytes 1.112686592e+09
# HELP process_virtual_memory_max_bytes Maximum amount of virtual memory available in bytes.
# TYPE process_virtual_memory_max_bytes gauge
process_virtual_memory_max_bytes 1.8446744073709552e+19
# HELP promhttp_metric_handler_requests_in_flight Current number of scrapes being served.
# TYPE promhttp_metric_handler_requests_in_flight gauge
promhttp_metric_handler_requests_in_flight 1
# HELP promhttp_metric_handler_requests_total Total number of scrapes by HTTP status code.
# TYPE promhttp_metric_handler_requests_total counter
promhttp_metric_handler_requests_total{code="200"} 0
promhttp_metric_handler_requests_total{code="500"} 0
promhttp_metric_handler_requests_total{code="503"} 0
```

As you can see, even the minimal example program already outputs a lot of metrics. This is because the Go client library registers a number of generic default metrics about the process and runtime in the global default metrics registry that we are exposing. These have different prefixes:

go_*: Metrics about the Go runtime, such as garbage collection durations, the number of currently present goroutines, and so on. These are specific to the Go client library, and client libraries for other languages may expose other runtime-specific metrics for their respective language.

process_*: Generic process-related metrics, such as the process' resident memory usage, the number of open file descriptors, and so on. These are fairly standardized across the official client libraries for different languages.

promhttp_*: Metrics from the promhttp helper package that track the handling of metrics exposition requests.

While these default metrics can be very useful, you may have situations where you want more control and only expose your own custom metrics. You can do that with non-global registries.

# Adding a Custom Metric

Let's add our own custom gauge metric that exposes the current temperature.

Create a new file custom-metric/main.go with the following contents:

```go
package main

import (
	"log"
	"net/http"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promhttp"
)

func main() {
	// Create a gauge metric without any label dimensions.
	temp := prometheus.NewGauge(prometheus.GaugeOpts{
		Name: "home_temperature_fahrenheit",
		Help: "The current temperature in degrees Fahrenheit.",
	})

	// Register the metric with the default registry.
	prometheus.MustRegister(temp)

	// Set the gauge's value to 75.
	temp.Set(75)

	// Expose the metrics on /metrics on port 8085.
	http.Handle("/metrics", promhttp.Handler())
	log.Fatalln(http.ListenAndServe(":8085", nil))
}
```


A few more things are happening now in addition to our initial example:

1. We use the prometheus.NewGauge() function to create a custom gauge metric object with the metric name home_temperature_fahrenheit and a human-readable help string.
2. We register the metric object with the default registry using the prometheus.MustRegister() function.
3. We set the value of the gauge to 75 by calling the Set() method on it.
4. We expose the default registry over HTTP as before.

In addition to prometheus.MustRegister(), there is also a prometheus.Register() function which returns an error instead of panicking in case a metric cannot be added (for example, if a metric with the same name has been registered previously).

Run the program:

```go
go run ./main.go
```

You should now see the new custom metric in the output on http://localhost:8085/metrics:


```go
# HELP home_temperature_fahrenheit The current temperature in degrees Fahrenheit.
# TYPE home_temperature_fahrenheit gauge
home_temperature_fahrenheit 75
```




