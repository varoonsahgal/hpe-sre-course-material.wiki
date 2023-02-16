# Note: this lab is not necessary as we have Grafana already running on the virtual machines for you

In this training, we will use [Docker](https://www.docker.com/) to run Grafana, as this keeps the setup process simple and interoperable.

 Download and run Grafana 8.3.4 using Docker:

```code
docker run \
  -d \
  -p 3000:3000 \
  -v var-lib-grafana:/var/lib/grafana \
  grafana/grafana:8.3.4
```

Here's a brief summary of the Docker command-line options used above:

-d detaches the container from the terminal and runs it in the background. You can see the container running by executing docker ls.
-p 3000:3000 exposes port 3000 on the host machine and routes it to port 3000 (the Grafana web application) inside the container.
-v var-lib-grafana:/var/lib/grafana creates a Docker filesystem volume and mounts it into the container.
The filesystem volume is used by Grafana to store a database containing configurations of data sources, dashboards, users, teams, organizations, and other metadata. This volume is named var-lib-grafana and is persisted between multiple restarts of the Grafana container.


You should now be able to reach Grafana on http://localhost:3000/, which should show a login page:

Grafana login page screenshot

To log in, you can use the default administrator credentials:

User: admin
Password: admin
Grafana will then show you a prompt to set a new password:

Grafana new password prompt

You may either set a new password at this point or simply press "Skip" to keep the default credentials for now.

You should then see the Grafana start page.


## Creating a Prometheus Data Source

To query and visualize data from a Prometheus-compatible backend in a Grafana dashboard, we will first need to configure a Prometheus data source in Grafana.

To do this, click on "Add your first data source" on the main Grafana page:


Create first data source screenshot

From the list of possible data source types, choose "Prometheus":

Create Prometheus data source screenshot

In the resulting settings dialog, set the "Name" field to "PromLabs Demo Prometheus" and the URL field to https://demo.promlabs.com/. This points the data source at the public PromLabs demo Prometheus server that contains some data we can work with.

You can keep all other fields at their default values:

Configure Prometheus data source screenshot

NOTE: The setting "Access: Server" tells Grafana to proxy PromQL queries through the Grafana backend to the Prometheus server. If you would like your browser to directly speak to a Prometheus server, you can change this setting to "Browser". However, unless you have a specific reason to do so (like the Grafana backend not being able to reach your Prometheus server), we recommend keeping the default value here to avoid problems. The "Browser" access mode has also recently been deprecated in Grafana and may be removed in the future.

Take a minute to explore the other options (cookies, authentication, TLS, headers, etc.) that you can set for a data source. In this case, it's fine to keep them all at their default values.

Press "Save & test":

Save Prometheus data source screenshot

You should see a confirmation message stating that the data source is working:

Prometheus data source test result screenshot

We are now ready to build our first dashboard using the Prometheus data source.








