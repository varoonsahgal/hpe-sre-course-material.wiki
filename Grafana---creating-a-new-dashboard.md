Let's create a new dashboard in which we can visualize some data from our Prometheus service running locally.

On the left you will see this option to allow you to create a new dashboard:

<img width="599" alt="Screen Shot 2023-02-12 at 12 15 38 PM" src="https://user-images.githubusercontent.com/25653204/218326657-b1fef050-981d-4ec5-bd60-3c2bb979fbb8.png">

Now you will see an empty dashboard:

<img width="995" alt="Screen Shot 2023-02-12 at 12 26 10 PM" src="https://user-images.githubusercontent.com/25653204/218326679-597bfe73-6157-45ff-88dd-e2b6d75f99e5.png">

Let's go ahead and save the dashboard so that we can access it later, go ahead and click the floppy disk icon in the top right of the page:

<img width="494" alt="Screen Shot 2023-02-12 at 1 02 15 PM" src="https://user-images.githubusercontent.com/25653204/218328549-ca9ffcb4-6006-4b1e-80a6-db53d12f7ce8.png">

Give it a name of "Demo Dashboard" and hit the save button

<img width="539" alt="Screen Shot 2023-02-12 at 1 03 23 PM" src="https://user-images.githubusercontent.com/25653204/218328614-601ed2b0-586e-46d4-9ae1-b660336e5e4c.png">

The dashboard is now saved and can be viewed again later. We recommend saving the dashboard after any change you make so that the changes are not lost.


## Configuring a Graph Panel

Grafana supports many visualization panel types: time series graphs, bar charts, single-number displays, histogram panels, tables, alert lists, and many more. In this training, we will explore only a few of them.

As our first panel, let's add a graph (the default visualization type) showing the HTTP request rates for three instances of our synthetic demo service that we have running locally via Docker. In this example, we'll break the request rates up by their request path and method, but depending on your needs you may want to choose different aggregations in your dashboards.

## Creating the panel

Press the "Add panel" button in the top menu of your new dashboard:

<img width="810" alt="Screen Shot 2023-02-14 at 3 36 12 PM" src="https://user-images.githubusercontent.com/25653204/218856699-61bb2ba5-914e-4545-9a16-f4864e76b203.png">


This should bring up the "Add panel" dialog within the dashboard. Click "Add a new panel" there:

<img width="884" alt="Screen Shot 2023-02-14 at 3 37 12 PM" src="https://user-images.githubusercontent.com/25653204/218856987-4e40298c-5612-42e1-affb-0dfc0cdd52fe.png">

You will now see a dialog that allows you to configure all kinds of options for your first dashboard panel:



<img width="1030" alt="Screen Shot 2023-02-14 at 3 37 41 PM" src="https://user-images.githubusercontent.com/25653204/218857087-5b2dd04f-3fa4-4060-80be-fec6bb79496d.png">


The lower left section allows you to configure which queries to run and display in the graph (under the pre-selected "Query" tab).  You may have to select the section that says "Code" instead of "Builder".

 If you had multiple data sources, you could use this selector to choose a different source to query.


## Graphing a PromQL query

We want to graph the result of the following PromQL expression, which calculates the aggregated HTTP request rates for the demo service, broken up by their path and method labels:

```code
sum by(path, method) (rate(demo_api_request_duration_seconds_count[1m]))
```

In the section labeled "A" (the name for the first query for this panel, since you could add multiple queries to display in the same graph), enter the above PromQL query into the input field next to the "Metrics browser" button:



<img width="975" alt="Screen Shot 2023-02-14 at 10 16 13 PM" src="https://user-images.githubusercontent.com/25653204/218918165-68a362d9-3a6d-4d05-ae68-320cd289e26c.png">


<img width="921" alt="Screen Shot 2023-02-14 at 10 15 42 PM" src="https://user-images.githubusercontent.com/25653204/218918104-c5d6dfe8-4edd-4a4f-a8cb-e71605480081.png">


The graph now shows all HTTP request rates for the demo service, broken up by their path and method labels.


## Adjusting the legend format


By default, Grafana shows the full label set (such as {method="GET",path="/api/foo"}) for each time series in the legend under the graph. For larger query results and for time series with more labels, this can become hard to read. This is especially true when there are many labels that share a common value across all returned time series, in which case they don't even help you tell series apart.

To improve on the default legend format, Grafana allows us to specify a custom legend format string that replaces label name placeholders such as {{<labelname>}} with their respective label values for each series.

To show only the values of the path and method labels, separated by a dash, enter the legend string {{path}} - {{method}} into the "Legend" field:

<img width="989" alt="Screen Shot 2023-02-14 at 10 19 30 PM" src="https://user-images.githubusercontent.com/25653204/218918537-ebd1be97-ee9d-4a47-bf04-d27387dbe4a1.png">

The legend should now look cleaner:

<img width="995" alt="Screen Shot 2023-02-14 at 10 20 18 PM" src="https://user-images.githubusercontent.com/25653204/218918638-0b451ff5-ea8f-4ea8-a6be-70dd5d488374.png">

## Setting a unit

If someone tried to interpret the above graph, they might wonder what the unit on the Y-axis is (is it "requests per second", "requests per minute", or something else?). Since we use the rate() function to compute a per-second increase over our HTTP request counters, we know that the intended unit is "requests per second". Currently, Grafana is unaware of this and just shows bare numbers on the Y-axis.

To clarify the unit of the returned data, head to the right-hand-side panel settings menu, scroll down to the "Standard options" section, and find the "Unit" selector in there. Then, select "Throughput > requests/sec (rps)" as a unit:

<img width="548" alt="Screen Shot 2023-02-14 at 10 21 45 PM" src="https://user-images.githubusercontent.com/25653204/218918856-199c63c6-f200-4f68-afad-e8c176421749.png">

The Y-axis on the graph will now show a correct "req/s" unit:

<img width="985" alt="Screen Shot 2023-02-14 at 10 23 23 PM" src="https://user-images.githubusercontent.com/25653204/218919173-36224804-276a-4eb1-ba71-f2324d953e6a.png">


Anyone reading the graph will now have a clearer understanding of the meaning of the displayed values.

## Setting a panel title

Finally, let's give our graph panel a title so that it's even easier to understand. In the "Panel options" section in the right-hand-side menu, set the "Title" field to "Request rate":

The panel now shows the title up top:
<img width="1005" alt="Screen Shot 2023-02-14 at 10 24 44 PM" src="https://user-images.githubusercontent.com/25653204/218919388-a4086239-b08f-46ab-baa5-62e4d6b4f0cf.png">

## Saving the panel

We have now configured a PromQL query, the legend format string, the unit, and the panel title. There are many other options that Grafana allows us to set for a panel, but for most graphs, the options we specified are a good start.

Let's apply the panel configuration and save the dashboard to make sure nothing is lost. First, press the "Apply" button at the top right:


<img width="355" alt="Screen Shot 2023-02-14 at 10 25 57 PM" src="https://user-images.githubusercontent.com/25653204/218919593-d1c7b660-26a8-4561-b7d0-9e9570e4e0c4.png">

Then, save the dashboard again by clicking "Save":

<img width="682" alt="Screen Shot 2023-02-14 at 10 26 14 PM" src="https://user-images.githubusercontent.com/25653204/218919649-69ab87bc-3ec1-4d9b-8efe-d16f35613e0f.png">






