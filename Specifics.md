# UncomplicatedCustomRoles - Specifics
This page contains all the noteworthy specifications

## Placeholders for the Display Nickname
Well yes, to make it cooler, we decided to integrate placeholders so that the user's nickname can be changed in a better way according to the role.<br>
Remember, to prevent this from being applied put the field to `null`!
- `%name%` -> The player real nickname
- `%dnumber%` -> A random integer between 1000 and 9999 for D numbers
- `%o5number%` -> A random integer between 1 and 10 for O5 numbers
### Example:
```yaml
display_nickname: 'Dr. %name%'
```
Result: **Dr. FoxWorn3365**


## Vector3 notation for External Custom Roles
Any role that is created and saved in an external file other than the general configuration is automatically recognized by the plugin as an `ExternalCustomRole` and is loaded in a specific way.<br>
This is because the vectors here are not `object Vector3` but are simple strings with the following notation:
```
"x, y, z"
```
so
```csharp
string Coords = "1, 1.5, 5";
// IS EQUAL TO
Vector3 Coords = new(1, 1.5, 5);
```

## Display Nickname support multiple names
Now you can decide multiple names for the `display_nickname` by splitting each name with `, ` and the plugin will randomly choose one.\
Here an example:
```yaml
display_nickname: 'Dr. Fox, Max the cat, UWU, no wayyy'
```

## Defining the spawn location with SpawnLocationType
The plugin, having a full customization perspective provides a wide choice for spawn location.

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


## EXILED Enums
Many enums are not defined by us but by EXILED, so please take a look at these:
- [ZoneType](https://discord.com/channels/656673194693885975/1081925485518409738)
- [RoomType](https://discord.com/channels/656673194693885975/1081925714569338941)
- [ItemType](https://discord.com/channels/656673194693885975/1146583792652398685/1146583792652398685)
- [AmmoType](https://discord.com/channels/656673194693885975/1146583792652398685/1146585039027581041)
- [EffectType](https://discord.com/channels/656673194693885975/1172647045237067788)
- [RoleType](https://discord.com/channels/656673194693885975/1168331896187519086/1168331896187519086)


## The UCR Effect object
UncomplicatedCustomRoles, to make its job easier uses a custom object for defining the effects that are given to a role.
Illustrated below:
### C#
Yeah, you can understand nothing here :D
```csharp
        public abstract EffectType EffectType { get; set; }
        public abstract float Duration { get; set; }
        public abstract byte Intensity { get; set; }
        public abstract bool Removable { get; set; }
```
### YAML
Here you should understand :/
```yaml
  duration: 5,
  effect_type: Bleeding,
  intensity: 1
  removable: true
```
The `effect` property of UCR is an array so you can add how much effect as you want.
\
\
As **v1.6.7** to have infinite effect(s) you must put the `duration` to a value less than `0` (for example `-1`).\
The `removable` param, which is effective only for infinite effects, let you choose if `SCP-500` can clear or not the effect

## The big YAML dilemma
You probably happened to have an incredible 2000-line error due to the YAML parser finding something it doesn't like and then breaking down.<br>
To locate the error so you scramble online to put the YAML into a validator and what does it say? **YAML is Valid**<br>
Wtf?<br><br>
I'll explain, the validator doesn't check the types of each variable, EXILED does and it gets upset if you get something wrong so you might have put a `float` instead of an `int`, who knows.

## UCS Domination System
The plugin includes an automatic feature for statistical purposes that sends a request (ping) to our servers to register it as a UCS family plugin owner.\
The following data is transmitted in the request:
- Your server IPv4 and port (the IPv4 by the request itself, the port by a GET param)
- The UCR version that you're using
- The number of cores that your server have

The data are saved according to the planned European regulations (GDPR) and it is possible at any time to access them, request rectification, deletion or portability by writing to me on Discord!

> [!TIP]  
> To disable this function, create a file named `.nohttp` in the `UncomplicatedCustomRoles` folder!

## UCS Internal Event System
UncomplicatedCustomRoles has an internal event management system to allow the integration of new features via add-ons.\
Here a list of every UCR existing event:
```
    Spawned
    Dying
    UsingItem
    CancellingUsingItem
    SpawningRagdoll
    ActivatingWarheadPanel
    ActivatingWorkstation
    DeactivatingWorkstation
    Hurting
    DroppingItem
    PickingUpItem
    Handcuffing
    RemovingHandcuffs
    Escaping
    IntercomSpeaking
    Shooting
    EnteringPocketDimension
    EscapingPocketDimension
    EnteringKillerCollision
    ReloadingWeapon
    ChangingItem
    InteractingDoor
    InteractingElevator
    InteractingLocker
    TriggeringTesla
    OpeningGenerator
    ClosingGenerator
    ActivatingGenerator
    StoppingGenerator
    UsingRadioBattery
    UsingMicroHIDEnergy
    DroppingAmmo
    FlippingCoin
    VoiceChatting
    MakingNoise
    Jumping
    Transmitting
    TogglingRadio
    SearchingPickup
    DamagingWindow
    KillingPlayer
    EnteringEnvironmentalHazard
    StayingOnEnvironmentalHazard
    ExitingEnvironmentalHazard
```

## Role After Escape
From `v1.8.0` you'll be able to choose the role of the player after escaping.\
To ensure maximum customization, we implemented a system for role decision after escaping with a special notation.\
```yaml
role_after_escape: 'XX:Id'
```
`XX` -> It is used to indicate whether you want to indicate a basic SCP:SL role or a custom role created with the plugin. `IR` stands for "Internal Role" so a basis SCP:SL role, `CR` stands for "Custom Role" so a role created with the plugin.
`Id` -> The `int` Id (or `RoleTypeId`) of the role.

```yaml
role_after_escape: 'IR:0'         # Will spawn the internal role with the Id 0, so SCP-173.
role_after_escape: 'IR:Scp173'    # Will spawn the internal role with the RoleTypeId Scp173, so SCP-173.
role_after_escape: 'CR:1'         # Will spawn the custom role with the Id 1, so for example Janitor.
```