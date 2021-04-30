# General command listing for myEssentials
## Teleportation
**/back** - `Go back to your previous location`
- usage: `/back`
- permission: 'mess.staff.back'

**/teleport** - `Teleport to a specified player or teleport a specified player to another player or location`
- usage: `/teleport <playerName> <targetName> | <x> <y> <z>`;`/teleport <targetName> | <x> <y> <z>`
- permission: 'mess.staff.teleport'
- aliases: ["tp"]

**/tpa** - `Ask a player if you may teleport`
- usage: `/tpa <playerName>`
- permission: 'mess.teleport.request'

**/tpahere** - `Ask a player to teleport to you`
- usage: `/tpahere <playerName>`
- permission: 'mess.teleport.request.here'

**/tpacancel** - `Cancel a teleport request you sent`
- usage: `/tpacancel`
- permission: 'mess.teleport.request'

**/tpaccept** - `Accept a teleport request`
- usage: `/tpaccept`
- permission: 'mess.teleport.accept'

**/tpreject** - `Reject a teleport request`
- usage: `/tpreject`
- permission: 'mess.teleport.reject'
- aliases: ["tpdeny"]

**/world** - `Teleport to a world of specification.`
- usage: `/world <worldName>`
- permission: 'mess.staff.world'

## Moderation
**/broadcast** - `Broadcast a color translated message to the global channel`
- usage: `/broadcast <text...>`
- permission: 'mess.staff.broadcast'

**/socialspy** - `Toggle the ability to see every time a player gets messaged`
- usage: `/socialspy`
- permission: 'mess.staff.socialspy'

**/kick** - `Kick a player of specification from the server.`
- usage: `/kick <playerName>` | optional [reason]
- permission: 'mess.staff.kick'

**/kickall** - `Kick all online players from the server.`
- usage: `/kickall`
- permission: 'mess.staff.kickall'

**/tempban** - `Ban a specified player from the server for a specific amount of time.`
- usage: `/tempban <playerName> <expirationDate>`
- permission: 'mess.staff.tempban'

**/ban** - `Ban a specified player from the server`
- usage: `/ban <playerName>`
- permission: 'mess.staff.ban'

**/unban** - `Unban a specified player from the server.`
- usage: `/unban <playerName>`
- permission: 'mess.staff.unban'

**/whois** - `View the player information of a user.`
- usage: `/whois <playerName>`
- permission: 'mess.staff.whois'

## Time/World
**/day** - `Change the time of day to 0 ticks`
- usage: `/day <...morning,noon,afternoon>`
- permission: 'mess.staff.day'

**/night** - `Change the time of day to 18000 ticks`
- usage: `/night`
- permission: 'mess.staff.night'

## Utilities
**/bin** - `Open the public donation bin.`
- usage: `/bin`
- permission: 'mess.menu.bin'

**/feed** - `Feed a specified player`
- usage: `/feed` | optional [playerName]
- permission: 'mess.staff.feed'

**/fly** - `Toggle flight for yourself or a specified player`
- usage: `/fly` | optional [playerName]
- permission: 'mess.staff.fly'

**/give** - `Give a specified player an item of choosing.`
- usage: `/give <playerName> <itemName>` | optional [amount]
- permission: 'mess.staff.give'

**/gamemode** - `Change a specified players gamemode.`
- usage: `/gamemode <playerName> <gamemode>`
- permission: 'mess.staff.gamemode.other'

**/gm** - `Toggle yourself or another player to/from Creative Mode.`
- usage: `/gm` | optional [playerName]
- permission: 'mess.staff.gamemode.toggle'

**/gma** - `Change yourself or another player to adventure gamemode.`
- usage: `/gma` | optional [playerName]
- permission: 'mess.staff.gamemode.adventure'

**/gmc** - `Change yourself or another player to creative gamemode.`
- usage: `/gmc` | optional [playerName]
- permission: 'mess.staff.gamemode.creative'

**/gms** - `Change yourself or another player to survival gamemode.`
- usage: `/gms` | optional [playerName]
- permission: 'mess.staff.gamemode.survival'

**/gmsp** - `Change yourself or another player to spectator gamemode.`
- usage: `/gmsp` | optional [playerName]
- permission: 'mess.staff.gamemode.spectator'

**/god** - `Give yourself or another player god mode.`
- usage: `/god` | optional [playerName]
- permission: 'mess.staff.god'

**/heal** - `Heal yourself or another player.`
- usage: `/heal` | optional [playerName]
- permission: 'mess.staff.heal'

**/help** - `Gain general command knowledge.`
- usage: `/help` | optional [page#]
- permission: 'mess.staff.help'

**/invsee** - `Live view another player's inventory`
- usage: `/invsee <playerName>`
- permission: 'mess.staff.invsee'

**/item** - `Give yourself an item of specification.`
- usage: `/item <itemName>` | optional [amount]
- permission: 'mess.staff.item'
- aliases: ["i"]

**/online** - `View the online player list by rank`
- usage: `/online`
- permission: 'mess.staff.online'

**/powertool** - `Create an items that run commands for you on interaction.`
- usage: `/powertool`
- permission: 'mess.staff.powertool'

**/spawnmob** - `Spawn or stack mobs of your choosing`
- usage: `/spawnmob <mobs...>` | optional [amount]
- permission: 'mess.staff.spawnmob'

**/transition** - `awdawdawd`
- usage: `/transition`
- permission: 'mess.staff.transition'
- aliases: [ "tr" ]

## Messaging
**/message** - `Message an online player`
- usage: `/message <playerName> <text...>`
- permission: 'mess.staff.message'
- aliases: ["msg"]

**/reply** - `Reply to a recently received message`
- usage: `/reply <text...>`
- permission: 'mess.staff.reply'
- aliases: ["r"]

## Admin
**/reload** - `Reload all configuration for the plugin.`
- usage: `/reload`
- permission: 'mess.staff.reload'

**/staff** - `Give yourself the quick-access moderation tools.`
- usage: `/staff`
- permission: 'mess.staff.utility'

**/update** - `Update the configuration if possible (Resets data)`
- usage: `/mydate`
- permission: 'mess.staff.update'