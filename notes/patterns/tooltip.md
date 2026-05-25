---
title: Tooltip
description: A guide to creating tooltip components to supplement web page content without compromising accessibility.
section: patterns
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [ian]
  published: "2023-08-10"
  changes:
    "2025-01-30": Revised and updated the demonstration, based on the Test Rules, linked to at the end of this guide.
    "2024-02-22": Based on reviewer feedback, added clarification discouraging the use of elements to trigger a tooltip without a <code>role</code> indicating it is focusable; clarified the acceptable mechanisms for closing a tooltip (not only by pressing <kbd>escape</kbd>).
assets:
  css: [_pages/pro/demos/tooltips/tooltips.css]
  js: [_pages/pro/demos/tooltips/tooltips.js]
  jsLib: [/static/vendor/@popperjs-core@2.11.8/popper.min.js]
related:
  "Test Criteria": /pro/tests/tooltip
---

## Introduction

The tooltip component displays small non-modal text "bubbles" when the user hovers over or moves the keyboard focus to a trigger element. They are intended to provide short supplementary information about the element they point to.

There are many similar patterns, such as the pop-up overlay, info-panel, and dialog, which are distinct from tooltips because they may contain interactive content, whereas tooltips may contain only non-interactive content.

For example, a calendar-like date picker may appear in a pop-up overlay on a web form. For users who navigate by keyboard, interacting with the calendar requires that keyboard focus move into the pop-up. Focus must later return to the trigger element when the pop-up becomes hidden. Tooltips, by contrast, do not receive keyboard focus, so their content cannot be interacted with via keyboard.

> [!WARNING]
> Tooltips are not a substitute for a visible label on interactive elements such as a `<button>` element or form control. Hiding the visible label creates a barrier for users who navigate using voice control. These users use the name of interactive elements to move focus to them or click on them, but this becomes impossible if the element's name is hidden inside a non-visible tooltip.

<figure>
  <img src="/static/img/guides/tooltips/toolbar-labels.svg"
       alt="A row of buttons with icons: Table, Shapes, Text." style="max-width:20rem;background-color:white;padding:0.4rem">
  <figcaption>An example of two variations of a toolbar design with icons to indicate different functions. Compare the different ways of identifying the buttons: firstly, with a tooltip on mouse hover, or secondly, with a visible text label below each icon. Having the label always visible is more accessible.</figcaption>
</figure>

## Designer notes

When designing a good tooltip, consider the following constraints:

- Use tooltips to display text-based, non-interactive, and short content (no more than one sentence).
- Don't use tooltips for status updates, menus, or dialogs. There are other more suitable design patterns for those use cases.
- Try to position the tooltip so it does not cover what it describes. 
- Plan to support users who navigate by touch, mouse, keyboard, or screen reader.
- Tooltips should be shown based on the user's action, such as hovering the mouse cursor over a trigger element. They should not automatically pop up on their own.
- Tooltips should also be hidden based on user action, such as moving the cursor away from the trigger element. They should not automatically disappear after a time-out, for example.
- The presence of a tooltip on an element may be hard to discern without a visual cue.
- Users who don't use a mouse-based pointer, touchscreen or eye-tracking for example, may not be able to trigger a `hover` or `focus` event to display a tooltip.
- Tooltips on non-focusable elements cannot be accessed by people who interact with your webpage using a keyboard .
- Avoid creating an unintentionally annoying, busy, or distracting experience with too many tooltips that might be a barrier for users who need simple interfaces.
- Tooltips won't always function for all users – for example, if they have JavaScript disabled – so don't use them to communicate important information needed to complete a core task. Tooltips should be used to display supplemental information only.
- Practice progressive-enhancement so that any information delivered via a tooltip will still be available to users on older or less-capable web clients.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for tooltips has defined the following:

