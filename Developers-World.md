We also built **UncomplicatedCustomRoles** so that it would be easy and quick to use by other developers to more quickly implement a custom role system.

> [!WARNING]  
> This part of the wiki is <u>OUTDATED</u> and these informations are **WRONG** and **WON'T WORK** for UCR versions > `1.8.x`!\
> To get support about UCR APIs please ask on our Discord server inside a ticket!

## CustomRole Object
Each CustomRole is defined by an object (class) that forces the definition of various properties.<br>
The class addressed to developers is the `CustomRole`:
```csharp
    public class CustomRole : ICustomRole
    {
        public int Id { get; set; } = 1;
        public string Name { get; set; } = "Janitor";
        public string CustomInfo { get; set; } = "Clean the Light Containment Zone.";
        public string DisplayNickname { get; set; } = "D-%name%";
        public int MaxPlayers { get; set; } = 5;
        public int MinPlayers { get; set; } = 1;
        public int SpawnChance { get; set; } = 60;
        public RoleTypeId Role { get; set; } = RoleTypeId.ClassD;
        public RoleTypeId RoleAppearance { get; set; } = RoleTypeId.ClassD;
        public List<RoleTypeId> CanReplaceRoles { get; set; } = new()
        {
            RoleTypeId.ClassD
        };
        public float Health { get; set; } = 100f;
        public float MaxHealth { get; set; } = 100f;
        public float Ahp { get; set; } = 0f;
        public float HumeShield { get; set; } = 0f;
        public float MovementBoost { get; set; } = 0f;
        public List<UCREffect>? Effects { get; set; } = new();
        public bool CanEscape { get; set; } = true;
        public Vector3 Scale { get; set; } = new();
        public string SpawnBroadcast { get; set; } = "You are a <color=orange><b>Janitor</b></color>!\nClean the Light Containment Zone!";
        public ushort SpawnBroadcastDuration { get; set; } = 5;
        public string SpawnHint { get; set; } = "This is an hint shown when you spawn as a Janitor!";
        public float SpawnHintDuration { get; set; } = 3;
        public List<ItemType> Inventory { get; set; } = new()
        {
            ItemType.Flashlight,
            ItemType.KeycardJanitor
        };
        public List<uint> CustomItemsInventory { get; set; } = new();
        public Dictionary<AmmoType, ushort> Ammo { get; set; } = new()
        {
            {AmmoType.Nato9, 5 }
        };
        public SpawnLocationType Spawn { get; set; } = SpawnLocationType.RoomsSpawn;
        public List<ZoneType> SpawnZones { get; set; } = new();
        public List<RoomType> SpawnRooms { get; set; } = new()
        {
            RoomType.LczToilets
        };
        public Vector3 SpawnPosition { get; set; } = new();
        public Vector3 SpawnOffset { get; set; } = new();
        public string? RequiredPermission { get; set; } = null;
        public bool IgnoreSpawnSystem { get; set; } = false;
    }
```
> [!IMPORTANT]  
> Remember that the CustomRole class or whatever you want to call it must necessarily implement the `ICustomRole` interface!

---

## Main API Methods
This class gives you lots of useful general functions to handle players and custom roles.
```
UncomplicatedCustomRoles.API.Features.Manager
```
### `Dictionary<int, ICustomRole> GetList()`
Get a list of every `ICustomRole` registered at the moment.

### `bool HasCustomRole(Player Player)`
Controls whether a player has a custom role.

### `bool IsRegistered(int Id)`
Check whether a custom role has been successfully loaded.

### `[]ICustomRole Get(int Id)` + `ICustomRole? Get(Player Player)`
Retrieves the class of a custom role from its ID or via a player who has the role.

### `void Summon(Player Player, int Id)` + `void Summon(Player Player, ICustomRole Role)`
Spawn a player as a custom role, either through ID or class

### `void Register(ICustomRole Role)`
Register a new custom role and load in in the plugin via it's class.

### `int Count()` + `int Count(int Id)` + `int Count(ICustomRole Role)`
Get the number of players who have a custom role (in the first case) or the number of players who have a specific custom role, via it's ID or class.

### `void Unregister(int Id)` + `void Unregister(ICustomRole Role)`
Unregister a registered custom role via it's ID or class.

### `Dictionary<int, int> GetAlive()`
Get a list of every alive player with a custom role.\
The first `int` is the player Id, the second is the `ICustomRole` Id.

### `bool TryGet(Player Player, out ICustomRole? CustomRole)`
Try to get the current CustomRole of a player.

---

## Infinite Effect API Methods
This class gives you methods to handle the Infinite Effect feature of UncomplicatedCustomRoles.

### `List<IUCREffect>? List(Player Player)` + `List<IUCREffect>? List(int PlayerId)`
Get a list of every infinite `IUCREffect` of a player if it's a custom role.

### `Add(IUCREffect Effect, Player Player)` + `Add(IUCREffect Effect, int PlayerId)`
Add an infinite `IUCREffect` to a player if it's a custom role.

### `Remove(IUCREffect Effect, Player Player)` + `Remove(IUCREffect Effect, int PlayerId)`
Remove an infinite `IUCREffect` from a player if it's a custom role and if the effect is currently active.

### `CoroutineHandle Coroutine()`
Get the `CoroutineHandle` of the infinite effects coroutine.

### `void Stop()`
Stop the execution of the infinite effects coroutine.

### `bool IsRunning()`
Check if the infinite effects coroutine is currently running.

### `void Start()`
Begin the execution of the infinite effects coroutine if it's not running.

---

## Event API Methods
This class provides you with a complete event handling system, to handle events from UCR roles.

### `void Listener(UCREvents Event, Func<ICustomRoleEvent, ICustomRoleEvent> Handler, bool Prioritize = false)`
**Alias:** `RegisterListener`, `AddListener`\
Register a new event handler for every UCR role.

### `void RemoveListener(UCREvents Event, Func<ICustomRoleEvent, ICustomRoleEvent> Handler)`
**Alias:** `UnregisterListener`, `UnListen`\
Unregister a new event handler for every UCR role.

### `void ClearAllListeners()`
Remove every event handler.

### `void ClearAllListeners(UCREvents Event)`
Remove every event handler for a specific UCR event.

---

## Handling a UCR event
Handling UCR events can be very useful to create addons for UCR and customize your favourite custom roles.\

### The UCR Event handling Function
To handle a UCR event you must use a lambda `Func` that require a `ICustomRoleEvent` and must return the `ICustomRoleEvent`, edited.\
This can be an example:
```csharp
UncomplicatedCustomRoles.API.Features.Events.Listen(TriggeringTesla, (ICUstomRoleEvent Event) 
{
  if (Event.Role.Id == 5) {
    Event.IsAllowed = false;
  }
  return Event;
});
```

---

## How to register a custom role
Simple, here is the guide in steps:
1. Create a class for the custom role that implements the `ICustomRole` one
2. Register the custom role class with the [`Register`](https://github.com/FoxWorn3365/UncomplicatedCustomRoles/wiki/Developers-World#void-registericustomrole-role)
3. Summon the custom role with the [`Summon`](#void-summonplayer-player-int-id--void-summonplayer-player-icustomrole-role) method