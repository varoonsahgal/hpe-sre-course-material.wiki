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

## Adding Graphs to our dashboard

To flesh out our dashboard a bit, let's add two more graphs to it that also show the error rates and request duration distribution for the demo service.

### Graphing the error rate

Add a second graph panel just like the first one, but set the PromQL query to:

```code
sum by (path, method) (rate(demo_api_request_duration_seconds_count{status=~"5.."}[1m]))
```

This calculates the 5xx error rate for each path and method combination


Now set the following panel options, similar to before:

Title: "Error rate"

Unit: "Throughput > requests/sec (rps)"

Legend format: `{{path}} - {{method}}`

## Graphing the 90th percentile request duration

Add a third graph panel and set the PromQL query to:

```code
histogram_quantile(0.9, sum by(path, method, le) (rate(demo_api_request_duration_seconds_bucket[1m])))
```

Set the following panel options:

Title: "90th percentile request duration"

Unit: "Time > seconds (s)"

Legend format: `{{path}} - {{method}}`

Note that we are setting the unit to seconds, since the underlying histogram metric that we are querying tracks request durations in seconds, so the 90th percentile will also be reported in seconds.

## Viewing the full dashboard

Apply the panel and save the dashboard again. The full dashboard should now look like this (you may have to drag around the individual panels by their title bar to sort them):

<img width="989" alt="Screen Shot 2023-02-14 at 10 44 47 PM" src="https://user-images.githubusercontent.com/25653204/218923738-c07c0daa-7b30-4448-a33f-ed73d5a9f8f8.png">


Note how the dashboard is showing data for the last 6 hours, which is configured in the time range selector at the top right. Zoom in a bit by setting it to "Last 1 hours":

<img width="533" alt="Screen Shot 2023-02-14 at 10 45 56 PM" src="https://user-images.githubusercontent.com/25653204/218923918-d81e88d6-9e12-4de9-84b6-cdee3f9d3b13.png">


You can now see more detail about the latest hour:

<img width="996" alt="Screen Shot 2023-02-14 at 10 46 37 PM" src="https://user-images.githubusercontent.com/25653204/218924004-45f1aaaa-a87e-4124-a5ec-6d035fcf3d78.png">

Play around with the time range settings and explore the data a bit. You can also zoom into a specific range of time by clicking and dragging the mouse over a time range in one of the graphs.

## Adding a Gauge Panel

Sometimes you may want to visualize the current value of a time series as a speedometer-style gauge. This allows focusing on the current state of a metric, as well as giving you a clearer idea of where the current value lies within the range of possible values (often a gauge will have a natural minimum and maximum value). Grafana has a "Gauge" visualization type for this purpose.

Let's look at how we can show the demo service's average CPU usage in a gauge panel, as a value between 0% and 100%.

## Creating the gauge panel

Add a new panel as you did previously. Then, click on the visualization type picker at the top of the right-hand-side menu:

<img width="584" alt="Screen Shot 2023-02-14 at 10 53 12 PM" src="https://user-images.githubusercontent.com/25653204/218924904-58454128-e185-4d00-9cde-375e823b6705.png">

In the visualization type selector, choose "Gauge":

<img width="601" alt="Screen Shot 2023-02-14 at 10 53 41 PM" src="https://user-images.githubusercontent.com/25653204/218925000-552a3358-336c-419f-8670-1584d9848c5d.png">

## Setting a PromQL query
Now set the PromQL query to the following expression:

```code
sum(rate(demo_cpu_usage_seconds_total{mode!="idle"}[5m]) * 100) / 3 / 4
```

In this example, we aggregate over all the non-idle CPU usage percentages from the three demo instances, and then scale the value down to a maximum of 100% by dividing the result by the three demo service instances (/ 3) as well as the four CPU cores (/ 4) that each instance has.

Grafana will now show the current average CPU usage percentage in a gauge panel:


