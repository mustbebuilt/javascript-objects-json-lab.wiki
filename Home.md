**Tutorial: Creating Digital and Analogue Clocks with JavaScript**

In this tutorial, you will learn how to create both a digital and analogue clock using HTML, CSS, and JavaScript. We'll start by setting up the basic HTML structure and attaching the JavaScript code using an Immediately Invoked Function Expression (IIFE).

*** SETTING UP THE EXTERNAL FILE ***

Open the file index.html.  Create a js file at js/clock.js with the following skeleton code:

```javascript
(function(){ 
console.info("Hello JS"); 
})();
```

Add the script to the index.html by adding the following inside the <head> tag.

```html
<script src="js/clock.js" defer></script>
```

Save and test the file.  The console message should appear in your browser's developer console.