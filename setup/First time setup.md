![banner](https://github.com/user-attachments/assets/d62c8361-340c-4139-98d6-6050bff728eb)

<h1 align="center">First time setup</h1>

Once your image is running you'll need to perform the first time setup.

## Setting up persistence

Everything in Plasma is stored in the user's home directory.
By default the user is named `plasma`, which means the default directory
is `/home/plasma`.

You SHOULD mount a container volume to that directory in order to gain persistence.

In that volume will end up
- Sunshine's configuration
- dbus configuration
- Steam games

Feel free to add another directory and volume if you wish to install your games elsewhere.
This can be configured directly from Steam.

Other than that, no other persistence volumes are necessary.

## Connecting from Moonlight

This is pretty straightforward:
- From your browser go to <your GPU machine IP>:47990 (for example: `192.168.0.42:47990`), you should get into SUnshine's UI
	- Sunshine Username and Password are not set by default in the default image, you can configure them in that page if prompted
	- You can also build an image with the SUNSHINE_USERNAME and SUNSHNE_PASSWORD build arguments
- From Moonlight, click on manually add a computer (the + icon) and enter your GPU machine IP address.
	- This will add the machine and display it with a little lock (🔒) icon
- Click on the newly added machine, Moonlight should display a 4 digit code to use in Sunshine's UI
- From the UI navigate to "PIN" (topbar) and enter Moonlight's pin and a name for the connection

## First time installation

Once connected, you'll see a dialog to install Steam.

- Click on Moonlight's window and follow the instructions, it's mostly automatic

Here's an example of what that looks like:

https://github.com/user-attachments/assets/0b85e71d-b1ad-4505-b8d2-7c3136356433

## Enjoy! 🎮
