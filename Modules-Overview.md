Going to riff here and see what I come up with as far as what I ideally need for each.

## Vulnerable
`susceptible to physical or emotional attack or harm.`
**The intent of this module is to emulate a traditional hitpoint value system.**

This module has responsibility for holding hitpoint values and ensuring that the correct bounds are never exceeded unless otherwise specified for 'overhealing' and/or 'negative hp' values. It will be built with this in mind as will have functionality that emulates these scenarios. I think having common vernacular like 'heal_for', 'dead?' and the built-in anti-overflow systems with those checks might still merit having this be its own module? I'll need to think about it a little more. 

It could be that I integrate this with the Resourcable module itself and this becomes an interface for those attributes. Utility methods, basically. I could also do one for basic mana systems as a strong default, as the logic would be pretty much the same.

## Imbibable
`to absorb or assimilate (ideas or knowledge).`
**The intent of this module is to provide a traditional experience (exp) system.**

This module has responsibility for tracking and updating exp values. Will take an exp table and provide functionality to allow for level-ups and skill gain. Qualifiable might be a dependency. We'll see how the planning goes for that. 

## Storable
`to be capable of being stored for considerable time without loss of freshness or usability`
**The intent of this module is to provide inventory systems**

Being able to carry items around is a pretty key part of any game. This is the module to allow for that and will include sorting options.

## Resourcable
`to be able to derive power from a resource`
**The intent of this module is to provide resource systems like mana, rage, or combo points.**

This is what defines the resource systems for the game as they pertain to entity-specific functionality. This might even work for Vulnerable, as the logic should be more-or-less the same to be honest. 

## Statusable
`there is no good definition for this - to be able to have status effects applied`
**The intent of this module is to allow for status effects to be given.**

Being able to buff and debuff actors in the context of a game is another core feature. This module will include the ability to have statuses, which will be stored and pulled from a single array, and will be sortable much like Storable things are. The main use for this module is to help manage things like duration, values, and will define multiple popular strategies for dealing with statuses.

A few good examples of this would be default for different status progression and application types:

Static - Sets a certain attribute to the given value. A good example would be getting paralyzed in Pokemon, as it halves your speed. This would half your speed until removed or the status expires.

Linear - Does something every so often. Using another Pokemon example, this is like when you get poisoned or burned. You take damage every turn you are in a battle, but the base damage modifier is flat making it the same every time. This would also work for something like Regen in Final Fantasy where you heal for a certain amount every time a certain amount of time passes in the game.

Compounding - Does something, but every time it takes effect, it modifies the current output value based on the previous output value. In Pokemon, Toxic is different from Poison in that it compounds each turn. This makes it deal some factor of exponentiated damage over time. Another example might be an attack like Fury Cutter that gains base damage if it's used in succession. These will take a `compounding_factor` proc that lets you calculate it, but will also come with a standard library of procs that you can use for quick functionality. 

## Temporable
`the ability to relate to time.`

**The intent of this module is to provide turn-based actions.**

This can be applied in many contexts, but the most readily available one is in turn-based combat situations. It helps keep track of where everything is at in reference to the emulated 'time' in game state. I don't expect this to be a true drop-in for real-time events. 

_Developer Note: I think that using the Command pattern would be super powerful here. It would definitely help with debugging. Statusable might have an optional dependency on this, but I can probably just set up a generalized interface or blocks to help control some of this in the `tick` method or something. _

## Consumable
`the ability to be a commodity that is intended to be used`

**The intent of this module is to allow for things like food and potions that affect stats and statuses to be present.**

I mean... everyone needs food and potions and stuff, right? 

## Qualifiable
For stats that are not hp-based. Int, Str, Wis, Crit Rate, hit rate, etc

## Impressable
Probably going to be for mental state?

## Event Viewer
Probably need to make a plugin event viewer that just inflects actions from each module. Any time something happens, it tracks it if it's part of the Adjective ecosystem. Not sure how this will be designed, but it'll probably just be an array of state from the included modules or something. Not exactly sure...