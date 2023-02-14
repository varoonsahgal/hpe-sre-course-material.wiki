# Lab Overview
Receiving Alertmanager notifications via Slack is a very common setup.

However, we want to use some open source software instead to avoid any licensing issues with Slack.

Lucky for us, the open-source Slack clone [Mattermost](https://mattermost.com/) has a Slack-compatible webhook API and is easy to set up as a local preview environment using Docker.

We will create an #alerts channel in Mattermost as well as a webhook integration for sending messages to that channel. This will let us send Slack-style notifications to our Mattermost channel so we can see what these notifications look like.

## Running Mattermost in Docker

The easiest way to run Mattermost is via Docker:

```bash
docker run \
  -d \
  --name mattermost-preview \
  --publish 8065:8065 \
  --add-host dockerhost:127.0.0.1 \
  mattermost/mattermost-preview:6.5.0
```

Note that in order to copy and paste while in your virtual machines you will need to use control+shift+c and control+shift+v.

Give it a few minutes for the database initialization of Mattermost to complete. Then, head to http://localhost:8065/ to see the Mattermost web interface.


## Create a local account in Mattermost

First off, create an account in your local installation with the email alertmanager@hpe.com, the username alertmanager, and the password alertmanager (these details don't matter and you can choose other values if you like).

Second, create an organization named "Demo Organization"

Confirm your Mattermost server's URL. The default of http://localhost:8065 should already be correct here.

Skip the question about how you plan on using Mattermost...as well as the question about tools

To add an incoming webhook for the #alerts channel that the Alertmanager can use to send notifications, open the main menu at the top left and select "Integrations":

<img width="1032" alt="Screen Shot 2023-02-14 at 8 47 41 AM" src="https://user-images.githubusercontent.com/25653204/218756798-343e025a-2b07-40f6-ae52-4c6beeb26f66.png">

Select the "incoming webhook" integration type:

<img width="1032" alt="Screen Shot 2023-02-14 at 8 48 52 AM" src="https://user-images.githubusercontent.com/25653204/218757116-ccf7f0a8-0c07-40a4-bd99-3d1b15673d2e.png">

Then, click "Add Incoming Webhook"

Finally, set the title of the new webhook to "Alertmanager" and set its default channel to #alerts - and click Save at the bottom:

<img width="1037" alt="Screen Shot 2023-02-14 at 8 49 44 AM" src="https://user-images.githubusercontent.com/25653204/218757316-045fc571-aa48-45b1-bb5a-9849097263e7.png">

After clicking "Save", Mattermost will show you the URL of the newly created webhook - Note down this URL, as we will use it in our Alertmanager configuration in the next step.



## Setting up the Alertmanager

Alertmanager does not come with Prometheus by default so we need to install it.

Let's download and run the Alertmanager with a configuration that sends all alerts to the #alerts channel in our Mattermost setup. We will use Alertmanager's Slack notification integration for this, as it is compatible with Mattermost's.

Run this command to download Alertmanager v0.24.0 for Linux (see [the download page](https://prometheus.io/download/#alertmanager) for other versions):

```bash
wget https://github.com/prometheus/alertmanager/releases/download/v0.24.0/alertmanager-0.24.0.linux-amd64.tar.gz
```

Then, extract the tarball.  You can run this from the Desktop folder:

```bash
tar xvfz alertmanager-0.24.0.linux-amd64.tar.gz
```

Then, change into the extracted directory:

```bash
cd alertmanager-0.24.0.linux-amd64
```

Create (or replace) the file alertmanager.yml with the following content. You will need to replace the <webhook URL> placeholder in the configuration below with the webhook URL that Mattermost gave you earlier and you should have noted down:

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
  - api_url: '<webhook URL>' # <––– REPLACE THIS!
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









