### See [this page](https://github.com/Enchoseon/2based2wait/blob/main/docs/configuration-guide.md) for a better version of this guide with anchor links
---

**account** <samp>`{type: object}`</samp>
  - **username** <samp>`{type: string}`</samp> : The in-game playername of the account
  - **password** <samp>`{type: string}`</samp> <samp>`{default: ""}`</samp> : The password of the account (only required for Mojang accounts, leave it empty for Microsoft accounts. Microsoft accounts will just get instructions in the console to put a token into [microsoft.com/link](https://microsoft.com/link)
  - **auth** <samp>`{type: string}`</samp> <samp>`{default: "microsoft"}`</samp> : Authentication type (options: 'microsoft', 'mojang', 'offline')

**discord** <samp>`{type: object}`</samp>
  - **active** <samp>`{type: boolean}`</samp> <samp>`{default: false}`</samp> : Whether to send Discord webhooks
  - **webhook** <samp>`{type: object}`</samp>
    - **spam** <samp>`{type: string}`</samp> <samp>`{default: ""}`</samp> : Url of webhook to relay position in queue, new tunnels, connects/disconnects, and other spam
    - **livechat** <samp>`{type: string}`</samp> <samp>`{default: ""}`</samp> : Url of webhook to relay livechat
    - **status** <samp>`{type: string}`</samp> <samp>`{default: ""}`</samp> : Url of webhook to relay pertinent info for connecting and nothing else (e.g. joining server, low queue position)
  - **color** <samp>`{type: number}`</samp> <samp>`{default: 2123412}`</samp> : Color of Discord embeds sent to the webhooks in **decimal value** (you can use convertingcolors.com to find the decimal value of a color you want)
  - **id** <samp>`{type: string}`</samp> <samp>`{default: 0}`</samp> : ID of the Discord user or role to ping when below the queueThreshold

**queueThreshold** <samp>`{type: number}`</samp> <samp>`{default: 21}`</samp> : Minimum queue position before toast notifications & Discord pings start getting sent

**reconnectInterval** <samp>`{type: number}`</samp> <samp>`{default: 69}`</samp> : Time (in seconds) between each reconnection attempt (see: [How to Auto-Reconnect with Supervisor](https://github.com/Enchoseon/2based2wait/wiki/How-to-Auto-Reconnect-with-Supervisor))

**uncleanDisconnectInterval** <samp>`{type: number}`</samp> <samp>`{default: 196}`</samp> : Time (in seconds) proxy will go without getting a single packet from 2B2T before assuming it was uncleanly disconnected and initiating a reconnect attempt

**log** <samp>`{type: object}`</samp>
  - **active** <samp>`{type: object}`</samp> : Settings for which logging categories should be enabled
    - **error** <samp>`{type: boolean}`</samp> <samp>`{default: true}`</samp> : Whether to log errors
    - **proxy** <samp>`{type: boolean}`</samp> <samp>`{default: true}`</samp> : Whether to log proxy status (e.g. connecting to server, starting Mineflayer, etc.)
    - **chat** <samp>`{type: boolean}`</samp> <samp>`{default: true}`</samp> : Whether to log chat
    - **bridgeClientPackets** <samp>`{type: boolean}`</samp> <samp>`{default: true}`</samp> : Whether to log packets being sent from the controller to the proxy
    - **serverPackets** <samp>`{type: boolean}`</samp> <samp>`{default: true}`</samp> : Whether to log packets being sent from 2b2t to the proxy
    - **mineflayer** <samp>`{type: boolean}`</samp> <samp>`{default: false}`</samp> : Whether to log high-level Mineflayer events, if the Mineflayer bot is active (e.g. player join/leave, items, etc.)
  - **cutoff** <samp>`{type: number}`</samp> <samp>`{default: 69000}`</samp> : Maximum size a log file can be (in bytes) before it gets split up
  - **packetFilters** <samp>`{type: object}`</samp> : Settings for which packets we shouldn't log
    - **server** <samp>`{type: array}`</samp> <samp>`{default: ["map","map_chunk","player_info","entity_metadata","entity_velocity","entity_move_look","entity_look","update_time","world_particles","unload_chunk","teams","rel_entity_move","entity_head_rotation","entity_update_attributes","block_change"]}`</samp> : Packets being sent from 2b2t to not log
    - **bridgeClient** <samp>`{type: array}`</samp> <samp>`{default: ["position","look","position_look","arm_animation","keep_alive"]}`</samp> : Packets being sent from the controller to not log
  - **compression** <samp>`{type: object}`</samp> : Settings for log compression. Tweak with caution. The default options maximize memory usage for the fastest speed
    - **active** <samp>`{type: boolean}`</samp> <samp>`{default: false}`</samp> : **[Warning, Event Thread-Blocking!]** Whether to compress log files with Gzip. Leave this off unless you have a really good reason to enable it
    - **level** <samp>`{type: number}`</samp> <samp>`{default: 1}`</samp> : How much compression to apply between 1 and 9. Higher values result in better compression ratio at the expense of speed (**[Warning, Event Thread-Blocking!]**)
    - **memLevel** <samp>`{type: number}`</samp> <samp>`{default: 9}`</samp> : How much memory to allocate to the internal compression state between 1 and 9. Higher values result in better compression ratio and speed at the expense of memory usage
    - **windowBits** <samp>`{type: number}`</samp> <samp>`{default: 15}`</samp> : How much memory to allocate to the history buffer between 8 and 15. Higher values result in better compression ratio at the expense of memory usage
  - **alwaysIncrement** <samp>`{type: boolean}`</samp> <samp>`{default: false}`</samp> : Whether to increment the log file every session (can lead to thousands of 1kb log files in production, but is pretty useful when rapidly testing during development)

**server** <samp>`{type: object}`</samp> : Settings for how the proxy connects to the server
  - **host** <samp>`{type: string}`</samp> <samp>`{default: "connect.2b2t.org"}`</samp> : Address of the server to connect to
  - **version** <samp>`{type: string}`</samp> <samp>`{default: "1.12.2"}`</samp> : Version of Minecraft the server is on 
  - **port** <samp>`{type: number}`</samp> <samp>`{default: 25565}`</samp> : Port of the server to connect to

**proxy** <samp>`{type: object}`</samp> : Settings for how you connect to the proxy
  - **active** <samp>`{type: boolean}`</samp> <samp>`{default: true}`</samp> : Whether to allow players to control the account by connecting through a tunnel
  - **whitelist** <samp>`{type: array}`</samp> : Playernames of accounts that are allowed to connect to the proxy
  - **onlineMode** <samp>`{type: boolean}`</samp> <samp>`{default: true}`</samp> : Whether to enable online-mode on the proxy. This probably should never be touched
  - **loopbackAddress** <samp>`{type: string}`</samp> <samp>`{default: "127.0.0.1"}`</samp> : Loopback address to connect to the proxy. (options: '127.0.0.1', 'localhost', '0.0.0.0', '::1')
  - **port** <samp>`{type: number}`</samp> <samp>`{default: 25565}`</samp> : Port on the machine to connect to the proxy

**ngrok** <samp>`{type: object}`</samp> : Settings for ngrok tunneling
  - **active** <samp>`{type: boolean}`</samp> <samp>`{default: false}`</samp> : Whether to create an ngrok tunnel
  - **authtoken** <samp>`{type: string}`</samp> <samp>`{default: ""}`</samp> : The auth token for your Ngrok.io account
  - **region** <samp>`{type: string}`</samp> <samp>`{default: "us"}`</samp> : Tunnel region (options: 'us', 'eu', 'au', 'ap', 'sa', 'jp', or 'in')

**mineflayer** <samp>`{type: object}`</samp> : Settings for the mineflayer bot
  - **active** <samp>`{type: boolean}`</samp> <samp>`{default: true}`</samp> : Whether to enable Mineflayer
  - **autoQueueMainInterval** <samp>`{type: number}`</samp> <samp>`{default: 690}`</samp> : Time (in seconds) between every `/queue main` command
  - **killAura** <samp>`{type: object}`</samp> : Settings for killaura
    - **interval** <samp>`{type: number}`</samp> <samp>`{default: 0.69}`</samp> : Time (in seconds) between every attack attempt
    - **blacklist** <samp>`{type: array}`</samp> <samp>`{default: ["zombie_pigman","enderman"]}`</samp> : Array of mobs that will not be attacked
  - **autoEat** <samp>`{type: object}`</samp> : Settings for autoeat
    - **priority** <samp>`{type: string}`</samp> <samp>`{default: "saturation"}`</samp> : What type of food to prioritize eating (options: 'saturation', 'foodPoints', 'effectiveQuality')
    - **startAt** <samp>`{type: number}`</samp> <samp>`{default: 19}`</samp> : Hunger level at which to start eating
    - **eatingTimeout** <samp>`{type: number}`</samp> <samp>`{default: 6969}`</samp> : Maximum time (in ms) the proxy will attempt to eat an item before giving up
    - **bannedFood** <samp>`{type: array}`</samp> <samp>`{default: ["rotten_flesh","pufferfish","chorus_fruit","poisonous_potato","spider_eye"]}`</samp> : Foods that will not be eaten
    - **ignoreInventoryCheck** <samp>`{type: boolean}`</samp> <samp>`{default: false}`</samp> : Whether to disable inventory window click confirmation as a dirty hack to get around ViaBackwards' protocol noncompliance
    - **checkOnItemPickup** <samp>`{type: boolean}`</samp> <samp>`{default: true}`</samp> : Whether to attempt to eat food that's picked up when below the startAt threshold
    - **offhand** <samp>`{type: boolean}`</samp> <samp>`{default: false}`</samp> : Whether to use the offhand slot to eat food
    - **equipOldItem** <samp>`{type: boolean}`</samp> <samp>`{default: true}`</samp> : Whether to reequip the previously held item after eating
  - **antiAfk** <samp>`{type: object}`</samp> : Settings for antiafk
    - **actions** <samp>`{type: array}`</samp> <samp>`{default: ["rotate"]}`</samp> : Actions the proxy can do (options: 'rotate', 'walk', 'jump', 'jumpWalk', 'swingArm', 'breakBlock')
    - **fishing** <samp>`{type: boolean}`</samp> <samp>`{default: false}`</samp> : Whether the proxy will fish. The account must be standing in water and have a fishing rod to autofish.
    - **chatting** <samp>`{type: boolean}`</samp> <samp>`{default: false}`</samp> : Whether the proxy will chat
    - **chatMessages** <samp>`{type: array}`</samp> <samp>`{default: ["!pt","!queue"]}`</samp> : Chat messages that the proxy will send if chatting is enabled
    - **chatInterval** <samp>`{type: number}`</samp> <samp>`{default: 690420}`</samp> : Time (in milliseconds) between each chat message

**experimental** <samp>`{type: object}`</samp> : Settings for experimental features that may be more unstable in resource usage and/or server and version parity
  - **spoofPlayerInfo** <samp>`{type: object}`</samp>
    - **active** <samp>`{type: boolean}`</samp> <samp>`{default: true}`</samp> : Whether to spoof the [Player Info packet](https://wiki.vg/Protocol#Player_Info) to set a custom skin
    - **texture** <samp>`{type: object}`</samp>
      - **value** <samp>`{type: string}`</samp> <samp>`{default: ""}`</samp> : Base64 string of skin from [https://sessionserver.mojang.com/session/minecraft/profile/<UUID>?unsigned=false](https://wiki.vg/Mojang_API#UUID_to_Profile_and_Skin.2FCape)
      - **signature** <samp>`{type: string}`</samp> <samp>`{default: ""}`</samp> : Base64 string of signed data using Yggdrasil's private key from [https://sessionserver.mojang.com/session/minecraft/profile/<UUID>?unsigned=false](https://wiki.vg/Mojang_API#UUID_to_Profile_and_Skin.2FCape)
  - **spoofPing** <samp>`{type: object}`</samp>
    - **active** <samp>`{type: boolean}`</samp> <samp>`{default: false}`</samp> : Whether to spoof the [Status Response packet](https://wiki.vg/Server_List_Ping#Status_Response) when pinging the proxy server
    - **noResponse** <samp>`{type: boolean}`</samp> <samp>`{default: false}`</samp> : Whether to cancel the response entirely. Otherwise, the packet described in fakeResponse will be sent.
    - **fakeResponse** <samp>`{type: object}`</samp>
      - **version** <samp>`{type: object}`</samp>
        - **name** <samp>`{type: string}`</samp> <samp>`{default: "1.12.2"}`</samp> : Spoofed server version
        - **protocol** <samp>`{type: number}`</samp> <samp>`{default: 340}`</samp> : Spoofed [protocol number](https://wiki.vg/Protocol_version_numbers)
      - **players** <samp>`{type: object}`</samp>
        - **max** <samp>`{type: number}`</samp> <samp>`{default: 20}`</samp> : Spoofed max players
        - **online** <samp>`{type: number}`</samp> <samp>`{default: 0}`</samp> : Spoofed number of players online
        - **sample** <samp>`{type: array}`</samp> <samp>`{default: []}`</samp>
            - **name** <samp>`{type: string}`</samp> : Spoofed playername
            - **id** <samp>`{type: string}`</samp> : Spoofed player UUID
      - **description** <samp>`{type: object}`</samp>
        - **text** <samp>`{type: string}`</samp> <samp>`{default: "A Minecraft server"}`</samp> : Spoofed MOTD
      - **favicon** <samp>`{type: string}`</samp> <samp>`{default: "undefined"}`</samp> : Spoofed Base64-encoded 64x64 png favicon
  - **disconnectIfNoController** <samp>`{type: object}`</samp>
    - **active** <samp>`{type: boolean}`</samp> <samp>`{default: false}`</samp> : Whether to disconnect if noone is controlling the proxy disconnectIfNoController.delay seconds after a controller disconnects from the proxy while it isn't in queue
    - **delay** <samp>`{type: number}`</samp> <samp>`{default: 7}`</samp> : How long to wait (in seconds) after a controller disconnects from the proxy while it isn't in queue before disconnecting from the server
  - **worldDownloader** <samp>`{type: object}`</samp>
    - **active** <samp>`{type: boolean}`</samp> <samp>`{default: false}`</samp> : **[Warning, Event Thread-Blocking!]** Whether to use the experimental world downloader
    - **compression** <samp>`{type: object}`</samp> : Settings for packet archive compression. Tweak with caution. The default options maximize memory usage for the fastest speed
      - **level** <samp>`{type: number}`</samp> <samp>`{default: 1}`</samp> : How much compression to apply between 1 and 9. Higher values result in better compression ratio at the expense of speed (**[Warning, Event Thread-Blocking!]**)
      - **memLevel** <samp>`{type: number}`</samp> <samp>`{default: 9}`</samp> : How much memory to allocate to the internal compression state between 1 and 9. Higher values result in better compression ratio and speed at the expense of memory usage
      - **windowBits** <samp>`{type: number}`</samp> <samp>`{default: 15}`</samp> : How much memory to allocate to the history buffer between 8 and 15. Higher values result in better compression ratio at the expense of memory usage
  - **maxThreadpool** <samp>`{type: object}`</samp>
    - **active** <samp>`{type: boolean}`</samp> <samp>`{default: true}`</samp> : Whether to set UV_THREADPOOL_SIZE to use all possible CPU logic cores

**waitForControllerBeforeConnect** <samp>`{type: boolean}`</samp> <samp>`{default: false}`</samp> : Whether the proxy will wait for someone to take control before it connects to the server

**notify** <samp>`{type: object}`</samp> : Settings for what the proxy will send notifications about
  - **whenJoining** <samp>`{type: boolean}`</samp> <samp>`{default: true}`</samp> : Whether to send a toast notification and status webhook message when the proxy joins the server from queue
  - **whenBelowQueueThreshold** <samp>`{type: boolean}`</samp> <samp>`{default: true}`</samp> : Whether to send a toast notification and status webhook message when the proxy dips below position `queueThreshold` in queue
  - **whenControlling** <samp>`{type: boolean}`</samp> <samp>`{default: false}`</samp> : Whether to send a status webhook message when a controller connects and disconnects from the proxy

**noCliGui** <samp>`{type: boolean}`</samp> <samp>`{default: false}`</samp> : Whether to disable the cli gui

**coordination** <samp>`{type: object}`</samp> : Settings for coordinating multiple proxies
  - **active** <samp>`{type: boolean}`</samp> <samp>`{default: false}`</samp> : Whether to use a [master config file and coordinator](https://github.com/Enchoseon/2based2wait/wiki/How-to-Proxy-Multiple-Accounts)
  - **path** <samp>`{type: string}`</samp> <samp>`{default: "./../"}`</samp> : Path to the folder where the shared master-config.json and coordinator.flag files should go