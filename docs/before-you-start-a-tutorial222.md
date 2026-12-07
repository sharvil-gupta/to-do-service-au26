---
# markdownlint-disable
# vale off
layout: default
nav_order: 2
description: Run the To-Do Service API locally and verify it with your first GET request.
topic_type: tutorial
tags:
    - introduction
categories:
    - tutorial
ai_relevance: high
importance: 9
prerequisites: []
related_pages:
    - /tutorials/add-a-new-task
    - /tutorials/enroll-a-new-user
examples: []
api_endpoints:
    - GET /users
version: "v1.0"
last_updated: "2026-12-06"
# vale on
# markdownlint-enable
---

# Before you start a tutorial

Run the To-Do Service API on your computer and send a request to list
users. When the API returns a list of users, you're ready to enroll a
user or add a task.

Allow about 20 minutes for setup.

## Prerequisites

- A [GitHub account](https://github.com/) and a computer running Windows,
  macOS, or Linux.
- [Git](https://git-scm.com/downloads) and a current or long-term support
  release of [Node.js](https://nodejs.org/en/download/), including npm.
- The [Postman desktop app](https://www.postman.com/downloads/) if you plan
  to send requests from Postman. You can also use curl for the setup check.

The start command uses `npx` to run JSON Server version `0.17.4`.

## 1. Get the tutorial files

On GitHub, fork the [To-Do Service repository](https://github.com/UWC2-APIDOC/to-do-service-au26).
If you already have a fork, sync it on GitHub and update your local copy
before creating a tutorial branch.

To clone a new fork, replace `YOUR-GITHUB-USERNAME` with your GitHub
username and run the following commands in a terminal.

```shell
git clone https://github.com/YOUR-GITHUB-USERNAME/to-do-service-au26.git
cd to-do-service-au26
```

If you've already cloned your fork, open that directory in your terminal.
From the repository root, create a branch for tutorial work.

```shell
git switch -c tutorial-test
```

## 2. Start the local API

From the repository root, run the following commands.

```shell
cd api
npx --yes json-server@0.17.4 --watch to-do-db-source.json --port 3000
```

The first run may take a moment while npm downloads JSON Server.
The server runs at `http://localhost:3000` and reads the sample data
from `api/to-do-db-source.json`. Keep this terminal open while you
send requests.

## 3. Send your first request

In a second terminal, run the following command. In Windows PowerShell,
use `curl.exe` if `curl` resolves to a PowerShell alias.

```shell
curl -i http://localhost:3000/users
```

If you're using Postman Desktop, select **GET**, enter
`http://localhost:3000/users`, and select **Send**.

The API returns **200 OK** and a JSON array of users. A user record
looks like this example.

```json
[
  {
    "lastName": "Smith",
    "firstName": "Ferdinand",
    "email": "f.smith@example.com",
    "id": 1
  }
]
```

## Troubleshoot setup

| Symptom | What to check |
| --- | --- |
| The terminal can't find `npx`. | Install Node.js with npm, reopen the terminal, and run `node --version` and `npm --version`. |
| JSON Server can't find the database file. | Run the start command from the repository's `api` directory and check that it contains `to-do-db-source.json`. |
| Port `3000` is already in use. | Stop the process using port `3000`, then restart JSON Server. |
| The request can't connect. | Check that the server terminal is still running and that the URL uses `http` and port `3000`. |
| The request returns `404 Not Found`. | Check that the path is `/users` and that the server is using `to-do-db-source.json`. |

## Choose a tutorial

Keep the local API running and continue with
[Enroll a new user](tutorials/enroll-a-new-user.md) or
[Add a new task](tutorials/add-a-new-task.md). See the
[Tutorials index](tutorials.md) for both walkthroughs. When you're done,
press **Ctrl+C** in the server terminal to stop the API.
