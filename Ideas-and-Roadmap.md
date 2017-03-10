## Core Ideas

* Add underground surface(s)
 * Surface is always dark 
 * Surface has custom tileset
   * Possible later: Have water on the upper layers.
 * All decoration, trees, and enemies removed.
 * Only allow specific entities to be built underground.
* Add "Elevators" to allow players to traverse up and down.
 * Make Data structure for efficient collision detection.
 * Make 'Pad' entities linked to above structure.
 * Make function to teleport player to the linked layer when they step on the pad.
* Add Subway entities
 * Underground Tracks
  * Not sure if to use new Station and Signal entities or re-use base Entities.
    * Maybe use base entities but have the ability to build them underground unlocked by tech?
 * Underground Trains (maybe use normal trains?).
 * Stretch Idea: Make train lift that transports trains between up and down.
* Item transfers
 * Simplest: Chests that transfer items inserted into them to a linked item on another surface.
 * Modified belt-to-ground that transports items down/up to a liked belt on another surface.
 * Up/Down pipes.
 * See Factorisimo for possible implementation of these.