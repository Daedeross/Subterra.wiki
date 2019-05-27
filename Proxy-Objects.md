SubTerra tracks its entities and other entities of concern by wrapping them in proxy objects that point to one or more entities and contain additional properties used by SubTerra.

## Layer
Represents a vertical layer of play.
* `index` : The index of this layer. The "Top" layer always represents **nauvis** and has an index of 1, with deeper layers increasing in index.
* `layer_above` : Reference to the layer that is above this one. _nil_ if it is the top layer.
* `layer_below` : Reference to the layer that is below this one. _nil_ if it is the bottom layer.
* `telepads` : Quadtree containing proxies to all the telepads that are on this layer.
* `pad_ghosts` : Quadtree containing proxies to all the ghosts of telepads that are on this layer.
* `belt_ghosts` : Quadtree containing proxies to all the ghosts of belt-elevators that are on this layer.
* `power_ghosts` : Quadtree containing proxies to all the ghosts of power-converters that are on this layer.

## Player Proxy
* `name` : They player's name.
* `index` : They player_index in the game.
* `player` : The LuaPlayer instance this is a proxy for.
* `on_pad` : The unit number of the telepad the player is currently on, or nil. Used to prevent players from continually swapping surfaces when standing still on a pad.
* `draw_surfaces` : Compact table of the surfaces that should be scanned and drawn for the player. Used when holding an item that builds 'bridge' entities between levels (belt-elevators, telepads, power-converters). _nil_ if not holding such an item.
* `current_level` : The numeric index of the current SubTerra layer the player is on. _nil_ if not on a SubTerra surface or if `draw_surfaces` (above) is nil.

## Belt Proxy
* `input` : The input LuaEntity.
* `output` : The output LuaEntity.
* `target_layer` : The Layer (above) that output of this belt is on.
* `in_line1` : The first LuaTransportLine of the input.
* `in_line2` : The second LuaTransportLine of the input.
* `out_line1` : The first LuaTransportLine of the output.
* `out_line2` : The second LuaTransportLine of the output.
* `rotated_last` : True if the last time a player rotated the belt, it actually rotated. False if it swapped direction instead.

## Power Proxy

## Radar Proxy