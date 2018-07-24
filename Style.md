### Styling focus

Browsers have native styling for focused elements (focus ring), but you can change it with the [focus](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus) pseudo-element. 

* Remove the [outline](https://developer.mozilla.org/en-US/docs/Web/CSS/outline)
* Use [before](https://developer.mozilla.org/en-US/docs/Web/CSS/::before) to style ie. the radio button
* Combine styles with the [hover](https://developer.mozilla.org/en-US/docs/Web/CSS/outline) state

```
button:hover,
button:focus {
    background-color: #000;
    color: #fff;
}

button:focus {
    outline: 0;
    box-shadow: 0 0 8px 3px rgba(255, 255, 255, 0.8);
}

// removes the focus ring form the radio button text
radio:focus {
    outline: 0;
}
// adds a focus ring to the radio button
radio:focus::before {
    box-shadow: 0 0 8px 3px rgba(255, 255, 255, 0.8);
}
```

This will be very useful specially if the background colour hides the native focus ring or with radio buttons, where both the text and the button are highlighted, if no adjustments are made.

[Moz-focusring](https://developer.mozilla.org/en-US/docs/Web/CSS/:-moz-focusring) behaves the same way on elements when clicked or accessed with keys. It only works on Firefox.

### CSS Attribute Selector

[CSS attribute selector](https://developer.mozilla.org/en-US/docs/Web/CSS/Attribute_selectors) matches elements based on the presence or value of a given attribute.

```
/* <a> elements with a title attribute */
a[title] {
  color: purple;
}

/* <a> elements with an href matching "https://example.org" */
a[href="https://example.org"] {
  color: green;
}

/* <a> elements with an href containing "example" */
a[href*="example"] {
  font-size: 2em;
}

/* <a> elements with an href ending ".org" */
a[href$=".org"] {
  font-style: italic;
}

toggle[aria-pressed="true"] {
  /* styles */
}
```

Links

* [Material Design Accessibility recommendations for touch targets](https://material.io/design/usability/accessibility.html#)
* [Lighthouse Audit Tool](https://developers.google.com/web/tools/lighthouse/)
* [No Coffee](https://chrome.google.com/webstore/detail/nocoffee/jjeeggmbnhckmgdhmgdckeigabjfbddl?hl=en-US)