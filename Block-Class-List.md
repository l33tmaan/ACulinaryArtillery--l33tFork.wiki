- ### BlockBottle
This class makes the block capable of holding liquids. Adds the "perishRate" attribute to the block's JSON. This attribute directly affects the liquid's 'transitionableProps' - and only when it says `type:"Perish"`. The other transitions will be unaffected. 
Also adds the "bottlerackable" attribute to the block's JSON. This can be set to true in order to make the block placeable on the bottle rack.
WARNING: The bottle rack only accepts the following shapes: 
```
aculinaryartillery:block/bottle/bottle.json
aculinaryartillery:shapes/block/bottle/glassbottle.json
aculinaryartillery:shapes/block/bottle/glassbottle-1.json
aculinaryartillery:shapes/block/bottle/glassbottle-2.json
aculinaryartillery:shapes/block/bottle/glassbottle-3.json
aculinaryartillery:shapes/block/bottle/glassbottleempty.json
``` 
This is one of the bottle's limitations for now.

- ### BlockBottleRack
This class makes the block capable of holding 16 instances of the BlockBottle class, in a 4x4 grid slot system. Grid orientation changes for `bottlerackcorner` block.

- ### BlockExpandedClayOven
This class is a copy of the BlockClayOven class from the vanilla game, but is capable of processing extra nutrition.

- ### BlockMeatHooks
This class can hold up to 4 items with the `meathookable: true` attribute in their JSON. A block with this class can add the `cureRate` and `dryRate` attributes to affect how quickly this block accelerates the 'transitionableProps' property with types of `Cure` or `Dry`. Other types are unaffected.

- ### BlockMixingBowl
- ### BlockSaucepan
- ### BlockSpile