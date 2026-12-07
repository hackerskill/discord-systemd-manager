# discord-systemd-manager
A Discord bot for managing systemd services on Linux servers directly from Discord.

## Description
A Discord bot for managing systemd services on Linux servers directly from Discord. Runs directly on top of a server and manages it using standard systemd command ran using subprocess in python.

## Features

1. Automatic Service Discovery Automatically detects systemd services following the `user-` naming convention
2. See current status of any service running
3. Allows features like starting, stoping or restarting service
4. Fetch latest code directly from git remote server and restart service
5. View recent logs of a service, automatically truncated to avoid hitting discord rate limits
6. Uses native UI to integrate into slash commands

## Slash Commands
* **`services`** — Fetches a list of all services on the server
* **`status`** — View status of a specific service
* **`start`** — Start a service
* **`restart`** — Restart a service
* **`stop`** — Stop a service
* **`git-pull`** — Pull latest code from a git remote server
* **`logs`** — View logs of a specific service
* **`ping`** — Check chatbot connectivity status
* **`clear`** — Clear recent messages by chatbot
* **`about`** — Shows information about the bot itself

## Service Naming Convention

The bot automatically discovers services whose names start with `user-`

For a service to be detected and managed by the bot, its systemd unit name must follow this naming convention:

```text
user-<service-name>.service
```

Examples:

```text
user-discord-bot.service
user-website.service
user-api.service
```

Services that do not start with `user-` or contain `@` are ignored by the bot.

> **Important:** If a service does not follow the `user-` naming convention, it will not be discovered by the bot.

## Setup

1. Get Token for Discord bot at [Discord Developer Portal](https://discord.com/developers/)

2. Clone the repo

3. **Create and activate a virtual environment:**
   * **macOS/Linux:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```
   * **Windows:**
     ```bash
     python -m venv .venv
     .\.venv\Scripts\activate
     ```
4. **Change `.env.example` to `.env` with the following keys-**
    * Discord token specific for a bot

5. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

6. **Deploy on server:**

    The bot can be run as a systemd service, so before creating the service file, replace the following placeholders:
      * `your-user` — Replace with the Linux user that will run the bot and has the required permissions to manage the systemd services
      * `/path/to/discord-systemd-manager` — Replace with the absolute path to the cloned discord-systemd-manager directory

    Create the service file:

    ```bash
    sudo nano /etc/systemd/system/user-discord-bot.service
    ```

    Add the following configuration:

    ```ini
    [Unit]
    Description=Systemd Manager
    After=network.target

    [Service]
    User=your-user
    WorkingDirectory=/path/to/discord-systemd-manager
    ExecStart=/path/to/discord-systemd-manager/.venv/bin/python /path/to/discord-systemd-manager/main.py
    Restart=always

    [Install]
    WantedBy=multi-user.target
    ```

    Then reload systemd and enable the bot:

    ```bash
    sudo systemctl daemon-reload
    sudo systemctl enable --now user-discord-bot.service
    ```

    Check the bot's service status:

    ```bash
    systemctl status user-discord-bot.service
    ```

## Running the Application

Once setup is verified, `main.py` can be started through `systemd` to start the Discord systemd manager.
