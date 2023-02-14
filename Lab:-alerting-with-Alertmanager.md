# Lab Overview
Receiving Alertmanager notifications via Slack is a very common setup.

However, we want to use some open source software instead to avoid any licensing issues with Slack.

Lucky for us, the open-source Slack clone [Mattermost](https://mattermost.com/) has a Slack-compatible webhook API and is easy to set up as a local preview environment using Docker.

We will create an #alerts channel in Mattermost as well as a webhook integration for sending messages to that channel. This will let us send Slack-style notifications to our Mattermost channel so we can see what these notifications look like.

## Running Mattermost in Docker

```docker
docker run \
  -d \
  --name mattermost-preview \
  --publish 8065:8065 \
  --add-host dockerhost:127.0.0.1 \
  mattermost/mattermost-preview:6.5.0
```