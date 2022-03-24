Proxying a single account is as simple as getting a free Ngrok account, plugging in the authToken, and enabling it in config.json.

However, proxying multiple accounts is a little more difficult since you can only have one tunnel open per Ngrok account, so you'll need a Ngrok account for each proxy. (Or you can set up your own solution to handle an arbitrary scale, which is a very uncommon use case.)

Additionally, you probably want all your proxies to share the same logging, whitelist, and webhook settings.

This is where a master configuration file comes in handy. Just enable it in each proxy (`config.coordination.active`) and have them all use the same master configuration file (`config.coordination.masterConfigPath`).

I recommend a folder structure like this:

![Example folder structure for multiple proxies.](https://files.catbox.moe/zoiq2l.png)

The master configuration file helps with making sweeping changes to your proxies, as per this example:

![Example Master Configuration File](https://files.catbox.moe/pup71r.png)

Be sure all the proxies also share the same `config.coordination.masterConfigPath`, as that's the file they'll use to communicate with each other to avoid spamming the livechat webhook with the same messages.