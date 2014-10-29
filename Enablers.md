# Enabling Features

[Arrow Keys](#arrow-keys) | [Clicking](#clicking) | [Dragging](#dragging) | [Swiping](#swiping) | [Tilting](#tilting) | [Notes](#notes)

***

## Arrow Keys

Arrow keys are enabled by adding the `fc-enableArrowkeys` attribute to a `fc_container` class.

### Implementation

```html
  <div id="unique_id" class="fc_container" fc-enableArrowkeys>
    <!-- The cards in this stack will react to arrow keys -->
  </div>
```

### Effects

* Up key press - moves down the stack.
* Down key press - moves up the stack.
* Right key press - flips the current card over to the right.
* Left key press - flips the current card over to the left.

<br />
## Clicking

Clicking is enabled by adding the `fc-click` attribute to the `fc_container` class.

### Implementation

```html
  <div id="unique_id" class="fc_container" fc-enableArrowkeys>
    <!-- The cards in this stack will react to mouse clicks -->
  </div>
```

### Effects

* Cards in stack will flip over when clicked


<br />
## Dragging

Mouse dragging is enabled by adding the `fc-drag` attribute to the `fc_container` class.

### Implementation

```html
  <div id="unique_id" class="fc_container" fc-drag>
    <!-- The cards in this stack will react to mouse dragging -->
  </div>
```

### Effects

* Dragging upwards moves down the stack.
* Dragging downwards moves up the stack.
* Dragging right flips the current card over to the right.
* Dragging left flips the current card over to the left.


<br />
## Swiping

Touch swiping is enabled by adding the `fc-swipe` attribute to the `fc_container` class.

### Implementation

```html
  <div id="unique_id" class="fc_container" fc-swipe>
    <!-- The cards in this stack will react to touchscreen swiping -->
  </div>
```

### Effects

* Swiping upwards moves down the stack.
* Swiping downwards moves up the stack.
* Swiping right flips the current card over to the right.
* Swiping left flips the current card over to the left.


<br />
## Tilting

Indicative tilting is enabled by adding the `fc-tilt` attribute to the `fc_container` class.

### Implementation

```html
  <div id="unique_id" class="fc_container" fc-tilt>
    <!-- The cards in this stack will tilt while being swiped or dragged -->
  </div>
```

### Effects

* Card will tilt left or right, or move slightly up or down while being swiped/dragged to indicate that it will flip or move at the end of the event.


<br />
## Notes

* If no enable attributes are used, all features will be enabled.
* Arrow keys are unaffected by the `fc-enableTilt` attribute.