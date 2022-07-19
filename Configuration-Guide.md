`account` `{object}`:
- `username` `{string}`: The username of the account (the in-game playername)
- `password` `{string}`: The password of the account (only required for Mojang accounts, leave it empty for Microsoft accounts—Microsoft accounts will just get instructions in the console to put an token into microsoft.com/link)
- `auth` `{string}`: Authentication type (*"mojang"* or *"microsoft"*)

`discord` `{object}`:
- `webhook` `{object}`:
  - `spam` `{string}`: The Discord webhook to relay position in queue, new tunnels, connect/disconnects, and other spam
  - `livechat` `{string}`: The Discord webhook to relay livechat
  - `status` `{string}`: The Discord webhook to relay pertinent info for connecting and nothing else (e.g. joining server)
- `color` `{int}`: Color of Discord embeds sent to the webhooks in __decimal value__ (you can use [convertingcolors.com](https://convertingcolors.com) to find the decimal value of a color you want)
- `id` `{int}`: ID of the Discord user(s) to ping when below the `queueThreshold`

`queueThreshold` `{int}`: Minimum queue position before desktop notifications & Discord pings start getting sent

`reconnectInterval` `{int}`: Time (in seconds) between each reconnection attempt (see: [How to Auto-Reconnect with Supervisor](https://github.com/Enchoseon/2based2wait/wiki/How-to-Auto-Reconnect-with-Supervisor))

`uncleanDisconnectInterval` `{int}`: Time (in seconds) proxy will go without getting a single packet from 2B2T before assuming it was uncleanly disconnected and initiating a reconnect attempt

`log` `{object}`:
- `active` `{bool}`: Whether to make logs
- `cutoff` `{int}`: Maximum size a log can be (in bytes) before it gets split up
- `filter` `{string array}`: Array of packets to not log (default settings are totally arbitrary and just there to stop your logs from ballooning in size if you don't configure these settings)

`server` `{object}`:
- `host` `{string}`: Address of the server to connect to
- `version` `{string}`: The version of Minecraft the server is on (e.g. *1.12.2*, *1.18.1*, etc.)

`proxy` `{object}`:
- `whitelist` `{string array}`: Array of playernames of accounts that are allowed to connect to the proxy
- `onlineMode` `{bool}`: Whether to enable online-mode—probably shouldn't touch this (*true* or *false*)
- `port` `{int}`: Which port to connect to the proxy

`ngrok` `{object}` (see: [respective documentation](https://github.com/bubenshchykov/ngrok)):
- `active` `{bool}`: Whether to create an ngrok tunnel (*true* or *false*)
- `authToken` `{string}`: The auth token for your Ngrok.io account
- `region` `{string}`: Tunnel region (e.g. *us*, *eu*, *au*, *ap*, *sa*, *jp*, or *in*)

`mineflayer` `{object}`:
- `active` `{bool}`: Whether to enable Mineflayer
- `autoQueueMainInterval` `{int}`: Time (in seconds) between every `/queue main` command
- `killAura` `{object}`:
  - `interval` `{int}`: Time (in seconds) between every attack attempt
  - `blacklist` `{string array}`: Array of mobs that will not be attacked
- `autoEat` `{object}` (see: [respective documentation](https://github.com/link-discord/mineflayer-auto-eat)):
  - `priority` `{string}`: What foods will be eaten first (e.g. *saturation*, *foodPoints*, *effectiveQuality*)
  - `blacklist` `{string array}`: Array of foods that will not be eaten
- `antiAfk` `{object}` (see: [respective documentation](https://github.com/Etiaro/mineflayer-antiafk)):
  - `actions` `{string array}`: Array of actions the proxy will do
  - `fishing` `{bool}`: Whether the proxy will fish
  - `chatting` {bool}: Whether the proxy will chat
  - `chatMessages` `{string array}`: Array of chat messages that will be sent
  - `chatInterval` `{int}`: Time (in milliseconds) between each chat message

`waitForControllerBeforeConnect` `{bool}`: Whether the proxy will wait for someone to connect to it before connecting to the server—only useful for accounts with priority queue

`notify` `{object}` (should only turn these off if `waitForControllerBeforeConnect` is true):
- `whenJoining` `{bool}`: Whether to send a toast & status webhook notification when joining server from queue
- `whenBelowQueueThreshold` `{bool}`: Whether to send a toast & status webhook notification when dipping below `queueThreshold` in queue

`coordination` `{object}` (see: [How to Proxy Multiple Accounts](https://github.com/Enchoseon/2based2wait/wiki/How-to-Proxy-Multiple-Accounts)):
- `active` `{bool}`: Whether to use a master config file and coordinator
- `path` `{string}`: Path to the folder where the shared master-config.json and coordinator.flag files should go