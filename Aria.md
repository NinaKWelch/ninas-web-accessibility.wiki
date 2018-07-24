ARIA refers to [Accessible Rich Internet Applications](https://www.w3.org/TR/wai-aria-1.1/)

Aria labels allow an author to properly convey user interface behaviours and structural information to assistive technologies in document-level markup. 

**Aria attributes** always have to have explicit values and cannot be left empty.

```
<div role="checkbox" aria-checked="true"></div>
```

### Aria-label

**Aria label** allows us to specify string directly to be used as the accessible label.

```
<nav aria-label="breadcrumb">
    <ul id="breadcrumb" class="breadcrumbs flex-container">
         <li><a href="/">Home</a></li>
    </ul>
</nav>
```

or 

```
<button aria-label="menu" class="hamburger"></button>

```

### Aria-labelledby
Recall that aria-labelledby may refer to elements otherwise hidden from the accessibility tree.

***

Links

* [MDN Aria Roles](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Techniques)
* [W3 Aria Roles](https://www.w3.org/TR/wai-aria-1.1/#roles)
* [Aria Practical Application](https://www.w3.org/TR/wai-aria-practices-1.1/)
* [Aria in HTML](https://www.w3.org/TR/html-aria/)
* [Aria Relationship Attributes](https://www.w3.org/TR/wai-aria-1.1/#attrs_relationships)
* [Aria-hidden](https://www.w3.org/TR/wai-aria-1.1/#aria-hidden) definition
* [HTML5 hidden](http://w3c.github.io/html/editing.html#the-hidden-attribute) definition
* [Difference between aria-hidden and hidden](https://developer.paciellogroup.com/blog/2012/05/html5-accessibility-chops-hidden-and-aria-hidden/)
* [Aria-labelledby](https://www.w3.org/TR/wai-aria-1.1/#aria-labelledby) definition