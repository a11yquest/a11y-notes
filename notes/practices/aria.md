---
title: ARIA
description: ARIA can bridge the gap between your web content and screen reader users. We show you how to use it effectively.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
  published: "2024-05-15"
---

## Introduction

You may have heard the WAI-ARIA (Web Accessibility Initiative, Accessible Rich Internet Applications) specification mentioned when discussing web accessibility. This guide provides an overview of ARIA, its importance, and how to use it.

## Designer notes

As a designer, you may never need to deal directly with ARIA. However, understanding what ARIA is and what problems it can solve can be helpful when documenting how your designs should work for assistive technology and when collaborating with developers.

### What is ARIA?

ARIA is a technical specification that is intended to improve web application accessibility for people who use assistive technologies such as screen readers. Web browsers that support ARIA [^1] allow developers to override or enhance how HTML elements are described by assistive technology by adding special HTML attributes to their code.

### What ARIA isn't

ARIA is not intended to "fix" fundamental accessibility problems. ARIA is a supplemental technology that, if overused or misused, can easily result in a _less_ accessible experience.

:icon[flag] The 2024 WebAIM survey of the one million most popular home pages found that when ARIA was present, _more_ accessibility errors were detected than on home pages without ARIA. [^2]

To be fair, people are most likely to use ARIA when working with particularly tricky interfaces, which are naturally more prone to accessibility problems. However, one takeaway seems obvious: merely adding ARIA does not guarantee improved accessibility.

### The uses of ARIA

When a screen reader encounters an element on your web page, it informs the user about it, describing its role, name, state, and a few other useful characteristics (depending on the screen reader settings).

#### Role

If an element has a role, the screen reader will announce it to the user: a "button," "link," or a "checkbox" are examples. Some elements, like a `<div>` or `<span>`, are **generic** and have no role by default.

ARIA can assign a role to a generic element that does not have one or remove or change the role from elements that do have one.

Why would you want to do this? Sometimes, designs are dynamic. A link element might be changed to a button when JavaScript is available. And some custom components benefit from having a more complex role added, like a `<button>` that has been upgraded to a "tab panel" or "menu item."

:icon[flag] To learn more about element roles, see our [Affordances, Semantics, and Accessibility Guide](/pro/guides/practices/affordances).

#### Name

Sometimes, a visual interface element needs to have a name added to make it accessible to assistive technology. In the example below, the `&times;` entity is used to visually suggest an X-shaped icon, as is conventionally used in close buttons. Screen readers, however, don't make visual interpretations and will confusingly describe the element literally as a "Times button." The `aria-hidden` attribute tells screen readers to ignore the `&times;` entity, and the `aria-label="Close dialog"` attribute tells screen readers to say "Close dialog, button" instead.

```html
<button aria-label="Close dialog">
  <span aria-hidden="true">&times;</span>
</button>
```

#### Relationships

Combining multiple simple elements is a common way to build up a more sophisticated interface when creating complex components. A tab, for example, coded using an HTML `<button>` element, may control a tab panel coded using an HTML `<div>` element. Without ARIA, there would be no way to tell a screen reader about the relationship between the tab and the tab panel. An `aria-controls` attribute is designed to solve this problem.

In the example below, the `role="tab"` attribute and value tell screen readers that the `<button>` should be described as a "tab," and the `aria-controls` attribute can help screen readers navigate between the tab and its associated tab panel.

```html
<button
  aria-controls="mytabpanel-id"
  aria-selected="true"
  id="mytab-id"
  role="tab"
>
  My Tab
</button>
```

