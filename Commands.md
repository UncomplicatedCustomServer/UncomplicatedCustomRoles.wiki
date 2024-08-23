# UncomplicatedCustomRoles - Commands
Here you can access a list of every existing command.

> [!IMPORTANT]  
> Every command listed here is under the `ucr` parent command.\
> They are only available from the **Remote Admin**.


| Name | Subcommands | Args | Required permission | Description | Note |
|---|---|---|---|---|---|
| `list` | | | `ucr.list` | List all registered Custom Roles | |
| `owner` | | `<Discord user Id>` | `ucr.owner` | Get the 'Server Owner' role on our Discord server | |
| `role` | | `(Player Id)` | `ucr.role` | List all players with a Custom Role or see a player's Custom Role | |
| `spawn` | | `<Player Id> <Custom Role Id>` | `ucr.spawn` | Spawn a player as a Custom Role | |
| `reload` | | | `ucr.reload` | Reload every loaded Custom Role and search for new ones | You can't remove custom roles |
| `spawnpoint` | `list, create, delete, goto, sync, migrate, download, ip` | *variables* | `ucr.spawnpoint` | `Manage the UCR spawnpoints` | |
| `generate` | | `<File Name> (Server port)` | `ucr.generate` | Generate another default Custom Role inside a given file, creating it | |
| `show` | | `<Custom Role Id>` | `ucr.show` | Show a specific Custom Role if loaded | |


## The `ucrlogs` command
From your **server console** it's possible to use the `ucrlogs` command: it will share your UCR logs and your Custom Roles to the developers, in order to help them address some bug for a bugfix.\
These data will be shared with us:
- Your server IPv4/IPv6
- Your server port
- Your EXILED version
- Your UCR version
- Every loaded Custom Role
- Every log message sent by UCR
These data are very sensitive: for that reason you'll have to give to the developer(s) the `Log Id` (sent by the console) and then they'll have to authenticate themselves before accessing the informations.
> [!NOTE]  
> This command is **madatory** to execute when reporting a bug!