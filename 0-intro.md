---
title: Intro
sidebar_position: 0
---

- [Features at a Glance](#features-at-a-glance)
- [Glossary](#glossary)
- [Installation](#installation)

> **Cronicle** is a multi-server task scheduler and runner, with a web based front-end UI. It handles both scheduled, repeating and on-demand jobs, targeting any number of worker servers, with real-time stats and live log viewer. It's basically a fancy [Cron][0] replacement written in [Node.js][1]. You can give it simple shell commands, or write Plugins in virtually any language.
>
> _Source: https://github.com/jhuckaby/Cronicle/blob/master/README.md#overview_

## Features at a Glance

- Single or multi-server setup.
- Automated failover to backup servers.
- Auto-discovery of nearby servers.
- Real-time job status with live log viewer.
- Plugins can be written in any language.
- Schedule events in multiple timezones.
- Optionally queue up long-running events.
- Track CPU and memory usage for each job.
- Historical stats with performance graphs.
- Simple JSON messaging system for Plugins.
- Web hooks for external notification systems.
- Simple REST API for scheduling and running events.
- API Keys for authenticating remote apps.

## Glossary

A quick introduction to some common terms used in Cronicle and this documentation:

| Term               | Description                                                                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **Primary Server** | The primary server which keeps time and runs the scheduler, assigning jobs to other servers, and/or itself.                                 |
| **Backup Server**  | A worker server which will automatically become primary and take over duties if the current primary dies.                                   |
| **Worker Server**  | A server which sits idle until it is assigned jobs by the primary server.                                                                   |
| **Server Group**   | A named group of servers which can be targeted by events, and tagged as "primary eligible", or "worker only".                               |
| **API Key**        | A special key that can be used by external apps to send API requests into Cronicle. Remotely trigger jobs, etc.                             |
| **User**           | A human user account, which has a username and a password. Passwords are salted and hashed with bcrypt.                                     |
| **Plugin**         | Any executable script in any language, which runs a job and reads/writes JSON to communicate with Cronicle.                                 |
| **Schedule**       | The list of events, which are scheduled to run at particular times, on particular servers.                                                  |
| **Category**       | Events can be assigned to categories which define defaults and optionally a color highlight in the UI.                                      |
| **Event**          | An entry in the schedule, which may run once or many times at any interval. Each event points to a Plugin, and a server or group to run it. |
| **Job**            | A running instance of an event. If an event is set to run hourly, then a new job will be created every hour.                                |

## Installation

Please note that Cronicle currently only works on POSIX-compliant operating systems, which basically means Unix/Linux and OS X. You'll also need to have [Node.js LTS][2] pre-installed on your server. Please note that we **only support the Active LTS versions of Node.js**. Cronicle may not work on the "current" release channel. See [Node.js Releases][3] for details.

Once you have Node.js LTS installed, type this as root:

```sh
curl -s https://raw.githubusercontent.com/jhuckaby/Cronicle/master/bin/install.js | node
```

This will install the latest stable release of Cronicle and all of its [dependencies][5] under: `/opt/cronicle/`

If you'd rather install it manually (or something went wrong with the auto-installer), here are the raw commands:

```sh
mkdir -p /opt/cronicle
cd /opt/cronicle
curl -L https://github.com/jhuckaby/Cronicle/archive/v1.0.0.tar.gz | tar zxvf - --strip-components 1
npm install
node bin/build.js dist
```

Replace `v1.0.0` with the desired Cronicle version from the [release list][4], or `master` for the head revision (unstable).

[0]: https://en.wikipedia.org/wiki/Cron
[1]: https://nodejs.org/
[2]: https://nodejs.org/en/download/
[3]: https://nodejs.org/en/about/releases/
[4]: https://github.com/jhuckaby/Cronicle/releases
[5]: /docs/colophon
