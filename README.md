# Advent of Code Slack Bot

Posts updates from an AoC private leaderboard to Slack.

[Docker Hub](https://hub.docker.com/r/kryptikker/aoc-slack)

## Requirements
* Python 3.12+
* Slack bot token (`xoxb-...`) with `chat:write` scope + channel ID
  (legacy: `SLACK_WEBHOOK_URL` still works as fallback)
* your AoC session cookie
* your private leaderboard id
## Slack setup
1. Create an app at https://api.slack.com/apps → *Create New App* → *From scratch*.
2. *OAuth & Permissions* → *Bot Token Scopes* → add `chat:write`.
3. *Install to Workspace* and copy the *Bot User OAuth Token* (`xoxb-...`) → `SLACK_BOT_TOKEN`.
4. In the target channel run `/invite @<your app>`.
5. Channel ID: open channel details (click the channel name), the ID is at the bottom → `SLACK_CHANNEL_ID`.
