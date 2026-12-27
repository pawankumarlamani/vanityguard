# Customizable Discord Vanity Scanner Bot

A lightweight, multi-server Discord bot that automatically grants and removes a customizable reward role when members add a specific keyword or link (like `discord.gg/darkclan`) to their custom status.

## Features
* **100% Automatic:** Uses Discord's presence gateway events to instantly detect when a user changes their status.
* **Multi-Server Support:** Uses a local SQLite database (`vanity_config.db`) so every server can have its own unique keyword, reward role, and log channel.
* **Rich Logging:** Sends embedded notifications to an admin channel whenever a role is automatically given or taken.
* **Slash Commands:** Fully integrated Discord UI commands for easy setup.

## Setup Instructions

### 1. Discord Developer Portal
1. Go to the [Discord Developer Portal](https://discord.com/developers/applications) and create a new bot.
2. Under the **Bot** tab, scroll down to **Privileged Gateway Intents** and turn **ON** all three:
   * Presence Intent
   * Server Members Intent
   * Message Content Intent
3. Generate and copy your Bot Token.
4. Invite the bot to your server with `bot` and `applications.commands` scopes, plus `Manage Roles` permissions.

### 2. Local Installation
1. Install Python 3.8 or higher. Make sure to check "Add Python to PATH" during installation.
2. Open your terminal in the bot's folder and install the dependencies:
   ```bash
   pip install -r requirements.txt
