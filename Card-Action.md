Add this function to your class. This gets called whenever this card activates (attacks a target).
```javascript
activate (target, manipulator)
{
	manipulator.attack(this, target);
}
```

The manipulator has these options:
* attack(attacker, defender)
 * Param: Card, Card
 * This is what it without a specific implementation does.

* doDmg(target, damage)
 * Param: Card, Integer

* dmgHero(tar, damage)
 * Param: [pos](https://github.com/card-game-dev/card-game/blob/master/doc/fieldPos.md), Integer

* kill(target)
 * Param: Card


