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

You should then see the Grafana start page:







