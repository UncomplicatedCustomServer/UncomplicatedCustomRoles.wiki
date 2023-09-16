# UncomplicatedCustomRoles - API Documentation
Last update of the APIs system: [`v1.0.4`](https://github.com/FoxWorn3365/UncomplicatedCustomRoles/releases/tag/v1.0.4)<br><br>
Here are listed all methods of our APIs and a short description.<br><br>
The class is `UncomplicatedCustomRoles.API.Features.Manager`

## `Dictionary<int, [enum]ICustomRole> GetList()`
Return a complete list of all custom roles registered.
## `bool HasCustomRole(Player Player)`
Check if a player is actually a UCR custom role.
## `bool IsRegistered(int Id)`
Check if a custom role with the Id Id is registered.
## `int? Get(Player Player)`
Get the custom role Id of the player if `HasCustomRole(Player Player)` is true, otherwise `null` is returned.
## `ICustomRole? Get(int Id)`
Get the custom role element by it's Id if `IsRegistered(int Id)` is true, otherwise `null` is returned.
## `void Summon(Player Player, int Id)`
Summon a player as a specified custom role if exists.
## `void Register(ICustomRole CustomRole)`
Register a new custom role, see more [here](https://github.com/FoxWorn3365/UncomplicatedCustomRoles/wiki/Register-a-new-UCR-Custom-Role)