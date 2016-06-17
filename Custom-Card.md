Tutorial on how to create a custom card!

Basic Card:
```javascript
"use strict";

var text = "Description";
var health = 1;
var attack = 1;
```
Add Melee or Range.

Melee

```javascript
var MeleeMinion = require(__dirname + '/../MeleeMinion.js');
class Classname extends MeleeMinion {
	constructor (cardType, id)
	{
		super();
		this.attack = attack;
		this.health = health;
	}
}
```


Range
```javascript
var RangeMinion = require(__dirname + '/../RangedMinion.js');
class Classname extends RangeMinion {
	constructor ()
	{
		super();
		this.attack = attack;
		this.health = health;
	}
}
```

Add export part
```javascript
Classname.nom = "Bauer"
Classname.text = text;
Classname.health = health;
Classname.attack = attack;

module.exports = Bauer;
```


Add own implementations of [Play Conditions](https://github.com/card-game-dev/card-game/wiki/Play-Conditions).

Add own implementations of [Card Action](https://github.com/card-game-dev/card-game/wiki/Card-Action).

Also give a 250x350 pixel .png of the new card named like classname.png.

Done
