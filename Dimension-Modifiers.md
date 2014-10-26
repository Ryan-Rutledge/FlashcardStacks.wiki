# [FlashcardStacks Documentation](Home)

## Dimension Modifiers

Flashcard dimensions of a stack can be set with the `data-fc-width` and `data-fc-height` attributes.

#### Implementation

```html
<div id="unique_id" class="fc_container" data-fc-width="500" data-fc-height="400">
    <!-- The dimensions of the cards in this stack are 500x400 -->
</div>
```

#### Defaults

* `data-fc-width="600"`
* `data-fc-height="400"`

#### Effects

* Sets flashcard max width and height
* Sets flashcard aspect ratio

#### Notes

* Flashcards will re-size to maximum possible dimensions