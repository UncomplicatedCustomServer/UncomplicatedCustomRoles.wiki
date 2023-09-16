# UncomplicatedCustomRoles - Create custom roles
This plugin is not only an API but with only this you can add custom roles to your server.<br>
In the plugin's config you should have noticied the `custom_roles` array, this contains all of your custom roles.<br>
You can add as many custom roles as you want until they've different Ids.<br>
Here an example of the configuration:
```yml
custom_roles:
  - id: 1
    name: 'Janitor'
    badge: "Janitor"
    spawn_condition: RoundStart
    max_players: 5
    spawn_chance: 50
    role: ClassD
    can_replace_roles:
    - ClassD
    healt: 100
    max_healt: 100
    ahp: 0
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
    ignore_spawn_system: false
```