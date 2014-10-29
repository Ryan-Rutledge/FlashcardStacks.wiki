# Appearance

[Dimensions](#dimensions) | [Margins](#margins)

***

## Dimensions

Flashcard dimensions of a stack can be set with the `fc-width` and `fc-height` attributes.

### Implementation

```html
<div id="unique_id" class="fc_container" fc-width="500" fc-height="400">
  <!-- The dimensions of the cards in this stack are 500x400 -->
</div>
```

### Effects

* Sets flashcard max width and height
* Sets flashcard aspect ratio

### Defaults

* `fc-width="600"`
* `fc-height="400"`


<br />
## Margins

The margins can be set with `fc-margin` attribute.

### Implementation

```html
<div id="unique_id" class="fc_container" fc-margin="10% 5px">
  <!--
    The top and bottom margins of the cards in this stack are 10%,
    and the left and right margins are 5px.
  -->
</div>
```

### Effects

* Sets the flashcard's minimum distance from the edge of the container.
* Is actually setting the `fc_outerHolder` class element's CSS padding. 

### Defaults

* `fc-margin="1%"`


<br />
## Notes

* Flashcards will re-size to maximum possible dimensions