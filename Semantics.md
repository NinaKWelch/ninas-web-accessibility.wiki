## Name, Role, State and Value



## Label Element

The HTML [label](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label) element represents a caption for an item in a user interface. 

The label text is not only visually associated with its corresponding text input; it is programmatically associated with it too. This means that for example a screenreader will read out the label when the user is focused on the form input, making it easier to what data should be entered.

Because the input has a label associated with it, you can click the label to focus/activate the input, as well as the input itself. This increased hit area provides advantages to anyone using a mouse to activate the input.

```
<label for="area-select">Select Area:</label>
<select id="area-select" name="area">
    <option value="1">All areas</option>
    <option value="2">London</option>
    <option value="3">Edinburgh</option>
</select>
```

### Alt text

Some images, like a magnifying class, don't need an alt text, but for the screen readers to ignore any reference to the image (like file name), we can use an empty alt tag: `alt=""`.

### Aria 

To make something else than an image hidden for screen readers, you can use `area-hidden` and if needed, add separate content for screen readers.

```
<aside class="ratings-overview flex-item">
    <i aria-hidden="true" class="fas fa-star"></i>
    <i aria-hidden="true" class="fas fa-star"></i>
    <i aria-hidden="true" class="fas fa-star"></i>
    <i aria-hidden="true" class="fas fa-star-half-alt"></i>
    <i aria-hidden="true" class="far fa-star"></i>
    <span class="sr-only">Three and half stars</span>
    <span class="total-reviews" name="3 reviews"> ( 3 )</span>
</aside>
```

### Headings

Enter this javaScript headings snippet to see the headings on any page.

```
for (var i = 0, headings = $$('h1,h2,h3,h4,h5,h6');
     i < headings.length; i++) {
   console.log(headings[i].textContent.trim() + " " +  
               headings[i].tagName,
               headings[i]);
}
```

If you think a heading will help to improve accessibility, but doesn't need to be seen, you can move it off screen. 

1. Add the heading to HTML
```
<article class="restaurant-selection">
    <h2 class="restaurant-selection-title">Restaurants</h2>
    <ul id="restaurants-list" class="flex-container"></ul>
</article>
```

2. Style it off screen 

```
.restaurant-selection-title {
    position: absolute;
    top: 0;
    left: -50px;
}
```


***

Links:

* [List of elements for label tags](https://www.w3.org/TR/html5/forms.html#category-label)
* [Alternative Text](https://webaim.org/techniques/alttext/)