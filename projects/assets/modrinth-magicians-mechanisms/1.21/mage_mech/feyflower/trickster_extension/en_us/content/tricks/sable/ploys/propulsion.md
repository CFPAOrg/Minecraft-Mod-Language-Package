```json
{
  "title": "Propulsion",
  "icon": "minecraft:soul_campfire"
  
}
```

Here are the simplest ways to affect Detached Structures.


These ploys only work on [Spell Constructs](*trickster:items/infrastructure/spell_construct), 
as they affect the structure the caster is a part of.

;;;;;

#<trickster:trick id="mage_mech:impulse" cost="(length^2 + speed * length) * 8G" />

Propels air to impulse the Detached Structure with the given vector. Loses efficiency with speed, and is scaled by air pressure.

;;;;;

#<trickster:trick id="mage_mech:push" cost="(length^2 + rel_speed * length) * 8G" />

Pushes off of the Structure containing the first argument with the second as the impulse. Loses efficiency with *relative* speed, but effect falls off with distance.
