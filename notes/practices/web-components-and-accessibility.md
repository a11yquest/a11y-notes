---
title: Web Components and the Accessibility
description: Accessibility considerations for inclusive, screen reader-friendly Web Components.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
  published: "2024-06-23"
assets:
  css: []
  js: []
---

## Introduction

Web Components are a way to create and deliver modular, reusable, and customizable web UI patterns. You may be familiar with front-end libraries like React and Vue, which can also be used to create components. What makes _Web Components_ unique is that they use web platform standards directly to accomplish this:

- **Custom HTML elements:** Provides the ability to define new HTML tags with custom behavior and functionality.
- **Shadow DOM:** Provides the ability to isolate parts of a custom HTML element from the main document.
- **HTML templates:** Allows developers to define HTML snippets that can be cloned and inserted into the document when needed, injecting different values into placeholder slots.

## Designer notes

There is nothing particularly special about web components regarding accessibility, but they may not be ideal for your use case. Before planning to use them in projects that you intend to be inclusive and accessible, keep the following concerns in mind:

- **JavaScript dependence:** Custom HTML elements will need JavaScript if they are to have any non-standard functionality or semantics. Depending on your use case, that may or may not be a problem. JavaScript is not inherently inaccessible, [^4] but you are increasing complexity and limiting browser / assistive technology compatibility by relying on it.
- **Browser support:** Similar to the previous point, remember that cutting-edge technologies exclude users that rely on older technology. Some screen reader software can be pricey, [^3] and users who depend on them may not upgrade as frequently as the general population. While custom HTML elements are well supported on most modern browsers, [^5] building and testing parallel solutions for non-supporting technologies could be an onerous burden and increase the chances of overlooked errors.
- **Encapsulation barriers:** One advantage of using Shadow DOM is the ability to isolate parts of your custom HTML elements from the rest of the document. However, this can significantly complicate some accessibility techniques, like using Accessible Rich Internet Applications (ARIA) attributes to encode relationships amongst different web elements for screen readers.

### Are Web Components good for accessibility?

Possibly. Because components are designed to be modular and reusable, they are naturally well-suited in design systems, which in turn can promote the adoption of standards across your website. For example, you could create a library of Web Components that include all your internal standards and easily share those standards across an entire application or different applications.

Keeping your work modular, encapsulated, and reusable makes it far more efficient to test for accessibility problems and to distribute any fix when errors are found.

### Are Web Components harmful to accessibility?

Possibly. Web Components are not intrinsically good or bad for delivering accessible web content. Since version 2 of the Web Content Accessibility Guidelines (WCAG), published in 2008, their accessibility criteria have not forbidden the use of JavaScript or any of the other technologies Web Components depend upon.

Like any tool, however, the user is responsible for ensuring it is applied appropriately.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for any component has defined:

- **Display modes and themes:** What global theming requirements or variations (e.g., dark mode or high-contrast themes) will the component support? This may impact the use of style isolation techniques like Shadow DOM.
- **Responsive design:** Your component should support text resized up to 200% of the default size. How will it behave on different screen sizes and with different text sizes?
- **Graceful degradation:** How should the component look and function with limited or no JavaScript available? [^1]

## Developer notes

### Custom elements

The Web Components specification defines two types of custom elements: Autonomous Custom Elements and Customized Built-In Elements. Which type of custom element you use can impact how you deliver accessibility.

- **Autonomous Custom Elements:** This type of custom element defines an entirely new HTML tag name such as `<my-button></my-button>`. The implementation will extend a _generic_ `HTMLElement` class (akin to starting with a `<span>` element).
- **Customized Built-In Elements:** Rather than starting from scratch, this type of custom element extends an _existing built-in_ HTML element. The new element inherits all the features of the base element and can augment or override those features as needed. These must use the tag name of the existing HTML element they are extending and add an `is` attribute such as `<button is="my-button"></button>`.

### Custom elements and assistive technology

Web browsers provide a whole host of built-in features that support accessibility to native HTML elements. For example, out of the box, a built-in HTML `<button>` element will have many accessible features: a screen reader will announce that it is a "button," it can be focused and activated using a keyboard (by pressing the <kbd>space</kbd> or <kbd>enter</kbd> keys), it will fire appropriate interaction events, and its state, appearance, and behavior can automatically be modified using attributes or properties, such as `hidden` or `disabled`.

