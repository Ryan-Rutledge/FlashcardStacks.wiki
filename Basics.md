## Creating a Basic Stack of Flashcards


There are three steps to adding a stack of flashcards to a webpage:

#### 1. Link to "flashcard.js" and "flashcard.css" by placing the following code in the head tag:
```html
<link href="css/flashcardStacks.css" rel="stylesheet" type="text/css" />
<script src="js/flashcardStacks.js" type="text/javascript"></script>
```

#### 2. Add a div of class "fc_stack" with child elements of class "fc_content"
Make sure that all "fc_stack" elements have a unique id, and that there are an even number of "fc_content" elements
```html
<div id="unique_id" class="fc_stack">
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

#### 3. Finally, run `fc.init().enableAll()` when the page is loaded
```html
<body onload="fc.init().enableAll()">
```