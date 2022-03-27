Proxying a single account is as simple as getting a free Ngrok account, plugging in the authToken, and enabling it in config.json.

However, proxying multiple accounts is a little more difficult since you can only have one tunnel open per Ngrok account, so you'll need a different Ngrok account for each proxy. (Or you can set up your own solution to handle an arbitrary scale, which is a very uncommon use case.)

Additionally, you probably want all your proxies to share the same logging, whitelist, and webhook settings.

This is where a master configuration file comes in handy. Just enable it in each proxy (`config.coordination.active`), name the file `master-config.json`, and place it in (`config.coordination.path`).

I recommend a folder structure like this:

![Example folder structure for multiple proxies.](https://files.catbox.moe/4894hn.PNG)

The master configuration file helps with making sweeping changes to your proxies, as per this example:

![Example Master Configuration File](https://files.catbox.moe/utxvv9.PNG)

Be sure all the proxies also share the same `config.coordination.path`, even if you don't provide a master config file, as it's the path they'll use to share a flag indicating who should be using the livechat webhook to avoid spamming it if multiple accounts are online at the same time.