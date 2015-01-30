# Accessing Stacks By ID

[Stacks Array](#stacks-array) | [Enabled Arrays](#enabled-arrays) |

***

## Stacks array

The `fc` class contains an associative array of Stack objects named `stacks`. Stack objects can be used to manipulate the corresponding stack of flashcards.

Example:

```javascript
// Store stack with HTML id 'unique_id' in variable 'curStack'
var curStack = fc.stacks['unique_id'];

// Flip current flashcard in curStack left
curStack.moveCard(fc.MOVEMENT.LEFT);
```

## Enabled Arrays

The `fc` class also contains arrays of Stack objects for each enabled feature.

* `tiltStacks` - List of tilt enabled stacks
* `dragStacks` - List of drag enabled stacks
* `clickStacks` - List of click enabled stacks
* `swipeStacks` - List of swipe enabled stacks
* `arrowkeyStacks` - List of arrowkey enabled stacks

```javascript

// Flip current card right in all stacks with tilting enabled
for var i in tiltStacks {
  tiltStacks[i].moveCard(fc.MOVEMENT.RIGHT);
}
```