If you start with a generic `HTMLElement` class, as when creating an Autonomous Custom Element, you, the developer, are responsible for building and supporting all of those features yourself. Depending on the HTML element there are probably more than a few standard attributes you haven't even considered: `autofocus`, `form`, `multiple`, `readonly`, `required`, and so on. 

Customized Built-In Elements are by default form aware, meaning they are integrated into the states and features of the form they are associated with by the web browser. A built-in `<button>`, for example, will automatically become disabled if a `<form>` or `<fieldset>` it appears in becomes disabled and screen readers will automatically know to describe it as a "button, dimmed."

```html
<form>
  <fieldset disabled>
    <!-- both are automatically described as "button, dimmed" -->
    <button type="button">Calculate Total</button>
    <button type="button" is="custom-button">Calculate Total</button>
  </fieldset>
</form>
```

In addition, a built-in HTML `<input>` element will automatically have its value handled by its associated form when validated and submitted.

Considering all the features you inherit _for free_ by extending built-in elements, you might wonder why anyone might use the Autonomous Custom Elements API.

Not every component can be implemented by simply extending a built-in HTML element; more complex and unique designs are not as straightforward as, for example, a button with a few extra features. However, we discourage complex and unique interfaces, particularly when aiming for usability with assistive technology. If you can simplify an interface and repurpose existing built-in elements, you and your user will both avoid a lot of headaches.

A final consideration when using Customized Built-In Elements is browser support. Members of the WebKit project, which is used in Apple's Safari on MacOS, iOS, and iPadOS, have stated they have no intention of ever implementing the `is` attribute used by the Customized Built-In Elements API. [^2] However, a tiny, well-supported [polyfill for the Custom Elements V1 API](https://github.com/ungap/custom-elements#readme) is available and effectively standardizes this useful feature across all modern browsers.

### Progressive Enhancement

Custom elements are defined and registered with the browser using JavaScript. When JavaScript is unavailable or not supported, your custom element will either fall back to generic (`<span>`-like) features in the case of Autonomous Custom Elements or to whatever built-in element you extended in the case of Customized Built-In Elements. 

If you aim to support users who don't have JavaScript, you should consider the fallback cases. Customized Built-In Elements will fall back to their built-in element, which may be precisely what you want, so your customized button reverts to an ordinary built-in button. On the other hand, if the custom element is useless without JavaScript, you might prefer that it revert to a do-nothing generic element, as it would when using the Autonomous Custom Elements API.

### Shadow root and accessibility

When creating a custom element, for example, the `<email-input>` shown below, intended to be used in a web form, be aware of the issues related to creating interactive elements in the shadow DOM. 

```html
<email-input></email-input>
```

In this example, the Web Component is a wrapper and proxy for a built-in `<input>` element, isolated in the shadow DOM.

```html
<email-input>
  #shadow-root (open)
    <style>…</style>
    <input id="email-input" type="email">
</email-input>
```

By creating a shadow DOM we intentionally create a barrier that `#ID` references can't cross, even if the shadow root is declared `open`. This can make it impossible for the web page author (the person using your web component) to add attributes that enable accessibility.

```html
<!-- this won't work -->
<a href="#email-input">Skip to sign up.</a>

<!-- this won't work either -->
<label for="email-input">
  Your Email Address
</label>

<email-input></email-input>
```

And, adding accessibility attributes directly to the custom element will not have the intended effect for screen readers. The attribute must somehow be reflected down to the built-in `<input>` element, isolated inside the shadow root, before it can be accessed by assistive technology.

In the example below, the `aria-describedby` and `required` attribute are _not_ associated with a built-in `<input>` element, and so are useless to screen readers.

```html
<!-- probably not what you meant -->
<email-input
  aria-describedby="#another-element"
  name="subscriber"
  required
></email-input>
```

This is less likely to be a problem for Customized Built-In Elements because the web page author has access to the built-in element (`<input>` in this case) directly.

```html
<input
  is="email-input"
  aria-describedby="#another-element"
  name="subscriber"
  required
>
```

