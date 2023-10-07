# UncomplicatedCustomRoles - Spawn Settings
With UCR you can define lots of spawn settings and conditions, let's see!

## SpawnCondition
The `SpawnCondition` defines the spawn event where this role can be spawned.<br>
There are actually three events:
- `RoundStart`
- `RespawnWave`

For example if the `SpawnCondition` is `RespawnWave` and the role type is an NTF the custom role will be automatically spawned (if `IgnoreSpawnSystem` is `false`) only when a NTF squad respawns.

## SpawnLocationType
This defines the spawning method.<br>
There are actually three values:
- `CompleteRandomSpawn`
- `ZoneSpawn`
- `RoomsSpawn`
- `PositionSpawn`
- `KeepRoleSpawn`

### CompleteRandomSpawn
This flag means that this role will be spawned in a random room of the facility.
### ZoneSpawn
This flag means that you can define one or more zone(s) where the player will spawn.<br>
The room choice is randomic.
### RoomsSpawn
You'll need to define the SpawnRooms as an array of room type IDs (for exampe `LczToilets`) and the spawn manager will pick a random item from the list and spawnt the player at that room.
### PositionSpawn
This flag means that you can define the spawn position using coordinates (x, y, z).
### KeepRoleSpawn
With this flag the CustomRole will spawn in its RoleType's position.