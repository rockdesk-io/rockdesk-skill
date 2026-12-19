# RockDesk plugin for Antigravity

AI-native remote control: your agent runs commands, moves files, mounts folders
and clicks through apps on your other computers, just like on a local one. Each
computer is reached by its 9-digit RockDesk ID, so one agent can hand tasks to a
Linux server, a Windows PC, a Mac and an Android device and collect the results.

## Install RockDesk first

This plugin teaches the agent to use RockDesk; the RockDesk app does the work.
Install it on this computer and on every computer the agent should operate:

- Download: https://rockdesk.io/#download (in China: https://rockdesk.cn/#download)
- Install steps: https://rockdesk.io/quickstart.html

## Install the plugin

In the Antigravity CLI:

```
agy plugin install https://github.com/rockdesk-io/rockdesk-skill/tree/main/plugins/rockdesk-antigravity
```

Then give the agent the 9-digit ID of the machine you want it to work on.

## What is in the plugin

- **The RockDesk skill** (`skills/rockd-remote-control/SKILL.md`): how to use
  RockDesk's `rds` command line: a shell with real exit codes, long jobs that
  keep running after the agent disconnects, files (copy, sync, mount),
  screenshots, mouse and keyboard, clipboard, a browser on the other machine,
  and port / serial / USB forwarding.
- **RockDesk's MCP server** (`mcp_config.json`, started with
  `npx -y rockdesk-mcp@1.0.28`): 18 tools for the same work over stdio. If
  RockDesk is not installed on this computer yet, it says so and installs it
  only after you agree.

## Who can connect

The machine being controlled decides who may connect and what they may use:
the same RockDesk account, an allow list, a password, or a person there
clicking Allow.

## What leaves your computer

When you ask the agent to work on another machine, the commands, files,
screenshots, clipboard text and mouse / keyboard input it sends go to your own
machine with that ID over an encrypted connection: directly when possible,
otherwise through a RockDesk relay server, which forwards the end-to-end
encrypted traffic and cannot read it. RockDesk keeps connection records (device
IDs, times, direct or relayed, duration; up to 90 days), not their content.
Details: https://rockdesk.io/privacy.html

## More

- RockDesk for AI agents: https://rockdesk.io/ai-agents.html
- Support: support@rockdesk.io
