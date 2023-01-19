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
Items that are placed on these hooks can be edited via their meatHookTransform attribute, like so:
```
meatHookTransform: {
	translation: { x: 0.0, y: 0.43, z: -0.215 },
	rotation: { x: -93, y: 45, z: 180 },
	origin: { x: 0.5, y: 0, z: 0.5 },
	scale: 0.6
},
```

- ### BlockMixingBowl
This class adds a new interface to the block, where you can place 6 items in the upper slots and right-click the block in order to generate an output in the lower-right slot. This output is determined by Kneading recipes. Kneading recipes do not require precise numbers in order to generate an output - the system will take the appropriate amount from the 6 upper slots if possible. These slots accept liquid and non-liquid items.
A cooking pot can be placed in the lower-left slot in order to access Mixing recipes. These work similarly to vanilla meals, and DO require precise proportions. 
The `capacityLitres` attribute can be added to the block's JSON to determine how many liters of liquid can fit into each of the 6 upper slots. 
This block can be fed items from a hopper, but it will only target the upper-leftmost slot. You can lock this block to make it so only specific items can be placed into it via the hopper.
You can power this block from below with mechanical power and it will output items and meals as if it were a quern.
IMPORTANT: This block is the ONLY ONE capable of creating items with extra nutrients. This means everything from the Item Class List except the EggCrack class.

- ### BlockSaucepan
This class adds a new interface to the block, where you can place 4 items in the upper slot and 'cook' them to simulate boiling. These slots accept liquid and non-liquid items. The block can also store liquids like a bucket.
This block checks for Simmer recipes in order to output items. 
You can CTRL+right click this block to seal it with a lid, boosting the perish timer of the liquid inside similarly to a bottle.
Adds the following attributes to the block's JSON for use (feel free to change the values):
```
lidSound: "game:sounds/block/planks",             _(what sound is played when placing a lid)_
canSeal: true,                                    _(allows you to place a lid with CTRL+ right click)_
lidPerishRate: 0.9,                               _(applies this rate multiplier to the liquid inside this block but ONLY when it is sealed with a lid)_
maxTemperature: 900,                              _(how hot can the block get during cooking)_
maxFillLevel: 8,                                  _(related to liquid visual display)_ 
maxContainerSlotStackSize: 20,                    _(how many items can fit in 1 slot)_
cookingSlotCapacityLitres: 20,                    _(how many liters of liquid can fit in 1 slot)_
liquidcontainer: true,                            _(allows this item to hold liquids like a bucket)_
capacityLitres: 20                                _(how many litres of liquid this block can store like a bucket)_
```

- ### BlockSpile