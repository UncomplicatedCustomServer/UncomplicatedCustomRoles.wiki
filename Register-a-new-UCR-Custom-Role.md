# How to: Register a new UCR Custom Role
This plugin is born as API to facilitate the creation of custom roles in a easy way, here is how you can do it:

## 1 - First: create a role class that implements the interface `UncomplicatedCustomRoles.Structures.ICustomRole`.
Here an example:
```csharp
using Exiled.API.Enums;
using PlayerRoles;
using System.Collections.Generic;

using UncomplicatedCustomRoles.Structures;

namespace YourPlugin.Elements
{
    public class CustomRole : ICustomRole
    {
        public int Id { get; set; } = 1;
        public string Name { get; set; } = "Janitor";
        public SpawnCondition SpawnCondition { get; set; } = SpawnCondition.RoundStart;
        public int SpawnChance { get; set; } = 60;
        public RoleTypeId Role { get; set; } = RoleTypeId.ClassD;
        public List<RoleTypeId> CanReplaceRoles { get; set; } = new()
        {
            RoleTypeId.ClassD
        };
        public string SpawnBroadcast { get; set; } = "You are a <color=orange><b>Janitor</b></color>!\nClean the Light Containment Zone!";
        public ushort SpawnBroadcastDuration { get; set; } = 5;
        public List<ItemType> Inventory { get; set; } = new()
        {
            ItemType.Flashlight,
            ItemType.KeycardJanitor
        };
        public List<uint> CustomItemsInventory { get; set; } = new();
        public SpawnType Spawn { get; set; } = SpawnType.RoomsSpawn;
        public List<ZoneType> SpawnZones { get; set; } = new();
        public List<RoomType> SpawnRooms { get; set; } = new()
        {
            RoomType.LczToilets
        };
        public bool IgnoreSpawnSystem { get; set; } = false;
    }
}
```
> **Note**
> The `Id` field must be unique!

## 2 - Second: register the role in the `OnEnable()` method
You must register the class as CustomRole inside your `OnEnable()` using our APIs.<br>
Here an example:
```c#
using UCRAPI = UncomplicatedCustomRoles.API.Manager;
// .. code ..
  public override void OnEnable() {
     UCRAPI.Register(CustomRole)
  }
```
And... done!<br>
Your custom role is successfully registered and ready to use.

## SpawnSystem
**UncomplicatedCustomRoles** have an internal spawn system that you can bypass by set as `true` the `IgnoreSpawnSystem`, with this way this role will never be spawned and you can spawn it by yourself using your plugin.<br>
Here an example with our APIs
```csharp
using UCRAPI = UncomplicatedCustomRoles.API.Manager;
// .. code ..
  public void OnSpawning(SpawningEventArgs Event) {
    UCRAPI.Summon(Event.Player, 1); // 1 is the Id of the role!
  }
```

## Checking if the player is a custom role
Our APIs implements a method that permit you to know if a player is actually a UCR custom role or not:
```csharp
using UCRAPI = UncomplicatedCustomRoles.API.Manager;
// .. code ..

  if (UCRAPI.HasCustomRole(Player)) {
    // .. code ..
  }
  // .. code ..
```
```