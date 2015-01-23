# Card Switch Events

[Switch](#switch) | [Finish](#finish) | [Leave](#leave) | [Enter](#enter)

***

## Switch

The `onSwitch` event is called at the moment a card begins to leave the stack.

### Implementation

```javascript
CustomCardClass.prototype.onSwitch() {
  // Code to execute at beginning of switch event goes here
}
```

## Finish

The `onSwitchFinish` event is called at the moment a card has finished entering the stack.

### Implementation

```javascript
CustomCardClass.prototype.onSwitchFinish() {
  // Code to execute at end of switch event goes here
}
```

## Leave

The `onLeave` event is called at the moment a card leaves the stack, but before a new card has entered.

### Implementation

```javascript
CustomCardClass.prototype.onEnter() {
  // Code to execute while card is leaving stack
}
```

## Enter

The `onEnter` event is called at the moment a new card begins to enter the stack.

### Implementation

```javascript
CustomCardClass.prototype.onEnter() {
  // Code to execute while card is entering stack
}
```