# [FlashcardStacks Documentation](Home)

### Creating a Basic Stack of Flashcards

There are three steps to adding a stack of flashcards to a webpage:

##### 1. Link to "flashcard.js" and "flashcard.css" in head tag
```html
<link href="css/flashcardStacks.css" rel="stylesheet" type="text/css" />
<script src="js/flashcardStacks.js" type="text/javascript"></script>
```

##### 2. Add a div of class "fc_container" with child divs of class "fc_content"
```html
<!-- Make sure that all "fc_container" elements have a unique id -->
<div id="unique_id" class="fc_container">
  <div class="fc_content">
    <!-- Front of card one -->
  </div>
  <div class="fc_content">
    <!-- Back of card one -->
  </div>

  <div class="fc_content">
    <!-- Front of card two -->
  </div>
  <div class="fc_content">
    <!-- Back of card two -->
  </div>

 <!-- etc. -->
</div>
```

##### 3. Finally, run `fc.init()` when the page is loaded
```html
<body onload="fc.init()">
```