For Autonomous Custom Elements, a new [ElementInternals API](https://developer.mozilla.org/en-US/docs/Web/API/ElementInternals) is designed to make it easier for non-built-in elements to behave as built-ins.

```js
class EmailInput extends HTMLElement {
    #internals;
    #shadowRoot;
    constructor()
    {
        super();
        this.#internals = this.attachInternals();
        this.#internals.ariaRole = 'textbox';
        this.#shadowRoot = this.attachShadow({mode: 'closed'});
        this.#shadowRoot.innerHTML = '<input type="email">';
    }
}
customElements.define('email-input', EmailInput);
```

The ElementInternals API is widely supported by in modern browsers, and [a polyfill](https://github.com/calebdwilliams/element-internals-polyfill) exists for other browsers.

### Shadow modes

You may have noticed that some examples in this guide have an `(open)` note next to the shadow root. The encapsulation of a shadow root can be set to either `open` or `closed` mode. This will affect the possible exceptions to the encapsulation rule. In an `open` shadow root, you can break the encapsulation by using the `shadowRoot` property on a parent DOM node in JavaScript:

```js
shadowElement = document.getElementById('arrival-date')
  .shadowRoot.getElementById('arrival-date-input');
```

For a closed shadow root, the JavaScript above will return nothing.

Practically speaking, the difference between open and closed shadow roots is not so emphatic since it is still possible to use JavaScript workarounds to access elements in closed shadow roots. For example, by adding accessor methods to the host element from within the scope of the closed shadow root.

### CSS styles that bleed

If the user modifies their browser settings to change the default text size, your web component, even the parts in shadow DOM, _should_ adjust to reflect that. This will generally work out of the box since `font-size` is one of several CSS properties that cross the shadow dom boundary, closed or open.

Any CSS property whose default value is `inherit`, for example `font-size`, `font-family`, and `color` will cross the Shadow DOM boundary. CSS custom properties (also known as CSS variables) are inherited by default, so they'll cross Shadow DOM boundaries, too.

Top-level elements within a shadow tree inherit properties from the custom element itself (also known as the shadow host).

## Testing notes

### Test summary

When evaluating a web page for accessibility of web components, add these checks to your usual testing process:

- Ensure that custom HTML elements are identified correctly by screen readers, for example, as a "button" if they are being presented as a button.
- Ensure that custom HTML elements expose their accessible names (and descriptions, if applicable) to screen readers.
Verify that CSS styles related to accessibility, such as global text-size settings or display and color modes, correctly apply to elements within the web component. Pay particular attention to characteristics like focus indicators and color contrast.
- Ensure that event handling within web components is accessible. Keyboard and form validation events, for example, should fire as expected in web components. Test with and without assistive technologies as necessary.

[^1]: Adam Silver eloquently describes the wide range of scenarios and the impact where JavaScript isn't available in his article [JavaScript isn't always available and it's not the user's fault](https://adamsilver.io/blog/javascript-isnt-always-available-and-its-not-the-users-fault/) (November 4, 2019).
[^2]: Around the time the specification was introduced, Ryosuke Niwa, [a WebKit representative, stated](https://github.com/WICG/webcomponents/issues/509): "We've vocally and repeatedly objected to having `is=`, and in fact, stated publicly that **we won't implement this feature**, but somehow the WG kept it in the spec. I wouldn't call that a consensus. We extremely reluctantly agreed to keep it in the spec until it gets removed at risk later." [emphasis added]. After further discussion [this opposition was reiterated](https://github.com/WebKit/standards-positions/issues/97#event-10064965969).
[^3]: When this guide was written, the JAWS (Job Access With Speech) screen reader software was advertised as having a price of $1,100.00 for the _JAWS Home Edition 2024_. According to [a recent survey of screen reader users](https://webaim.org/projects/screenreadersurvey10/), 60.5% of respondents reported that they "commonly used" JAWS. That same survey found that nearly 1% of respondents reported using Internet Explorer, an officially retired web browser that went out of support on June 15, 2022. Internet Explorer does not support Web Components.
[^4]: According to [a recent survey of screen reader users](https://webaim.org/projects/screenreadersurvey10/#javascript), 99.8% of screen reader users in the survey reported they had JavaScript enabled. This is equal to the rate amongst non-screen reader users.
[^5]: The [Can I Use](https://caniuse.com/?search=custom%20elements) documentation cites its availability as over 97%, but it is only partially supported on the Safari browser and not at all on Internet Explorer.
