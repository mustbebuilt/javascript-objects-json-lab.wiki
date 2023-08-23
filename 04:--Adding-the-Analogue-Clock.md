Add the following HTML to the file to add a clock face and hands.  Place this where prompted inside the `div#contentLeft` where the comment appears.

```HTML
<div id="clockFace">
              <div id="secondHand"></div>
              <div id="minHand"></div>
              <div id="hrHand"></div>
              <div id="pin"></div>
</div>
```

Assign the DOM elements that make up the clock to `const` values:

```javascript
  const secondHand = document.getElementById("secondHand");
  const minHand = document.getElementById("minHand");
  const hrHand = document.getElementById("hrHand");
```

Inline styles can be added directly to HTML elements using the Javascript style property for example:

```javascript
hrHand.style.backgroundColor = '#0f0';
```

We can use CSS3 transformations to manipulate the HTML above to rotate the clock hands as appropriate.  The CSS property transform takes a value in degrees as folllows:

```HTML
<div id="secondHand" style="transform: rotate(12deg);"></div>
```
Our logic will need to calculate what degree value to apply to this inline style.

We can acquire the hours, minutes and seconds from the date object using its methods of `getHours()`, `getMinutes()` and `getSeconds()`;

The returned values will require some maths to convert seconds, minutes and hours into degrees for the rotations.

All three clocks hands are initially lying at 90 degrees to the centre of the clock.

To set seconds we would therefore use:

```javascript
const seconds = myDate.getSeconds();
const rotSeconds = seconds * 6 - 90;
```

To apply this rotation to the `div#secondHand` we would use:

```javascript
secondHand.style.transform = `rotate(${rotSeconds}deg)`;
``` 
Create a function `updateClockHands` to hold this new logic.  Call this new function from within the existing updateTime() function passing the `myDate` object to it ie:

```javascript
  const updateClockHands = (myDate) => {
    const seconds = myDate.getSeconds();
    const rotSeconds = seconds * 6 - 90;
    secondHand.style.transform = `rotate(${rotSeconds}deg)`;
  };

  const updateTime = () => {
    console.info("tick tock");
    const myDate = new Date();
    myNode.innerHTML = myDate.toLocaleTimeString([], { hour: "2-digit", minute: "2-digit", second: "2-digit" });
    updateClockHands(myDate);
  };
```

Can you complete the task with hour and minute hands?  Can you make the hour hand 'creep' between to represent how near it is to the next hour?