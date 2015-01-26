# Card Switch Events

[Switching](#switching) | [Finishing](#finishing) | [Entering](#entering) | [Leaving](#leaving) | [Notes](#notes)

***

## Switching

The `onSwitch` event is called at the moment a card begins to leave the stack.

### Implementation

```javascript
CustomCardClass.prototype.onSwitch() {
  // Code to execute at beginning of switch event goes here
}
```

OR

```html
<div id='unique_id' class='fc_container' fc-onSwitch="customSwitchFunction">
  <!-- Stack content -->
</div>
```

## Finishing

The `onSwitchFinish` event is called at the moment a card has finished entering the stack.

### Implementation

```javascript
CustomCardClass.prototype.onSwitchFinish() {
  // Code to execute at end of switch event goes here
}
```

OR

```html
<div id='unique_id' class='fc_container' fc-onSwitchFinish="customFinishFunction">
  <!-- Stack content -->
</div>
```

## Entering

The `onEnter` event is called at the moment a new card begins to enter the stack.

### Implementation

```javascript
CustomCardClass.prototype.onEnter() {
  // Code to execute while card is entering stack
}
```

OR

```html
<div id='unique_id' class='fc_container' fc-onEnter="customEnterFunction">
  <!-- Stack content -->
</div>
```

## Leaving

The `onLeave` event is called at the moment a card leaves the stack, but before a new card has entered.

### Implementation

```javascript
CustomCardClass.prototype.onLeave() {
  // Code to execute while card is leaving stack
}
```

OR

```html
<div id='unique_id' class='fc_container' fc-onLeave="customLeaveFunction">
  <!-- Stack content -->
</div>
```

## Notes

* Only HTML attributes can assign card switch events to entire stacks.
* Both HTML attributes and JavaScript can assign card switch events to individual cards, but only JavaScript can change or remove them.
* In cases where both a stack and an individual card within in it have their own switch events, the flip event of the card is handled immediately before the stack's.
* Card switch events are handled in the following order:
 * onSwitch
 * onSwitchLeave
 * onSwitchEnter
 * onSwitchFinish