# UncomplicatedCustomRoles - Create custom roles
This plugin is not only an API but with only this you can add custom roles to your server.<br>
In the plugin's config you should have noticied the `custom_roles` array, this contains all of your custom roles.<br>
You can add as many custom roles as you want until they've different Ids.<br>
Here an example of the configuration:
```yml
custom_roles:
  - id: 1
    name: 'Janitor'
    custom_info: 'Clean the Light Containment Zone.'
    spawn_condition: RoundStart
    max_players: 5
    min_players: 1
    spawn_chance: 100
    role: ClassD
    role_appearance: ClassD
    can_replace_roles:
    - ClassD
    health: 100
    max_health: 100
    ahp: 0
    hume_shield: 0
    effects:
    - effect_type: Scp207
      duration: 10
      intensity: 255
    scale:
      x: 0
      y: 0
      z: 0
    spawn_broadcast: |-
      You are a <color=orange><b>Janitor</b></color>!
      Clean the Light Containment Zone!
    spawn_broadcast_duration: 5
    inventory:
    - Flashlight
    - KeycardJanitor
    custom_items_inventory: []
    ammo:
      Nato9: 5
    spawn: RoomsSpawn
    spawn_zones: []
    spawn_rooms:
    - LczToilets
    spawn_position:
      x: 0
      y: 0
      z: 0
    spawn_offset:
      x: 0
      y: 0
      z: 0
    ignore_spawn_system: false
```
Let's analyze every element!

## `int id`
The Id to indentify the role, the plugin will refer to the custom role with this Id so it must be unique.
## `string name`
The name of the custom role, it will appear under the player name
## `[enum]SpawnCondition spawn_condition`
Define the spawn condition for this role, please see the [Spawn Condition Wiki](https://github.com/FoxWorn3365/UncomplicatedCustomRoles/wiki/Spawn-settings#spawncondition)
## `int max_players`
The max number of players that can be spawned with this role
## `int spawn_chance`
Defines the spawn chance for this role in percentage, 0 is never and 100 is always
## `[enum]RoleTypeId role`
Defines the role that this custom role will be spawned as
## `List<[enum]RoleTypeId> can_replace_roles`
Defines the roles that can be replaced by this custom role.<br>
For example if the list contains only `NtfPrivate` a `NtfCaptain` won't never be this role
## `float healt`
The healt of the player
## `float max_healt`
The max healt, equals to `healt` by default
## `float hp`
The artificial hp (AHP) that will be given to the player when spawned
## `float hume_shield`
Set the max hume shield that the custom role can have
## `List<UCREffect> effects`
Add effects to a role:
 - `effect_type`: the effect type;
 - `duration`: the effect duration;
 - `intensity`: the effect intensity;
## `Vector3 scale`
Set the player scale. y is the height.
## `string spawn_broadcast`
This broadcast will be showed to the player when spawn as this custom role
## `ushort spawn_broadcast_duration`
Defines for how long the broadcast will be shown
## `List<[enum]ItemTypeId> inventory`
A list of all of the items that will be given to the player when spawn as this custom class
## `List<int> custom_items_inventory`
A list of all CustomItems IDs that will be given to the player when spawn as this custom class
## `Dictionary<[enum]AmmoType, int> ammo`
A list of all ammos that will be given to the player when spawn as this custom class
## `[enum]SpawnLocationType spawn`
Define the spawn location type, read more [here](https://github.com/FoxWorn3365/UncomplicatedCustomRoles/wiki/Spawn-settings#spawnlocationtype)
## `List<[enum]ZoneType> spawn_zones`
Define a list of zones that will be the spawnpoint for the role if `spawn` is `ZoneSpawn`. The choice is randomic.
## `List<[enum]RoomTypeId> spawn_rooms`
Define a list of rooms that will be the spawnpoint for the role if `spawn` is `RoomsSpawn`. The choice is randomic.
## `Vector3 spawn_position`
Define the spawn position by x, y and z if `spawn` is `PositionSpawn`.
## `Vector3 spawn_offset`
Change the spawn coordinates by adding or removing.<br>Available only for these [SpawnSettings](Spawn-settings): `RoomsSpawn`.
## `bool ignore_spawn_system`
If `true` the internal spawn system of UCR won't consider this role.<br>
So, it won't be spawned by UCR!