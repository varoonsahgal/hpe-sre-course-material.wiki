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









