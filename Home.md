# DELVETOWN TO DO LIST

## Pathfinder
* see Down We Go implementation, maybe just straight up port it for now
* auto path following for entities
* scent map? 
* WHEN DONE: look into cycle detection for level generators. i think this just uses the pathfinder, why not

## Entity behaviours.
* tags define possible behaviours, ex. Curious, Restless, Sleepy, Aggressive, Greedy
* behaviours determine which ai mode entity is in
* aggressive mobs always attack if they can see a  target, otherwise they prowl around
* greedy look for items and gold to hoard? Maybe run away from attackers?
* Sleepy sits around until awoken by nearby idiots
* you get the idea.

## More UI work
* Scrollable menu selection element (for main menu)
* Better support for multi-line and wrapped text
* Border styles, colouring, animations (onHover???)
* ProgressBar element (for nice hp/mana bar kind of thing)
* Finally decide on a screensize/ui layout?
* Half-width text? Is this worth doing in this game? maybe...
* Start working on a custom tileset (DF one is getting old)

## Items
* equipment, consumables, use-on-pickup items (think of a good word for this)
* enemies can use items if smart/strong enough (maybe they'll have stat requirements that are respected by both player and mob)
* TODO FIRST: doomRL style health globes, so the game is actually beatable

## Maps
* Get support for tile variants working, spruce up the place bit
* Generic dungeon generator

## Core Engine Stuff
* explore multithreading, offloading the renderer to another thread (hopefully don't have to mutex the console up but you never know)
* get mouse events working, for easy selecting of tiles/entities for use by the debug console (at first)
* setting RNG seed for reproducibility. (do i have to implement my own RNG for this? hmmmm)

