# Lynx (Node.js Telegram Bot) Wiki

## Welcome to the Lynx Wiki!

Lynx is a simple Telegram bot developed from scratch in Node.js by Lucas Gabriel (lucmsilva). The main goal of Lynx is to add a bit of fun and utility to your Telegram groups with a variety of interactive commands and features. You can find Lynx on Telegram at [@LynxBR_bot](https://telegram.me/LynxBR_bot).

### Overview

Lynx is designed to enhance your Telegram group experience by providing automated tasks and entertaining commands. It's easy to set up and offers a range of functionalities that both users and administrators will find useful.

### Key Features

- **Fun Commands:** Offers a variety of fun commands to engage group members, such as checking if someone is a furry, generating random jokes, or picking a random number.
- **SpamWatch Integration:** Uses the SpamWatch API to block known spammers from the bot itself. In the future, maybe there will be a funcion that will block these spammers, ensuring the safety of your group. This integration will help to maintain a spam-free environment and protect users from unwanted messages.

### Installation and Execution

Before running the Lynx Telegram Bot, make sure you meet the following requirements:

1. **Telegram Bot:**
   - Create a bot on Telegram using [@BotFather](https://telegram.me/BotFather). Follow the instructions to create a new bot and obtain the bot token.

2. **Node.js 20 LTS (or above):**
   - Ensure you have Node.js installed on your machine. Node.js is a JavaScript runtime environment that is required to run the Lynx bot. You can download it from [nodejs.org](https://nodejs.org/).

3. **Python 3 (or above, for use with the SpamWatch API):**
   - Ensure you have Python installed on your machine. Python is required for interacting with the SpamWatch API, which is used for blocking spammers. You can download Python from [python.org](https://www.python.org/).

4. **Python Dependencies:**
   - After installing Python, navigate to the directory where Lynx is installed and install the necessary dependencies by running the following command in your terminal:
     ```bash
     pip install -r requirements.txt
     ```
   This command will install all the Python dependencies required for the bot.

5. **Node.js Dependencies:**
   - After installing Node.js, navigate to the directory where Lynx is installed and install the Node.js dependencies by running the following command in your terminal:
     ```bash
     npm install
     ```
   This command will install all the Node.js dependencies required for the bot.
### About `config.env`

The `config.env` file is a crucial configuration file for the Lynx bot's operation. It contains environment variables that are essential for customizing and configuring the bot's behavior according to the user's needs.

#### Contents of `config.env`

1. **TGBOT_TOKEN:**
   - This variable stores the Telegram bot token. The token is necessary for the bot to communicate with the Telegram API and receive messages from users. You can obtain this token by creating a new bot on Telegram via [@BotFather](https://telegram.me/BotFather).

2. **TGBOT_ADMINS:**
   - This variable is a list of user IDs of the bot administrators. Administrators have access to special commands and exclusive permissions, allowing them to manage the bot and perform administrative tasks in groups where the bot is present.

3. **SW_KEY:**
   - This variable stores the SpamWatch API key. SpamWatch is a service for listing users reported for spam on online platforms. Integrating Lynx with SpamWatch allows automatically blocking users known for spamming, ensuring a safe environment in Telegram groups.

#### Customization of `config.env`

To customize the `config.env`, simply edit the variables as needed, replacing the example values with your own values. For example, to configure the Telegram bot token, you would replace `"0000000000:AAAaaAAaaaaAaAaaAAAaaaAaaaaAAAAAaaa"` with the actual token of your bot.

#### Importance of `config.env`

The `config.env` is crucial to ensure that the Lynx bot operates correctly and is configured according to the user's preferences. Without a valid and properly configured `config.env`, the bot will not be able to connect to Telegram or execute its functionalities.

#### Security of `config.env`

It is important to keep the `config.env` secure and not share its sensitive information, such as bot tokens and API keys, with unauthorized individuals. Leaking this information can compromise the security of the bot and the groups where it is present.

#### Example `config.env`

A simple example (and the bot's defaults) of a `config.env` file might be:
```
TGBOT_TOKEN="0000000000:AAAaaAAaaaaAaAaaAAAaaaAaaaaAAAAAaaa"
TGBOT_ADMINS=[0000000000, 1111111111, 2222222222]
SW_KEY="aAaAAaaAAaAA_AAAAAaaAAaaAAaaAAAAAAaaAaaAaaAAaaAAaAaAAaaAAaaAAaAaA"
```

This is a basic example. You can add more variables as needed to further customize the bot's behavior.

With all the requirements met, you'll be ready to run the Lynx Telegram Bot on your local machine.

### Blocklist and Logging System

A new Blocklist and Logging system has been added to [@LynxBR_bot](https://telegram.me/LynxBR_bot).

#### Blocklist System

The blocklist system functions with a list of user IDs stored in the `blocklist.txt` file, along with the `config.env` and `log.txt`. Users listed in the blocklist will not be able to interact with the bot.

When a user is added to the blocklist, their user ID is recorded in the `blocklist.txt` file. For example, the following is an excerpt from `blocklist.txt`:
```
1574959180
7057683656
```
This is a example of the user IDs of users who have been blocked from interacting with the bot.

#### Logging System

The logging system records interactions with the bot. Whenever a blocked user attempts to access the bot, it will be logged with a warning message. This message will be stored in the `log.txt` file or displayed in the terminal.

For example, the following is a log entry in `log.txt`:
```
[2024-12-01 14:30:00] WARN: Blocked user 1574959180 tried to access the bot.
```
This log entry indicates that a blocked user attempted to access the bot at the specified date and time.

The `log.txt` file provides a chronological record of all interactions and warnings, allowing administrators to monitor bot activity effectively.

### Contact

For any questions or assistance, please contact [@lucusujo](https://telegram.me/lucusujo).
