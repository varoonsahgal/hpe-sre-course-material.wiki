# Lab Overview
Here we will get some practice instrumenting a simple Go application.

Let's start with a minimal example of a Go program that just exposes the client library's default registry on the /metrics path on port 8085, without tracking any custom metrics yet.

We will keep all of our Go instrumentation examples in a common parent directory (instrumentation-examples), to ease Go dependency handling.

Create the instrumentation-examples directory for your Go examples and switch to it:

```code
mkdir instrumentation-examples && cd instrumentation-examples
```

Initialize the Go module configuration in this new directory:

```code
go mod init instrumentation-examples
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
	log.Fatalln(http.ListenAndServe(":8080", nil))
}
```

This minimal example only uses the promhttp package from the Go instrumentation client library so far. This package helps us expose Prometheus metrics registries over HTTP to Prometheus.

The promhttp.Handler() function returns a Go HTTP handler that automatically exposes the metrics of the client library's global default registry. We then register this handler with an HTTP server listening on port 8080.

Let's see what metrics output this program produces.

 Fetch the client library dependencies:


