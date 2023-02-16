# Overview

You should already have Grafana running at http://localhost:3000/

In this lab we will see how to connect Grafana for dashboarding to Prometheus using what's known as a data source.

## Add a data source

To query and visualize data from a Prometheus-compatible backend in a Grafana dashboard, we will first need to configure a Prometheus data source in Grafana.

To do this, click on "Add your first data source" on the main Grafana page:

<img width="1096" alt="Screen Shot 2023-02-16 at 9 25 22 AM" src="https://user-images.githubusercontent.com/25653204/219391445-04ea5e92-a764-4aae-aee7-e7b0d6c07868.png">



From the list of possible data source types, choose "Prometheus" (note that you can connect many data sources to Grafana as it's really the dashboarding/view layer):

<img width="1089" alt="Screen Shot 2023-02-16 at 9 25 49 AM" src="https://user-images.githubusercontent.com/25653204/219391563-99dbd82a-4007-4452-8bde-8020efee22f9.png">



In the resulting settings dialog, set the "Name" field to "HPE Demo Prometheus" and the URL field to http://localhost:9090/ . This points the data source at the public PromLabs demo Prometheus server that contains some data we can work with.

You can keep all other fields with their default values



Take a minute to explore the other options (cookies, authentication, TLS, headers, etc.) that you can set for a data source. In this case, it's fine to keep them all at their default values.

Press "Save & test":

<img width="647" alt="Screen Shot 2023-02-16 at 9 26 18 AM" src="https://user-images.githubusercontent.com/25653204/219391683-ab6ab4ae-fa5e-4e35-a8db-a6af3840932a.png">

You should see a confirmation message stating that the data source is working:

<img width="1052" alt="Screen Shot 2023-02-16 at 9 27 10 AM" src="https://user-images.githubusercontent.com/25653204/219391914-a0712dbb-4bdb-41c3-9dcc-b4386a736828.png">



Congrats! Now we are ready to build our first dashboard using the Prometheus data source.



