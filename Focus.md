* All page functionality should be available using the keyboard
* Page-specified shortcut keys and accesskeys do not conflict with existing browser and screen reader shortcuts
* Keyboard focus is never locked or trapped at one particular page element
* The reading and navigation order (determined by code order) is logical and intuitive.

You can move focus around the page using your keyboard:

* **TAB** will move focus forward
* **SHIFT - TAB** will move focus backwards
* **Arrow keys** can be used to navigate inside of a component

### Tab Index

Interactive HTML elements like **input**, **button** and **select** are implicitly focusable, meaning they are automatically in the tab order and they have built-in keyboard handling.

The [tabindex](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/tabindex) global attribute indicates if its element can be focused.

1. A negative value (usually `tabindex="-1"`) means that the element should be focusable, but should not be reachable via sequential keyboard navigation. It's mostly useful to create accessible widgets with JavaScript.

2. `tabindex="0"` means that the element should be focusable in sequential keyboard navigation, but its order is defined by the document's source order.

3. A positive value means the element should be focusable in sequential keyboard navigation, with its order defined by the value of the number. It is not recommended to give positive values to your elements. Instead, focus on writing them in a suitable DOM sequence.

The default tab order provided by the DOM position of native elements is convenient, but there are times when you'll want to modify the tab order. For these cases you can use the `tabindex` HTML attribute to explicitly [set an element's tab position](https://developers.google.com/web/fundamentals/accessibility/focus/using-tabindex).

### Skip Links

You can provide a link at the top of the page which jumps the user down to an anchor or target at the beginning of the main content so they don't need to tap through all the links to get to the content if they so choose. 

```
<a href="#maincontent" class="skip-link">Slip to main content</a>
<nav>
...
</nav>

<main id="maincontent" tabindex="-1">
</main>
```

Then add the styling and make sure the `skip-link` has an absolute position and it is off-screen.

```
skip-link {
   position: absolute;
   top: -40px;
   left: 0;
   background-color: #000;
   color: #fff;
   padding: 10px;
   z-index: 100;
}

skip-link:focus {
    top: 0;
```

The `:focus` pseudo-class matches every time the corresponding element gains focus.


### Roving Focus

TODO
[Implementing Keyboard Effects](https://classroom.udacity.com/nanodegrees/nd001/parts/4942f4d7-a48d-4794-9eb0-404b3ed3cfe1/modules/d91b4314-da9f-45ea-902e-0b1fb5a06c34/lessons/7962031279/concepts/79652644810923)

### Offscreen Content

To find your missing focus you can type `document.activeElement` into your dev tools **console**.

You can also audit accessibility in dev tools **audits**. 

For off-screen elements, you could use `visibility: hidden;` or `display: none;` to prevent focus on them. When the element comes on screen we can change `visibility: visible;` or `display: block;`.


### Modals and Keyboard Traps

You don't wnat the focus to be trapped in any element, but for some elements like modal window we can have a temporary trap so teh focus doesn't move outside of the modal window.

The HTML [dialog](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog) element represents a dialog box or other interactive component, such as an inspector or window.

***

Links

* [Focus Management](https://www.w3.org/TR/html5/editing.html#focus-management)
* [Using tabindex](https://developers.google.com/web/fundamentals/accessibility/focus/using-tabindex)
* [Skip Links](https://webaim.org/techniques/skipnav/)
* [Removing Headaches from Focus Management] (https://developers.google.com/web/updates/2016/03/focus-start-point?hl=en)
* [Document Active Element](https://developer.mozilla.org/en-US/docs/Web/API/DocumentOrShadowRoot/activeElement)