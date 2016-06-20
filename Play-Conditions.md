Little Explanation about the isPlayable and condition feature of cards.

* isPlayable is called whenever the player can play a card from his hand. 
* The card inherits the isPlayable from its parent class. The return value is (as of now) always true.

So how can I set specific conditions?

Basically all you need in your Custom Card is the isPlayable function.
```javascript
isPlayable(c)
{
  if (super.isPlayable(c))
  {
    // your condition
  }
  return false;
}
```
Just Copy and Paste the above code into your Custom Card

How do I call a condition?
```javascript
c.conditionname(param);
```
Combine conditions or use one alone, just dont forget to return them;)

Here a list of all conditions:

***
Hero neeeds min/max health
* heroMaxHealth(maxHealth)
* heroMinHealth(minHealth)
* enemyHeroMaxHealth(maxHealth)
* enemyHeroMinHealth(minHealth)


***
Player Minion min attack
* playerMinionsMinAttack(minAttack)
* playerMeleeMinionsMinAttack(minAttack)
* playerRangeMinionsMinAttack(minAttack)

***
Player Minion max attack
* playerMinionsMaxAttack(maxAttack)
* playerMeleeMinionsMaxAttack(maxAttack)
* playerRangeMinionsMaxAttack(maxAttack)

***
Enemy Minion min attack
* enemyMinionsMinAttack(minAttack)
* enemyMeleeMinonsMinAttack(minAttack)
* enemyRangeMinonsMinAttack(minAttack)

***
Enemy Minion max attack
* enemyMinionsMaxAttack(maxAttack)
* enemyMeleeMinionsMaxAttack(maxAttack)
* enemyRangeMinionsMaxAttack(maxAttack)

***
All Minions min/max attack
* minionsMinAttack(minAttack)
* minionsMaxAttack(maxAttack)

***
Max amount of minions 
* maxAmountMinions(maxAmount)
* maxAmountMeleeMinions(maxAmount)
* maxAmountRangeMinions(maxAmount)

***
Max amount of player minions 
* maxAmountPlayerMinions(maxAmount)
* maxAmountPlayerMeleeMinions(maxAmount)
* maxAmountPlayerRangeMinions(maxAmount)

***
Max amount of enemy minions 
* maxAmountEnemyMinions(maxAmount)
* maxAmountEnemyMeleeMinions(maxAmount)
* maxAmountEnemyRangeMinions(maxAmount)

***
Min amount of minions 
* minAmountMinions(minAmount)
* minAmountMeleeMinions(minAmount)
* minAmountRangeMinions(minAmount)

***
Min amount of player minions 
* minAmountPlayerMinions(minAmount)
* minAmountPlayerMeleeMinions(minAmount)
* minAmountPlayerRangeMinions(minAmount)

***
Min amount of enemy minions 
* minAmountEnemyMinions(minAmount)
* minAmountEnemyMeleeMinions(minAmount)
* minAmountEnemyRangeMinions(minAmount)

***
Max amount of hand cards
* handMaxAmount(maxAmount)
* playerHandMaxAmount(maxAmount)
* enemyHandMaxAmount(maxAmount)

***
Min amount of hand cards
* handMinAmount(minAmount)
* playerHandMinAmount(minAmount)
* enemyHandMinAmount(minAmount)

***
Having more cards than the opponent
* enemyMoreCards()
* playerMoreCards()