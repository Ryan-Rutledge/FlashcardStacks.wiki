# Card Switch Events

[Switching](#switching) | [Finishing](#finishing) | [Entering](#entering) | [Leaving](#leaving) | [Notes](#notes)

***

## Switch Events

Switch events are methods executed during key moments of flipping from one card in a stack to another. These methods can be assigned in JavaScript, or by seting the `fc-on[switch-event]` attribute in the `fc_container` class.

* All switch event methods are sent the flashcard's Stack object as a parameter
* Card switch events are handled in the following order:
 * onSwitch
 * onSwitchLeave
 * onSwitchEnter
 * onSwitchFinish

#### Example

```html
 <!-- Call customFinishFunction(stack) every time this stack switches cards -->
<div id='unique_id' class='fc_container' fc-onSwitchFinish="customFinishFunction">
  <!-- Stack content -->
</div>
```

## Switching

### `fc-onSwitch`

Called at the moment a card begins to leave the stack.

#### Example

```javascript
CustomCardClass.prototype.onSwitch(stack) {
  // Code to execute at beginning of switch event goes here
}
```

## Finishing

### `fc-onSwitchFinish`

Called at the moment a card has finished entering the stack.

#### Example

```javascript
CustomCardClass.prototype.onSwitchFinish(stack) {
  // Code to execute at end of switch event goes here
}
```

## Entering

### `fc-onEnter`

The `onEnter` event is called at the moment a new card begins to enter the stack.

#### Example

```javascript
CustomCardClass.prototype.onEnter(stack) {
  // Code to execute while card is entering stack
}
```


## Leaving

### `fc-onLeave`

The `onLeave` event is called at the moment a card leaves the stack, but before a new card has entered.

#### Example

```javascript
CustomCardClass.prototype.onLeave(stack) {
  // Code to execute while card is leaving stack
}
```

## Notes

* Only HTML attributes can assign card switch events to entire stacks.
* Both HTML attributes and JavaScript can assign card switch events to individual cards, but only JavaScript can change or remove them.
* In cases where both a stack and an individual card within in it have their own switch events, the equivalent switch event of the card is handled immediately before the stack's.