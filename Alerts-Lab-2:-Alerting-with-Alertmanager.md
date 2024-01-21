# Lab Overview

Our Prometheus server is now evaluating and showing firing alerts based on the alerting rules we configured, but we are not getting any notifications for alerts yet. To send alert notifications, we will need to set up an Alertmanager and tell Prometheus to forward its alerts to it. 

The Alertmanager will then allow us to route, group, throttle, and otherwise process the incoming stream of raw alerts into sensible notifications that you can consume as an operator.


Receiving Alertmanager notifications via Slack is a very common setup.

However, we want to use some open source software instead to avoid any licensing issues with Slack.

Lucky for us, the open-source Slack clone [Mattermost](https://mattermost.com/) has a Slack-compatible webhook API and is easy to set up as a local preview environment using Docker.

We will create an #alerts channel in Mattermost as well as a webhook integration for sending messages to that channel. This will let us send Slack-style notifications to our Mattermost channel so we can see what these notifications look like.

## Running Mattermost in Docker

The easiest way to run Mattermost is via Docker:

```bash
docker run \
  -d \
  --name mattermost-container \
  --publish 8065:8065 \
  --add-host dockerhost:127.0.0.1 \
  mattermost/mattermost-preview:6.5.0
```


It will take a couple of minutes for the database initialization of Mattermost to complete. Then, go to http://localhost:8065/ to see the Mattermost web interface.


## Create a local account in Mattermost

1. Create an account in your local installation with the email alerts@walmart.com. For username and password, just go ahead and put in your name for both - these details don't matter and you can choose other values if you like.

<img width="549" alt="Screenshot 2024-01-20 at 10 08 25 PM" src="https://github.com/varoonsahgal/hpe-sre-course-material/assets/25653204/c91598e3-1c98-4005-bec2-7f15a1dbdb90">



2. For organization, just put in "Test Org":

<img width="1033" alt="Screenshot 2024-01-20 at 10 09 46 PM" src="https://github.com/varoonsahgal/hpe-sre-course-material/assets/25653204/66872f14-0445-429a-bfcf-4b8c1765457e">



3. Confirm your Mattermost server's URL. The default of http://localhost:8065 should already be correct here.

4. Skip the question about how you plan on using Mattermost and the question about tools.

5. Let's go ahead and create a channel in Mattermost just like we would in Slack. Go ahead and name the channel #walmart-alerts 

<img width="1166" alt="Screenshot 2024-01-21 at 10 24 53 AM" src="https://github.com/varoonsahgal/hpe-sre-course-material/assets/25653204/beed758e-db3f-46b7-b09b-4f74f3ff013f">


6. Click Finish Setup on the next page:

<img width="706" alt="Screenshot 2024-01-21 at 10 27 44 AM" src="https://github.com/varoonsahgal/hpe-sre-course-material/assets/25653204/2a2ead69-c338-4d7a-b48f-dab5e569821a">


7. We want to connect Prometheus Alertmanager to Mattermost such that our alerts can send out notifications.  For that, we will need what's called an _incoming webhook_ in Mattermost.  

To add an incoming webhook for the #walmart-alerts channel that the Alertmanager can use to send notifications, open the main menu at the top left and select "Integrations":

<img width="834" alt="Screenshot 2024-01-21 at 10 31 05 AM" src="https://github.com/varoonsahgal/hpe-sre-course-material/assets/25653204/ac2806a9-711c-4fbb-a3ac-33f9c3fab535">


Select "incoming webhook":

<img width="346" alt="Screenshot 2024-01-21 at 10 35 21 AM" src="https://github.com/varoonsahgal/hpe-sre-course-material/assets/25653204/0a5aafab-b3db-4128-9651-f8cc718d9307">


Click on "Add Incoming Webhook"

Next, for the title of the new webhook to "Prometheus Alertmanager" and set the channel to #walmart-alerts - and click Save at the bottom:

<img width="1007" alt="Screenshot 2024-01-21 at 10 40 53 AM" src="https://github.com/varoonsahgal/hpe-sre-course-material/assets/25653204/06e34111-5bb2-4038-99d9-c3c66b836ef3">


Next, Mattermost will give you the URL of the newly created webhook - copy this URL somewhere locally because you will need it to setup  Alertmanager in the next step.



## Alertmanager download and configuration

Alertmanager does not come with Prometheus by default so we need to download and install it locally.

Alertmanager has a Slack integration that is also compatible with the Mattermost client and we will use that to send out alerts.


You can go to the [the download page](https://prometheus.io/download/#alertmanager), and then under the `alertmanager` section right click on the link that is appropriate for your operating system.  Macbook users should go to the darwin section and Windows users should go to the windows section.

You can click on the link to download the file or use the `wget` utility if you have it to download as well.


Extract the tarball by click on the tar file.  Then, change into the new directory:

```bash
cd alertmanager-0.26.0.darwin-amd64
```

Replace the alertmanager.yml file with the contents below.

 You will need to replace the <webhook URL> placeholder in the configuration below with the webhook URL that Mattermost gave you earlier and you should have noted down:

```yml
route:
  group_by: ['alertname', 'job']

  group_wait: 30s
  group_interval: 5m
  repeat_interval: 3h

  receiver: slack

receivers:
- name: slack
  slack_configs:
  - api_url: '<webhook URL>' # <––– replace this with the WEBHOOK url you got earlier
    channel: '#alerts'
    # Also send notifications for resolved alerts.
    send_resolved: true
    # A message title that shows a summary of the alerts.
    title: |-
      [{{ .Status | toUpper }}{{ if eq .Status "firing" }}:{{ .Alerts.Firing | len }}{{ end }}] {{ .CommonLabels.alertname }} for {{ .CommonLabels.job }}
      {{- if gt (len .CommonLabels) (len .GroupLabels) -}}
        {{" "}}(
        {{- with .CommonLabels.Remove .GroupLabels.Names }}
          {{- range $index, $label := .SortedPairs -}}
            {{ if $index }}, {{ end }}
            {{- $label.Name }}="{{ $label.Value -}}"
          {{- end }}
        {{- end -}}
        )
      {{- end }}
    # The message body that shows full label and annotation details for all alerts.
    text: >-
      {{ with index .Alerts 0 -}}
        :chart_with_upwards_trend: *<{{ .GeneratorURL }}|Graph>*
      {{ end }}

      *Alert details*:

      {{ range .Alerts -}}
        *Alert:* {{ .Annotations.title }}{{ if .Labels.severity }} - `{{ .Labels.severity }}`{{ end }}
      *Description:* {{ .Annotations.description }}
      *Details:*
        {{ range .Labels.SortedPairs }} • *{{ .Name }}:* `{{ .Value }}`
        {{ end }}
      {{ end }}

# Inhibit notifications for individual down instances
# when all instances are down for the same job.
inhibit_rules:
- source_matchers:
  - alertname="DemoServiceAllInstancesDown"
  target_matchers:
  - alertname="DemoServiceInstanceDown"
  equal:
  - job
```

The configuration uses heavy templating in the title and text fields of the Slack / Mattermost notification to show a summary of the received alerts in the title, as well as the full label and annotation details, along with a URL pointing back to the generating Prometheus server, in the message body. 

It also sets up an inhibit rule to not send notifications for the DemoServiceInstanceDown alert when the DemoServiceAllInstancesDown alert is simultaneously firing for the same job.


Go ahead and run the Alertmanager:

```bash
./alertmanager
```

The Alertmanager should start up and output some logs...

By default, the Alertmanager will load its configuration file from the file alertmanager.yml in the current directory. If you need to override this, you can use the command-line flag --config.file=<filename>. It will also store its notification log and the currently configured silences in a data/ subdirectory. You can override this using the --storage.path flag.

The Alertmanager listens on port 9093 by default (this can be adjusted using the --web.listen-address flag). Head to http://localhost:9093/ to view its web-based user interface.


## Pointing Prometheus to Alertmanager

Next, we need to tell Prometheus where to find our Alertmanager, so it can send firing alerts to it.

Add the following to the scrape_configs section in your prometheus.yml Prometheus configuration file (which should live at /etc/prometheus/prometheus.yml):

```yaml
alerting:
  alertmanagers:
  - static_configs:
    - targets: ['localhost:9093']
```

Since we have edited the config file we need to restart the Prometheus server -  Reload the Prometheus configuration by sending a HUP signal to the Prometheus process:

```bash
killall -HUP prometheus
```

Head to your Prometheus server's status page at http://localhost:9090/status and verify that the "Alertmanagers" heading lists the configured Alertmanager endpoint.



## Viewing Alerts in Alertmanager


The Alertmanager's web UI is a great place to see all the alerts that are currently firing in the Prometheus servers connected to that particular Alertmanager. Head to http://localhost:9093/ to see all firing alerts that it has currently received from Prometheus. It should look something like this (depending on which alerts are currently firing):


<img width="1035" alt="Screen Shot 2023-02-14 at 12 47 02 PM" src="https://user-images.githubusercontent.com/25653204/218816882-90420b25-a7e9-4c6c-b09b-47f97816e06a.png">


The input field in the "Filter" tab lets you enter PromQL-style label matchers to only display alerts with specific label values. For example, you could enter alertname="DemoServiceHighErrorRate" to only show alerts with the name DemoServiceHighErrorRate:

<img width="1066" alt="Screen Shot 2023-02-14 at 12 50 50 PM" src="https://user-images.githubusercontent.com/25653204/218817728-53ee91a5-ef2c-4be8-b679-3cc48a245734.png">


The "Group" tab allows you to configure how to group the displayed alerts. By default, alerts are grouped by their group_by labels of the route they belong to. Using the "Enable custom grouping" checkbox, you can specify a manual list of label names to group the alerts by.

You can also filter which receivers to show alerts for, as well as whether to also include silenced or inhibited alerts in the display.

On an individual alert, you can click on the "Info" field to show the full annotation details:


<img width="1103" alt="Screen Shot 2023-02-14 at 12 56 27 PM" src="https://user-images.githubusercontent.com/25653204/218818861-01bbe288-7dcd-4dbc-bdae-d1ce7dbd7734.png">

You can also click on the "Source" link to show the underlying alerting PromQL expression in the Prometheus server that generated the alert:


<img width="1056" alt="Screen Shot 2023-02-14 at 12 57 12 PM" src="https://user-images.githubusercontent.com/25653204/218819022-f3d3d103-b4b8-4a7d-9951-68ce19479ead.png">


During an outage, inspecting the original alerting rule expression like this is often a good starting point for further debugging. You could then proceed to refine the alerting expression into something that helps you pinpoint the problem better (e.g. by changing aggregation levels or removing filters).


## Viewing Notifications in Mattermost

By now, some alert notifications for the DemoServiceHighErrorRate and DemoServiceHighLatency alerts should have arrived in the #alerts channel on Mattermost (or Slack) as well:

<img width="1086" alt="Screen Shot 2023-02-14 at 1 00 15 PM" src="https://user-images.githubusercontent.com/25653204/218819658-f0311a07-852d-4151-bfbf-fb249a1cc8ab.png">




You can see how the templated title and body texts include a lot of the label and annotation data, as well as a link back to the alert-generating Prometheus server. Notifications for firing alerts are shown in red, while resolved ones are shown with a green color.

In the notification example above, you can see that the demo service is currently experiencing a high error rate of 0.5% for GET requests on the /api/foo path and even higher error rates for two other path and method combinations. As a next step, you would likely consult your service's request logs, traces, or similar signal type to determine the exact nature of the problem.


## Setting Silences


Sometimes you already know that you don't want to receive any more alerts of a particular kind for a given period of time. This could be because you are performing planned maintenance for a system or service, or because you are already aware of an ongoing incident and getting more alerts for it would be distracting. The Alertmanager web UI lets you create a temporary silence for this kind of situation. Silences mute a set of alerts based on a set of label matchers and a start and end time. After the end time is reached, the Alertmanager automatically expires the silence, which avoids accidentally muting alerts forever.

Let's imagine that we are aware of high error rates in our demo service and are already looking into the problem. To avoid receiving further notifications for this issue while we are fixing things, let's create a one-hour silence for the DemoServiceHighErrorRate alert.

Head to http://localhost:9093/#/silences and click on "New Silence":

<img width="1048" alt="Screen Shot 2023-02-14 at 1 06 03 PM" src="https://user-images.githubusercontent.com/25653204/218820852-06c0c256-cabb-4c35-a401-635932222720.png">


First we need to configure when our silence should start and when it should expire. By default, the "Start" field will contain the current time, and the "End" field will show a time in the future that changes depending on the "Duration" field (2h by default). Change the "Duration" field to 1h for a one-hour silence and note how the "End" field automatically updates as well:

<img width="1083" alt="Screen Shot 2023-02-14 at 1 07 30 PM" src="https://user-images.githubusercontent.com/25653204/218821143-8f9a2e15-24e2-4114-8736-50bc397cc3de.png">


Next, we need to provide a list of label matchers to tell Alertmanager which alerts to silence. We need to be careful here to avoid silencing unrelated alerts! To be safe, let's create a matcher both for the name of the alert (alertname="DemoServiceHighErrorRate" label) as well as the job name (job="demo"):

<img width="1093" alt="Screen Shot 2023-02-14 at 1 10 59 PM" src="https://user-images.githubusercontent.com/25653204/218821803-83ea77dd-0b92-4d5b-9920-65e776e43fe5.png">

You can enter anything you like in the "Creator" and "Comment" fields. These fields remind yourself or tell a colleague who created the silence and why.


Click on "Preview Alerts" to see a list of currently firing alerts known to the Alertmanager that would be muted by this silence. 

Previewing the to-be-silenced alerts can help reassure you that your label matchers are both sufficient and specific enough to silence the intended alerts, but not unrelated ones.

Finally, click on "Create" to create the silence. You can now also confirm that you won't get any further notifications in Mattermost for the DemoServiceHighErrorRate alerts for one hour.











