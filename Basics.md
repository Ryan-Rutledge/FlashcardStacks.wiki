# [FlashcardStacks Documentation](Home)

## Creating a Basic Stack of Flashcards

#### 1. Link to "flashcard.js" and "flashcard.css" in head tag
```html
<link href="css/flashcardStacks.css" rel="stylesheet" type="text/css" />
<script src="js/flashcardStacks.js" type="text/javascript"></script>
```

#### 2. Create a div of class "fc_container"

The "fc_container" element _must_ have a unique id.
```html
<div id="unique_id" class="fc_container">
</div>
```

#### 3. Insert divs of class "fc_content" into "fc_container"

There _must_ be an even number of "fc_content" elements. These elements will become the sides of the flashcards.
```html
<div id="unique_id" class="fc_container">

  <!-- Card one -->
  <div class="fc_content">
    <!-- Front of card one -->
  </div>
  <div class="fc_content">
    <!-- Back of card one -->
  </div>

  <!-- Card two -->
  <div class="fc_content">
    <!-- Front of card two -->
  </div>
  <div class="fc_content">
    <!-- Back of card two -->
  </div>

  <!-- etc. -->
</div>
```
#### 4. Run `fc.init()` on page load
```html
<body onload="fc.init()">
  <!-- etc. -->
</body>
```