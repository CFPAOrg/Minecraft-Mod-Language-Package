```json
{
  "title": "Props",
  "icon": "trickster:top_hat"
}
```

These ploys allow one to move blocks and items around in a stylish fashion. 
These objects don't have much function other than adding a flourish to your spells.


Props are valid [Containers](*trickster:tricks/distortions_stratagems/inventory).

;;;;;

#<trickster:trick id="lunatrick:create_item_prop" cost="distance * 0.5G" />

Makes an item prop at the given position out of the item in the slot provided, or one matching the provided type from the casters inventory.

;;;;;

#<trickster:trick id="lunatrick:create_block_prop" cost="distance * 0.5G or max(hardness * 1G, 8G)" />

Makes a block prop at the given position out of the item in the slot provided, one matching the provided type from the casters inventory, or the existing block at the given position.

;;;;;

#<trickster:trick id="lunatrick:set_prop_position" cost="distance^2 * 0.5G" />

Moves a prop to the given location, with cost compounding the same way as [Kinetic Ploy](*trickster:tricks/ploys/entity@trick&trickster:add_velocity#1).

;;;;;

#<trickster:trick id="lunatrick:set_prop_basis" />

A complex trick able to set the orientation, scale, and shearing of a prop.

;;;;;

If given one vector, will rotate the prop to face the direction and scale it uniformly to the vector's magnitude. It will try to remain right-side up.
If given three vectors, will set the *basis* of the prop, with the 3 vectors being the z, y, and x columns. The details of this are outside the scope of this material, and should be sought elsewhere.
Two vectors will be treated as the z and y for the previous case, while being used to infer the x vector.