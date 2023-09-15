# UncomplicatedCustomRoles - Create custom roles
This plugin is not only an API but with only this you can add custom roles to your server.<br>
In the plugin's config you should have noticied the `custom_roles` array, this contains all of your custom roles.<br>
You can add as many custom roles as you want until they've different Ids.<br>
Here an example of the configuration:
```yml
custom_roles:
  - id: 1
    name: Janitor
    spawn_condition: RoundStart
    spawn_chance: 20
    role: ClassD
    can_replace_roles:
      - ClassD
    spawn_broadcast: "You are a <color=orange><b>Janitor</b></color>!\nClean the Light Containment Zone!"
    spawn_broadcast_duration: 5
    inventory:
      - Flashlight
      - KeycardJanitor
    custom_items_inventory: []
    spawn: RoomsSpawn
    spawn_zones: []
    spawn_rooms:
      - LczToilets
    ignore_spawn_system: false
```