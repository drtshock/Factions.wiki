## TABLE OF CONTENTS
|Questions|
---|
[Does this need MassiveCore?](https://github.com/drtshock/Factions/wiki/FAQ#does-this-need-massive-core)|
[Factions don't show up in the chat](https://github.com/drtshock/Factions/wiki/FAQ#factions-dont-show-up-in-the-chat)
[How do I claim Warzone and Safezone areas?](https://github.com/drtshock/Factions/wiki/FAQ#how-do-i-claim-warzone-and-safezone-areas)

### Does this need MassiveCore?
No, it does not need MassiveCore
### Faction names don't show up in the chat
Alright, first off you need a chat plugin. We recommend [EssentialsX](https://github.com/EssentialsX/Essentials) since it is free and very active. Usually, FactionsUUID automatically adds your faction at the end of the chat for you, but using the variable [FACTION] should make it work. If that doesn't work, here is an alternative solution.

If you have access to any chat-formatting plugin, such as DeluxeChat or ChatControl, check to see if it has [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) support. If so, download [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) and add the following line to the appropriate spots in your chat plugin. It should be put in the message format section for players.

```%rel_factionsuuid_relation_color%%factionsuuid_player_role%%factionsuuid_faction_name%```

Some plugins require for the `%%` to be changed to `{}`.
### How do I claim Safezone and Warzone areas?
To claim land for the Warzone and Safezone, you need to execute the following command:

```/f claim (radius) <warzone/safezone>```

Provided they have the necessary permissions to do so.