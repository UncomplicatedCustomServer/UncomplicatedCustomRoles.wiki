# UncomplicatedCustomRoles - Commands
We provide you with some commands to help with the management.

> [!IMPORTANT]  
> These commands must be executed on the RemoteAdmin interface!

## Spawn a player with a custom UCR role
Syntax:
```
ucrspawn (Player Username / ID) (Role ID)
```
Example:
```
ucrspawn 5 1
```
Permission required:
```
ucr.spawn
```
## Get all of the registered custom roles
Syntax:
```
ucrlist
```
Permission required:
```
ucr.list
```
## Check if one or more player are a custom role
Syntax:
```
ucrrole (Player ID or null)
```
Permission required:
```
ucr.role
```
If you want to check a specific player put the `Player ID or Nickname` arg, but if you want to check every player in the server just leave it without any arg!

## Get the "Server Owner" role on Discord
Syntax:
```
ucrowner (Discord ID)
```
Permission required:
```
ucr.owner
```