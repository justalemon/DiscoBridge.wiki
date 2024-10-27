> Please note that all of the convars need to be set before starting DiscoBridge

# Required

## discobridge_token

* Type: string
* Default: (empty)

The Discord token that will be used for the bot.

If the token is invalid or is missing, the resource will be stopped.

## discobridge_guild

* Type: int
* Default: (empty)

The Discord guild that will be used to fetch permissions and setting up ACEs.

If the id is invalid, missing or the server does not exists, the resource will be stopped.

# Optional

## discobridge_channel_chat

* Type: int
* Default: (empty)

The Discord channel where the chat messages will be sent to.

## discobridge_channel_console

* Type: int
* Default: (empty)

The Discord channel where the selected console channels will be sent to.

## discobridge_console_channels

* Type: array[string]
* Default: (empty)

The FXServer Console Channels that will be sent to the selected Discord channel.

The Console Channel is what appears before each logging line. For example, if your line starts with `[ citizen-server-impl]`, it means that your console channel name is "citizen-server-impl".

Here is an example:

```
set discobridge_console_channels ["resources", "svadhesive", "citizen-server-impl", "c-scripting-core"]
```

Some known channels:

* `resources`: Refreshing, Starting, Restarting and Stopping resources
* `svadhesive`: License Key Authentication
* `citizen-server-impl`: Resource Errors, Server Notices, Thread Hitches and others
* `c-scripting-core`: Server Scripts being loaded
* `script:NAME`: The print messages of a specific resource, where NAME is the name of the resource

## discobridge_console_assets

* Type: boolean (0 or 1)
* Default: 0

Whether the oversized asset warnings should be sent to the console logs channel.

## discobridge_roles

* Type: dict[str, str]
* Default: (empty)

The Discord roles that will be synced to specific ACL groups. The key is the id as a string and the value is the group name.

Here is an example:

```
set discobridge_roles {
    "1171563918209073263": "group.admin",
    "1171563963071336529": "group.moderator"
}
```

## discobridge_whitelist_enabled

* Type: boolean (0 or 1)
* Default: 0

Whether the server will allow players based on whether they have joined the Discord server or not.