> [!WARNING]
> In practice, the `aria-controls` attribute currently has [relatively poor support](https://a11ysupport.io/tech/aria/aria-controls_attribute) across most browsers and screen readers, so its use will likely provide no benefit, but it may gain better support in the future.

#### State

Many elements support states: a disclosure element can be `open` or a checkbox element can be `checked`, for example. Screen readers already communicate these built-in states, but when designing a custom component, you may need to consider how to communicate its state to assistive technology.

For example, your design may include a `<button>` that, when clicked, reveals a hidden list of options. This button should be described as either "expanded" or not to screen readers, but buttons don't have an "expanded" state by default. The example below shows how this could be added for screen readers using ARIA.

```html
<button aria-expanded="false" aria-controls="myoptionslist-id">
  Show Options
</button>
```

You must use JavaScript to change `aria-expanded="false"` to `aria-expanded="true"` as appropriate.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for elements that use ARIA has defined:

- What is the expected role and name a screen reader should announce when a user encounters this element?
- Should screen readers ignore an element?
- In cases where basic elements are enhanced with JavaScript to behave in more complex ways, should screen readers describe an element differently in the un-enhanced state versus the enhanced state?
- If screen readers describe an element as having a complex role (like "menu item" or "tab"), what expectations for how to interact with the component does this imply to users?


## Developer notes

### Use native HTML semantics if possible

Counterintuitively, the first thing most ARIA advice starts with is "don't use it" -- unless you have to. That isn't to say you should _never_ use ARIA; there are plenty of cases where it is required. But there are plenty more cases where a plain old HTML element in its default simplicity is just as good or better.

```html
<!-- avoid this -->
<span
  class="mylink"
  onclick="window.location.href='https://www.example.com'"
  role="link"
>
  Example
</span>

<!-- prefer this -->
<a href="https://www.example.com">
  Example
</a>
```

You may ask if the native `<a>` element and the `<span>` element enhanced with ARIA both look and act like links; what makes the native element a better choice? The answer is one of the fundamental WCAG 2.0 principles: Web page components must be robust.

> Content must be robust enough to be reliably interpreted by a wide variety of user agents, including assistive technologies.

Native elements are always more robust than generic elements coded to look and act like native elements. In the code above, for example, the `<a>` element will work for users who don't have JavaScript available; the `<span role="link">` element won't.

### Understand built-in semantics

Many native HTML elements already have perfectly suitable built-in roles. You don't need to duplicate these roles using ARIA. Doing so is useless and may confuse future code maintainers who know better.

In the example below, no ARIA is needed. The HTML `<nav>` element, for instance, already has a built-in role of "navigation," just as the HTML `<a>` element already has a role of "link."

The `aria-label` attribute on the link is redundant. Screen readers will already announce a link's role ("link") and name. By using `aria-label` to set the name to "Home link," we cause screen readers to say "link, Home link."

```html
<!-- don't do this -->
<nav role="navigation">
  <a
    href="#"
    role="link"
    aria-label="Home link">
    Home
  </a>
</nav>
```

### Always be valid

A frequent ARIA error is due to misspelled or invalid attribute names or values. In the example below, the attribute _should_ be spelled `aria-describedby`. As it is written, it will be unrecognized by screen readers.

```html
<!-- don't do this -->
<button ARIA-describedBy="mydescription-id">
  Archive Message
</button>
<p id="mydescription-id">
  Archived messages will be moved to your Archive folder.
</p>
```

> [!CAUTION]
> ARIA attribute names and values defined in the specification are always case-sensitive and must be written in lowercase to be valid.

In addition, many elements require specific ARIA relationships to be valid. For example, an element with a `role="progressbar"` attribute and value should also have `aria-valuemin`, `aria-valuemax`, and `aria-valuenow` attributes.

:icon[flag] To learn more about accessible progress bars, see our [Progress Indicator Guide](/pro/guides/patterns/progress-indicator).

### Some examples

We've compiled a short list of use cases and examples of how ARIA might be applied to illustrate some of its uses.

#### Labeling Elements

Sometimes, an element is missing a text label, such as an icon button. In the example below, the button's contents are an SVG graphic that looks like a checkmark.

```html
<button aria-label="Approve changes">
  <svg aria-hidden="true" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentcolor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"></polyline></svg>
</button>
```

The `aria-label` attribute adds text that screen readers use as the label for the button. The `aria-hidden="true"` attribute and value tell the screen reader to ignore the SVG icon. In this case, a screen reader could say, "Approve changes, button."

#### Communicating dynamic updates

Live regions are parts of a web page that may be updated dynamically without requiring a full page refresh, which you want a screen reader user to be notified of. A `status` role _implies_ an `aria-live="polite"` attribute and value; a polite region should be used for information that is advisory but not important enough to be an `alert`.

```html
<div role="status" aria-atomic="true">
  A useful message that will be updated dynamically.
</div>
``` 

The ARIA `aria-atomic="true"` attribute tells the screen reader to always read the entire message whenever it makes an announcement, not just the updated parts.

#### Providing descriptions

Sometimes, the visual design makes it clear to sighted users that a section of text is related to and describes a particular component. You can use ARIA to encode this relationship into HTML to make it clear to screen readers.

```html
<button
  aria-describedby="mydescription-id"
  type="button"
>
  Delete Item
</button>
<p id="mydescription-id">This action cannot be undone.</p>
``` 

The `aria-describedby` associates the descriptive text in the paragraph with the button. In this case, a screen reader could say, "Delete Item This action cannot be undone., button."

#### Enhancing inputs

If you use visual styles to indicate important information about the status of form elements, ARIA can help communicate this to assistive technologies.

```html
<label for="username">User Name</label>
<input
  aria-invalid="true"
  aria-required="true" 
  class="is-required is-valid"
  id="username"
  type="text"
>
``` 

The ARIA attributes `aria-required` and `aria-invalid` can be used to communicate additional information about form elements to assistive technologies. In this case, a screen reader could say, "User Name, required invalid data, edit text."

#### Indicate the current step

A series of steps might have the current step visually highlighted to show that it is the current step (the one the user is on). ARIA can be used to make this information available to screen readers too.

```html
<nav aria-label="Breadcrumb">
  <ol>
    <li>
      <a href="/products">Products</a>
    </li>
    <li
      aria-current="page"
      class="currentpage"
    >
      Miscellaneous
    </li>
  </ol>
</nav>
```

The `aria-current` attribute can be used to communicate to screen readers that a step or item within a set of related elements is the current step. In this case, a screen reader could say, "2. Miscellaneous, current page."

## Testing notes

### Test summary

When evaluating a progress indicator for accessibility, add these checks to your usual testing process:

- Are ARIA attributes spelled correctly and valid? Tools like _Visual ARIA_ Chrome browser extension can help you visualize ARIA easily, and validators like the [W3C HTML Validator](https://validator.w3.org/) will validate ARIA as part of an HTML5 check.
- ARIA "live" regions can be tricky to test. Tools like the _NerdeRegion_ Chrome browser extension can log and visualize text that screen readers announce in live regions.
- Check for redundant or useless ARIA attributes. While not necessarily an error, this should be considered a "code smell" that may indicate more scrutiny.
- Using a screen reader and assuming you cannot see the screen, are elements described correctly? Check that assistive technology users can perceive the role, name, and state information (depending on web browser and screen reader support).
- Check for broken ID references, for example, an `aria-labelledby` or `aria-describedby` attribute that references a non-existent element `id` on the page.

[^1]: While virtually all popular browsers provide at least some ARIA support, that support is often partial or incomplete, especially for older browsers. In addition, each assistive technology (such as screen readers) also has inconsistent levels of ARIA support. As with all things Web, testing your web pages against actual devices, browsers, and assistive technology is required.
[^2]: See [The WebAIM Million](https://webaim.org/projects/million/#aria) survey results for more interesting findings.