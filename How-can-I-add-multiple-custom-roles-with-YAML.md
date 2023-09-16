# UncomplicatedCustomRoles - How can I add multiple custom roles with YAML
The `custom_roles` element in the wiki is a `List<ICustomRoles>` of if you prefer an array, so you can do this:
```yaml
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
  - id: 2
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
  - id: 3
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
  - id: 4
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
Anyways remeber to set the Id to a different number for each role!