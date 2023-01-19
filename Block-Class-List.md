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
This class adds a new interface to the block, where you can place 6 items in the upper slots and right-click the block in order to generate an output in the lower-right slot. This output is determined by Kneading recipes. Kneading recipes do not require precise numbers in order to generate an output - the system will take the appropriate amount from the 6 upper slots if possible.
A cooking pot can be placed in the lower-left slot in order to access Mixing recipes. These work similarly to vanilla meals, and DO require precise proportions. 
The `capacityLitres` attribute can be added to the block's JSON to determine how many liters of liquid can fit into each of the 6 upper slots. 
This block can be fed items from a hopper, but it will only target the upper-leftmost slot. You can lock this block to make it so only specific items can be placed into it via the hopper.
You can power this block from below with mechanical power and it will output items and meals as if it were a quern.
IMPORTANT: This block is the ONLY ONE capable of creating items with extra nutrients. This means everything from the Item Class List except the EggCrack class.

- ### BlockSaucepan
- ### BlockSpile