<img width="989" alt="Screen Shot 2023-02-14 at 10 55 09 PM" src="https://user-images.githubusercontent.com/25653204/218925199-261fc563-6960-43e9-affc-1e3d8b52b1af.png">


## Configuring the gauge settings

Let's change a couple of settings to improve on the gauge's default display mode.

By default, Grafana will query values for the above PromQL expression over a range of time (corresponding to the dashboard's overall display time range) and then only show the latest non-null value within that range in the gauge panel. While this final aggregation step is configurable (e.g. choosing the average, min, or max value), running a range query is wasteful if we really only care about the very latest value.

To only query the latest value from Prometheus, enable the "Instant" toggle in the "Query" pane:

<img width="993" alt="Screen Shot 2023-02-14 at 11 01 20 PM" src="https://user-images.githubusercontent.com/25653204/218926055-1184af94-8dab-4da4-91d4-6bd0909ebdb7.png">


Our PromQL expression returns a value between 0 and 100 that should be interpreted as a percentage. To make Grafana show the correct unit, set the "Unit" field to "Misc > Percent (0-100)":

<img width="591" alt="Screen Shot 2023-02-14 at 11 41 01 PM" src="https://user-images.githubusercontent.com/25653204/218932539-37f4634a-2d8a-425c-9774-fc66f5e498f4.png">

To scale the display of the current CPU usage value properly, we can also tell Grafana what the possible range of our values is (in our case, this is between 0 and 100). Set the "Min" and "Max" fields under the "Standard options" section on the right-hand side to 0 and 100, respectively:


<img width="592" alt="Screen Shot 2023-02-14 at 11 41 36 PM" src="https://user-images.githubusercontent.com/25653204/218932631-b14be8fd-7b95-4493-82c0-a501e112a3ec.png">

Finally, set the title of the panel to "Average CPU Usage". The panel should now look like this:

<img width="892" alt="Screen Shot 2023-02-14 at 11 43 48 PM" src="https://user-images.githubusercontent.com/25653204/218933057-48af8f68-4ca8-45a1-8b29-e39255394221.png">


Apply the panel again and save the dashboard to persist your changes.


## Showing Data in a Table

Sometimes you may want to show the latest value for multiple time series in a table. For example, we could be interested in seeing the top three current request rates, broken up by path, method, and status code. Let's see how we can achieve this in Grafana.

## Creating a table panel
Add a new panel as you did previously. Then, click on the visualization type picker at the top of the right-hand-side menu:

<img width="655" alt="Screen Shot 2023-02-14 at 11 49 16 PM" src="https://user-images.githubusercontent.com/25653204/218934023-ab56152c-5d08-4cb0-932f-84c3b3a13ea0.png">

In the visualization type selector, choose "Table":

<img width="618" alt="Screen Shot 2023-02-14 at 11 50 46 PM" src="https://user-images.githubusercontent.com/25653204/218934297-237d4b07-26e8-4baa-9fff-1f17259d55d4.png">

## Setting a PromQL query

Now set the PromQL query to the following expression:

```code
topk(3, sum by (path, method, status) (rate(demo_api_request_duration_seconds_count[5m])))
```

This selects the top three request rates as described above.

You will get a table that doesn't quite do what we want yet: it shows a range of data for a single series at a time, with a dropdown selector at the bottom that allows you to choose which of the time series to display


## Configuring the table view
What we would like to display instead is a table that shows the latest value for each of the returned time series, all in one view. We will need to configure a few more table options to achieve this.

First, tell Prometheus to only query the latest value for each of the output series by turning on the "Instant" toggle in the "Query" pane:

<img width="927" alt="Screen Shot 2023-02-14 at 11 55 40 PM" src="https://user-images.githubusercontent.com/25653204/218935347-486b51b3-46c9-47b0-9e36-cced1f750372.png">

Then, set the "Format" field for the query to "Table":

<img width="924" alt="Screen Shot 2023-02-14 at 11 56 46 PM" src="https://user-images.githubusercontent.com/25653204/218935559-28968c48-86ad-4c20-bf32-955fdcced958.png">

Now head to the "Transform" tab (next to the "Query" tab). The options under this tab allow you to apply various kinds of transformations to the returned query data before it is displayed in the table. In our case, we want to remove the "Time" column, since we know it always shows the latest timestamp. For this, pick the "Organize fields" transformation option:

<img width="930" alt="Screen Shot 2023-02-14 at 11 57 46 PM" src="https://user-images.githubusercontent.com/25653204/218935722-77856165-47e7-495e-91d4-4a311e224940.png">

Click the eye icon next to the "Time" column to hide that column:

<img width="938" alt="Screen Shot 2023-02-14 at 11 58 39 PM" src="https://user-images.githubusercontent.com/25653204/218935889-321567a1-b58c-403b-905c-108bec5c6eb0.png">

Finally, set the title of the panel to "Top 3 request rates". The table will now show a clean view of the top three request rates:

<img width="935" alt="Screen Shot 2023-02-14 at 11 59 55 PM" src="https://user-images.githubusercontent.com/25653204/218936078-9ddfa617-3b9d-49df-a0ae-f53507cf20f8.png">

Apply the panel again and save the dashboard to persist your changes.

## Organizing Panels in Rows

The whole dashboard now looks like this (after dragging panels into the order shown below):

<img width="937" alt="Screen Shot 2023-02-15 at 12 03 17 AM" src="https://user-images.githubusercontent.com/25653204/218936656-4b003490-40d0-4f63-a490-80a200606b7c.png">


As you can see, it contains four panels that show metrics related to HTTP request handling, as well as one separate gauge panel showing CPU utilization. When panels in a dashboard fall into different thematic areas, it can make sense to organize them into separate panel groups, called rows. As an example, let's organize our panels into two rows: one for request handling metrics and one for resource utilization (currently only CPU usage).

Add a new panel and select "Row" as the panel type:

<img width="889" alt="Screen Shot 2023-02-15 at 12 03 52 AM" src="https://user-images.githubusercontent.com/25653204/218936725-93440992-405f-4c79-a149-5de2e5ea2830.png">

A new row with a default title of "Row title" will now appear at the top of the dashboard, with all five panels grouped under it by default:


Hover over the row and click the cog icon to open the row settings:

<img width="310" alt="Screen Shot 2023-02-15 at 12 04 27 AM" src="https://user-images.githubusercontent.com/25653204/218936815-dfd0d389-7f4a-4bc7-851e-1a2c2b34f382.png">

In the resulting dialog, name the row "HTTP Stats" and click "Update":


<img width="791" alt="Screen Shot 2023-02-15 at 12 05 15 AM" src="https://user-images.githubusercontent.com/25653204/218936924-5eaf12d0-8c2f-435b-884c-197fe9b4c259.png">


Now, insert a second row in the same way and name it "CPU Stats":


<img width="947" alt="Screen Shot 2023-02-15 at 12 05 46 AM" src="https://user-images.githubusercontent.com/25653204/218937026-ca3317ed-91ef-44a2-ac28-e40a89f7cf45.png">


To categorize the CPU gauge correctly, drag the "Average CPU Usage" gauge panel by its title bar and drop it into the "CPU Stats" row. Then, click the title of the "CPU Stats" row to collapse that row and make it draggeable.

Then, drag the "CPU Stats" row by its right-hand-side drag handle underneath the "HTTP Stats" row and click its title again to reopen the row. The final dashboard should look like this:

<img width="941" alt="Screen Shot 2023-02-15 at 12 06 39 AM" src="https://user-images.githubusercontent.com/25653204/218937191-444c9604-a8a2-40e6-ac63-7c229ea465a1.png">


You now know how to group panels into rows to create more organized dashboards.