- Which trigger elements will have a tooltip attached to them?
- What visual affordance on the trigger element will visually indicate the existence of a tooltip (if needed)?
- What specifications are there for the visual appearance of the tooltip body and pointer, ensuring adequate contrast, font size, and line spacing to be readable to users who need visual clarity? There should be guidance to describe how this will adapt to any possible display modes, light or dark, and how it should display in forced high-contrast mode.
- The position of the tooltip relative to the trigger element. The tooltip should be immediately adjacent and visually associated with its trigger element. It should not cover any related elements or be clipped/obscured by surrounding elements. The position may need to be dynamic based on responsive layout reflows.
- Any transition effect when the tooltip appears or becomes hidden. A non-animated alternative should be specified for users who have set a preference for reduced motion. 


## Developer notes

### HTML

#### The `title` attribute

Web browsers have no native feature that would fulfill all the requirements of an accessible tooltip. The `title` attribute _can_ show a small rectangle of text in an overlay on mouse hover but is well-known to be inaccessible. [^1]

<figure>
  <img src="/static/img/guides/tooltips/title-attribute-example.svg"
       alt="The text '6 months ago' has a cursor hovering over it, and a light gray box below shows the full GMT date corresponding to 6 months ago." style="max-width:20rem;background-color:white;padding:0.4rem">
  <figcaption>An example of an HTML title attribute found on the GitHub website. It displays the full date whenever the user hovers over the relative date. The comparatively tiny, low-contrast text the browser uses to display the title text is difficult or impossible for some disabled users to read.</figcaption>
</figure>

#### The `popover` API

Some web browsers have recently released a native [popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API) designed to aid developers when working with overlay elements like tooltips. While this will bring some welcome standardization to how these UI components are built, it has yet to be available in enough browsers [^2] to be considered production-ready. It may be some time before enough web browsers and assistive technology tools catch up to this useful new feature.

#### A custom-built solution

Adding CSS and JavaScript is necessary to make a tooltip that conforms with minimal accessibility guidance. [^3] The complexities of dynamically positioning the tooltip, managing focus and keypresses, and so on can only be delivered via a significant amount of JavaScript.

Below is a list of accessibility-related requirements our example implementation will strive to deliver.

Requirements:

- Do not rely solely on hover as the triggering event for your tooltips, as this will make them impossible for keyboard and touchscreen users to access.
- To prevent barriers for keyboard users (including screen readers), the trigger element must be keyboard focusable, for example, an `<a>`, `<button>`, or `<input>` element.
- You should avoid using a non-interactive element like a `<div>` or `<span>` element as the trigger when these elements do not have a `role` that indicates that they are focusable. This can be confusing for screen reader users.
- If the tooltip is shown when the trigger element receives keyboard focus, that trigger element must not lose keyboard focus when the tooltip is shown.
- If the tooltip is shown when the trigger element receives keyboard focus, it must become hidden when it loses keyboard focus.
- If the tooltip is shown by the mouse hovering over the trigger element, it should be possible to move the cursor over both the trigger element and the tooltip without it closing.
- If the tooltip is shown by the mouse hovering over the trigger element, it must become hidden when the mouse leaves both the trigger element and the tooltip.
- If a tooltip is shown, there must be a mechanism to hide it, for example when the user presses the <kbd>escape</kbd> key.
- Practice progressive enhancement. For users who cannot run JavaScript, provide a fallback.
- If the tooltip has a transition effect, consider users with reduced-motion needs and implement the transition respecting the `prefers-reduced-motion` media query.
- You may use the `role="tooltip"` ARIA role on the tooltip element but we know of no screen readers that support it yet.
- Associate the triggering element with the tooltip using `aria-describedby`. This establishes the relationship between the two elements for assistive technology.

#### Hoverable tooltips

Don't create a tooltip that is impossible to read while the cursor hovers over the trigger element. Some users adjust the size of their cursor to make it larger and easier to see. Some users use a screen magnification setting, so they may need to scroll to read the entire tooltip. In such cases, the tooltip is inaccessible if it disappears as the cursor leaves the triggering element.

