# Overview

You should already have Grafana running at http://localhost:3000/

In this lab we will see how to connect Grafana for dashboarding to Prometheus using what's known as a data source.

## Add a data source

To query and visualize data from a Prometheus-compatible backend in a Grafana dashboard, we will first need to configure a Prometheus data source in Grafana.

To do this, click on "Add your first data source" on the main Grafana page:

<img width="975" alt="Screen Shot 2023-02-12 at 12 00 28 PM" src="https://user-images.githubusercontent.com/25653204/218325328-28409dc9-4b6f-4eee-9d26-615e07e65ffc.png">


From the list of possible data source types, choose "Prometheus" (note that you can connect many data sources to Grafana as it's really the dashboarding/view layer):

<img width="972" alt="Screen Shot 2023-02-12 at 12 00 04 PM" src="https://user-images.githubusercontent.com/25653204/218325314-62118a56-944b-4b26-b38d-ef8e597dd5ae.png">


In the resulting settings dialog, set the "Name" field to "HPE Demo Prometheus" and the URL field to . This points the data source at the public PromLabs demo Prometheus server that contains some data we can work with.

You can keep all other fields with their default values



Take a minute to explore the other options (cookies, authentication, TLS, headers, etc.) that you can set for a data source. In this case, it's fine to keep them all at their default values.

Press "Save & test":

<img width="670" alt="Screen Shot 2023-02-12 at 12 08 35 PM" src="https://user-images.githubusercontent.com/25653204/218325735-73ae2d55-f950-43c9-88f7-e972dbc4fa04.png">

You should see a confirmation message stating that the data source is working:

<img width="970" alt="Screen Shot 2023-02-12 at 12 08 56 PM" src="https://user-images.githubusercontent.com/25653204/218325753-e69da11c-a85f-4449-9049-4743e25b84a1.png">


Congrats! Now we are ready to build our first dashboard using the Prometheus data source.



