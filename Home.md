# Permissions

CommandSpy supports [LuckPerms](https://luckperms.net/download).
If the mod is loaded, `logToOps` will be redundant - instead, mod will check if players
have the permission to receive info about commands being executed.

* `commandspy.log.command_blocks` -> this player will receive info of command blocks executing the command
* `commandspy.log.signs` -> this player will receive info of signs executing the command
* `commandspy.log.players` -> this player will receive info of players executing the command