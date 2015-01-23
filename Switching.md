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

* Card switch events can be applied to individual cards through HTML, but can only be changed or removed through JavaScript.