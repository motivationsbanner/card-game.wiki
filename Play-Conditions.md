Little Explanation about the isPlayable feature of cards.

* isPlayable is called whenever the player can play a card from his hand. 
* The cards inherits the isPlayable from its parent class. The return value is always true.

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

Here a list of all conditions:
* heroMaxHealth(maxHealth)
* 
* 
* 
* 