> "If pointer hover can trigger the additional content, then the pointer can be moved over the additional content without the additional content disappearing."
>
> -- [WCAG 2.1 Content on Hover or Focus (Level AA)](https://www.w3.org/WAI/WCAG21/Understanding/content-on-hover-or-focus.html)

<figure>
  <img src="/static/img/guides/tooltips/tooltip-hotspot.svg"
       alt="An information icon has an extra large pointer cursor hovering over it with a tooltip shown. In the first example, the large cursor partially covers the tooltip below, making it unreadable. In the second example, the cursor has moved down so the point is near the bottom of the tooltip, making the text readable: 'Created 2 days ago by you.'" style="max-width:20rem;background-color:white;padding:0.4rem">
  <figcaption>The hotspot of a pointer cursor is near the top, so if the user has an extra large cursor, it can overhang any tooltip shown below. The tooltip should remain visible if the user moves the cursor onto the tooltip body.</figcaption>
</figure>

### A working example

This example demonstrates one tooltip pattern but be aware that it is challenging to build any tooltip usable for touchscreen users since they won't have access to the usual triggering mechanisms: `hover` and keyboard `focus`. There is no obvious alternative pattern for touchscreen users that would be considered conventional and well-known. This is particularly problematic for natively interactive elements where the tap gesture is expected to act as a `click` not a `hover`. Displaying a tooltip as a user taps a link, for example, will be confusing if the page doesn't immediately load the new page and will be useless if the new page does immediately load.

Given the complications described above, and considering that tooltips are always intended to be used to display strictly supplemental information, it might be a practicality that tooltips can be available to touchscreen users.

:::div{.demo .needs-js}
  {{ include "_pages/pro/demos/tooltips/tooltips.html" }}
  <footer><a class="demo-link" href="/pro/demos/tooltips">Open demo page with source code</a></footer>
:::

## Testing notes

### Test summary

When evaluating tooltips for accessibility, add these checks to your usual testing process:

Check that:

- In the default state (hidden), the tooltip should not be accessible by a screen reader and should not be visible.
- Test the tooltip using a mouse to ensure:
  - Hovering the mouse over the trigger element shows the tooltip.
  - Moving the cursor away from the trigger element to the tooltip and back does _not_ hide the tooltip.
  - Moving the cursor so that it is no longer hovering over the trigger element or the tooltip _does_ hide the tooltip.
- Test the tooltip using the keyboard only to ensure:
  - Focusing the trigger element using the keyboard shows the tooltip.
  - Focus does not automatically move from the trigger element when the tooltip is shown.
  - It is possible to close the tooltip using only the keyboard, for example by pressing the <kbd>escape</kbd> key when a tooltip's trigger element has focus.
  - Moving keyboard focus away from the trigger element hides the tooltip.
- Test the tooltip with a screen reader to ensure:
  - The trigger element to which the tooltip is attached can be reached by keyboard using the <kbd>tab</kbd> key or the screen reader virtual cursor.
  - When the virtual cursor reaches the trigger element, or receives focus via the <kbd>tab</kbd> key, the screen reader announces the tooltip content.
- Test the tooltip with a touchscreen to ensure:
  - Any interactive elements with attached tooltips are still usable and operate as expected (don't require extra taps or non-standard gestures).
  - If a tooltip is shown, tapping on any element that is not the trigger element or the tooltip hides the tooltip.
- Check that the tooltip's content meets the required contrast ratio against its background, and has sufficient font size and line spacing.
- When scrolling, zooming in, resizing the window, or rotating the device, verify any shown tooltip remains visible and readable.
- Test that the tooltip is still readable using high contrast mode.

[^1]: "Relying on the `title` attribute is currently discouraged as many user agents do not expose the attribute in an accessible manner as required by this specification (e.g., requiring a pointing device such as a mouse to cause a tooltip to appear, which excludes keyboard-only users and touch-only users, such as anyone with a modern phone or tablet)." [HTML Living Standard, 3.2.6.1 The `title` attribute](https://html.spec.whatwg.org/multipage/dom.html#the-title-attribute)
[^2]: At the time of this writing, the native popover API was only supported in just over two thirds of browsers in use globally, according to [caniuse.com](https://caniuse.com/?search=popover).
[^3]: See [ARIA Authoring Practices Guide (APG), Tooltip Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/tooltip/).