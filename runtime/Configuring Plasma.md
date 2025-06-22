![banner](https://github.com/user-attachments/assets/d62c8361-340c-4139-98d6-6050bff728eb)

<h1 align="center">Installing & Configuring Plasma</h1>

# Installing & Configuring

## Container boot

During the first boot some startup elements will run in order:
1. Configuring the Home directory
2. Pre-init scripts (see [Boot Scripts](#boot-scripts))
3. Plasma scripts
	- If the GPU requires it, some startup scripts will run
		- For example: NVIDIA's Xorg configuration
		- Note: these scripts should create a lock file  or another mechanism to prevent running again.
		  If you need to re-run them make sure to delete the file
4. Post-init scripts (see [Boot Scripts](#boot-scripts))
5. Sanity check
	- This script will make sure necessary directories are present and necessary permissions are set
		- These includes `/var/run/dbus`, `/dev/uinput` and `/tmp/pulse` as well as your user home
6. Start necessary services 
7. Optional GPU priming
8. Notifications

## Environment variables

These variables differ from Docker build arguments since they can be used from the main
distribution images and change between container startups. If you're looking for another
variable/configuration take a look at [building your own Plasma image](Building-a-Plasma-image).

| Environment variable | Category | Description | Default Value | Possible values |
|:--------------------:|:--------:|:-----------:|:-------------:|:---------------:|
| `GPU_PRIME` | GPU management | Launches `glmark2 --fullscreen` for 15 seconds to prime the GPU | `yes` for AMD images, empty for others | Any string, or empty |
| `PLASMA_MANUAL` | Plasma config | If the main process has been launched manually. Prevents running it indefinitely, allowing you run other processes manually | empty | Any string or empty | 
| `PLASMA_COLOR` | Plasma config | If plasma logs should have color. | true | `true` or empty |
| `TELEGRAM_BOT_TOKEN` | Notifications | Your custom bot token | empty | Bot token or empty |
| `TELEGRAM_CHAT_ID` | Notifications | Your chat id. See [Notifications](#notifications) | empty | Chat id or empty |


### Boot Scripts
> [!IMPORTANT]
> If you're looking to install new packages or apps, a better approach
> can be to [build your own Plasma image](Building-a-Plasma-image).
>
> With your own image the apps will be pre-installed when the container boots,
> improving startup time and preventing container-restart errors (like deprecated
> packages or unreachable urls)


> [!TIP]
> Boot scripts are called in a bash sub-session, not as a part of the main process.
> They will also run as root
> 
> Ex
>
> ```sh
> bash your-magic-script.sh
> ```

They are split into 2 parts, pre-init and post-init scripts.

* Pre-init scripts run before any Plasma-specific init scripts
* Post-init scripts run after any Plasma-specific init scripts

Both of them will run before the sanity check, which will make
sure the system is in a correct state before booting up the services.

#### Mounting the scripts

Scripts run from specific directories, which make it easy
to mount scripts to the container to run.

* Pre-init scripts are run from `/plasma/pre-hooks.d/` and need a `.sh` extension
* Post-init scripts are run from `/plasma/post-hooks.d/` and need a `.sh` extension

Mounting volumes to these folders should allow you to run the scripts

## Notifications

### Telegram

Plasma supports sending notifications through telegram. For now these are only
letting you know when the container is ready for Moonlight connections.

You can choose between using [Plasma's Telegram bot](https://t.me/control_plasma_bot)  or creating your own bot.

1. Talk to the bot of your choosing
2. Get your chat id (if using Plasma's bot, type `/chatid` in Telegram)
3. Configure the environment variables
	- If you're using a custom bot, put your bot token in `TELEGRAM_BOT_TOKEN`.
	  To get your chat id, take a look at [this guide by @nafiesl](https://gist.github.com/nafiesl/4ad622f344cd1dc3bb1ecbe468ff9f8a#get-chat-id-for-a-private-chat)
	- Make sure to fill the `TELEGRAM_CHAT_ID` variable with you chat id
4. You should receive a notification once the startup scripts and services have been started (roughly 35 to 45 seconds)

> [!NOTE]
> #### Plasma's Telegram Bot
> Please note that if you're using Plasma's bot, the container will make an HTTP request
> to Plasma's servers to send the notification. This request will, by default, include
> some information like the resolved IP address of your location (yours, proxy or cg-nat for example).
> We are also exploring solutions to allow you to pair Moonlight <> Sunshine from the bot, making it super easy to get started.
> 
> Plasma's bot might be used in the future for new release notifications (based on your notification preferences)
> or other communications, for which it will store your chat id; but Plasma will never sell your data.
>
> This bot is completely optional and does not hinder Plasma's performance. As long as you don't talk to it
> in Telegram it will not be active.
