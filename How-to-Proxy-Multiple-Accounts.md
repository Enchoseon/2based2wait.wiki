Proxying a single account is as simple as getting a free Ngrok account, plugging in the authToken, and enabling it in config.json.

However, proxying multiple accounts is a little more difficult since you can only have one tunnel open per Ngrok account, so you'll need a different Ngrok account for each proxy. (Or you can set up your own solution to handle an arbitrary scale, which is a very uncommon use case.)

Additionally, you probably want all your proxies to share the same logging, whitelist, and webhook settings.

This is where a master configuration file comes in handy. Just enable it in each proxy (`config.coordination.active`), name the file `master-config.json`, and place it in (`config.coordination.path`).

I recommend a folder structure like this: ([another example](https://files.catbox.moe/4894hn.PNG))

```
│   master-config.json
│
├───proxy1
├───proxy2
├───proxy3
├───proxy4
```

The master configuration file allows you to set configuration variables that can be shared across multiple proxies. This is useful for having proxies share the same webhooks, Mineflayer configs, logging practices, whitelists, et cetera—making it easier to add new proxies to an existing network.

Here is an example of what a `master-config.json` file can look like:

| `master-config.json` | `proxy1/config.json` |
|----------|-------------|
| <pre>`{`<br>`	"account": {`<br>`		"password": "",`<br>`		"auth": "microsoft"`<br>`	},`<br>`	`<br>`	"discord": {`<br>`		"webhook": {`<br>`			"spam": "YOUR DISCORD WEBHOOK",`<br>`			"livechat": "YOUR DISCORD WEBHOOK",`<br>`			"status": "YOUR DISCORD WEBHOOK"`<br>`		}`<br>`	},`<br>`	`<br>`	"queueThreshold": 21,`<br>`	`<br>`	"reconnectInterval": 25,`<br>`	`<br>`	"uncleanDisconnectInterval": 420,`<br>`	`<br>`	"log": {`<br>`		"active": true,`<br>`		"cutoff": 690420,`<br>`		"filter": [ "map_chunk" ]`<br>`	},`<br>`	`<br>`	"server": {`<br>`		"host": "connect.2b2t.org",`<br>`		"version": "1.12.2"`<br>`	},`<br>`	`<br>`	"ngrok": {`<br>`		"active": false,`<br>`		"region": "us"`<br>`	},`<br>`	`<br>`	"mineflayer": {`<br>`		"active": true,`<br>`		"autoQueueMainInterval": 690,`<br>`		"killAura": {`<br>`			"interval": 1,`<br>`			"blacklist": [ "zombie_pigman", "enderman" ]`<br>`		},`<br>`		"autoEat": {`<br>`			"priority": "saturation",`<br>`			"startAt": 19,`<br>`			"bannedFood": [ "rotten_flesh", "pufferfish" ]`<br>`		},`<br>`		"antiAfk": {`<br>`			"actions": [ "rotate" ],`<br>`			"fishing": false,`<br>`			"chatting": true,`<br>`			"chatMessages": [ "!pt", "!queue" ],`<br>`			"chatInterval": 690420`<br>`		}`<br>`	}`<br>`}`</pre> | <pre>`{`<br>`	"account": {`<br>`		"username": "YOUR USERNAME",`<br>`	},`<br>`	`<br>`	"discord": {`<br>`		"color": 2123412,`<br>`		"id": "424701879151230977"`<br>`	},`<br>`		`<br>`	"proxy": {`<br>`		"whitelist": [ "YOUR WHITELISTED PLAYERNAMES" ],`<br>`		"onlineMode": true,`<br>`		"port": 25565`<br>`	},`<br>`	`<br>`	"ngrok": {`<br>`		"authtoken": "YOUR AUTHTOKEN HERE"`<br>`	},`<br><br>`	"waitForControllerBeforeConnect": false,`<br>`		`<br>`	"notify": {`<br>`		"whenJoining": true,`<br>`		"whenBelowQueueThreshold": true`<br>`	},`<br><br>`	"coordination": {`<br>`		"active": true,`<br>`		"path":  "./../"`<br>`	}`<br>`}`</pre> |

**Note**: Be sure all the proxies also share the same `config.coordination.path`, even if you don't provide a master config file, as it's the path they'll use to share a flag indicating who should be using the livechat webhook to avoid spamming it if multiple accounts are online at the same time.