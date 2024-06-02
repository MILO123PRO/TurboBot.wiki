# READY
READY event lets you execute code when the bot starts, here is an example:

![block_17_5_2024-20_14_34](https://github.com/MILO123PRO/TurboBot/assets/64213421/d1790f8f-19e3-4e21-bf4c-332cfa29585c)

This example will send to an specific Channel ID "Bot Started!" every time the bot starts!
# MESSAGE_CREATE
MESSAGE_CREATE event lets you run code when a new message gets sent in any of the servers where the bot is in.

![block_6_2_2024-11 11 43 AM](https://github.com/MILO123PRO/TurboBot/assets/64213421/de63fd6e-ac02-4e87-9252-da0349ebec00)

This example will log "New Message!" to the debugger every time someone sends a message in one of the servers where the bot is in.
# GUILD_DELETE
GUILD_DELETE event lets you execute code when the bot leaves/gets kicked from a server, here is an example:
![block_17_5_2024-20_19_04](https://github.com/MILO123PRO/TurboBot/assets/64213421/6b27adf9-a9a0-4e0e-b5ce-c8421798f181)

This example will log into the Debugger "Bot left/was removed from a guild." every time the event gets triggered.
# INTERACTION_CREATE
INTERACTION_CREATE event is intended for [slash commands](https://github.com/MILO123PRO/TurboBot/wiki/Slash-Commands).
![block_6_2_2024-11 06 06 AM](https://github.com/MILO123PRO/TurboBot/assets/64213421/dd48e317-1810-4722-8706-967a2c2522d9)

# I only added the events that i have tested and got working but probably there are more, you can check them all [here](https://discord.com/developers/docs/topics/gateway-events#receive-events). Don't put for example **Ready**, put **READY**.