This is not a guide on sharing accounts. For that, read: [How to Share Accounts With A Reverse Proxy](https://github.com/Enchoseon/2based2wait/wiki/How-to-Share-Accounts-With-A-Reverse-Proxy)

If you're proxying multiple accounts you probably want all your proxies to share the same logging, whitelist, and webhook settings.

This is where a master configuration file comes in handy. Just enable it in each proxy (set `config.coordination.active` to `true`), create a json file named `master-config.json`, and place it in `config.coordination.path` (default location is `"./../"`).

I recommend a folder structure like this:

```
│   master-config.json
├───proxy1
├───proxy2
├───proxy3
├───proxy4
```

The master configuration file allows you to set configuration variables that can be shared across multiple proxies. This is useful for having proxies share the same webhooks, Mineflayer configs, logging practices, whitelists, et cetera—making it easier to add new proxies to an existing network.

Here is an example of what a `master-config.json` and `config.json` pair could look like:

| `master-config.json`| `proxy1/config.json` |
|---|---|
|<pre>` {`<br>`    "proxy": {`<br>`        "whitelist": [ "YOUR WHITELISTED PLAYERNAMES" ]`<br>`    },`<br><br>`    "discord": {`<br>`        "active": true,`<br>`        "webhook": {`<br>`            "spam": "YOUR DISCORD WEBHOOK",`<br>`            "livechat": "YOUR DISCORD WEBHOOK",`<br>`            "status": "YOUR DISCORD WEBHOOK"`<br>`        }`<br>`    },`<br>`    `<br>`    `<br>`    "ngrok": {`<br>`        "active": true,`<br>`        "region": "us"`<br>`    }`<br>`}`</pre>|<pre>` {`<br>`    "account": {`<br>`        "username": "YOUR USERNAME",`<br>`    },`<br><br>`    "proxy": {`<br>`        "port": 25565`<br>`    },`<br><br>`    "discord": {`<br>`        "color": 2123412,`<br>`        "id": "424701879151230977"`<br>`    },`<br>        <br>`    `<br>`    "ngrok": {`<br>`        "authtoken": "YOUR AUTHTOKEN HERE"`<br>`    },`<br><br>`    "coordination": {`<br>`        "active": true,`<br>`        "path":  "./../"`<br>`    }`<br>`}`</pre>|

---

*__Note__: Be sure that all the proxies also share the same `config.coordination.path` even if you don't provide a master config file, as it's the path they'll use to share a flag indicating who should be using the livechat webhook to avoid spamming it if multiple accounts are online at the same time.*