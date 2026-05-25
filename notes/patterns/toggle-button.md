---
title: Toggle Button
description: The toggle button (sometimes called toggle switch) allows the user to select an on or off state for an option.
section: patterns
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
  published: "2024-01-24"
  changes:
    "2025-01-11": Added link to ACT (testing rules) page for this topic.
assets:
  css: [_pages/pro/demos/toggle-button/toggle-button.css]
  js: [_pages/pro/demos/toggle-button/toggle-button.js]
related:
  "Test Criteria": /pro/tests/toggle-button
---

## Introduction

The concept of a toggle is familiar to anyone who has used a physical device with an on/off button. In digital form, this can be applied to a control activated by a click or tap and which alternates between a binary state.

## Designer notes

In many cases (within a web form, for example), a simple checkbox interface could stand in for a toggle button. For most users, however, the visual appearance of an onscreen control that mimics a real-world switch helps invite its use and explain the binary information it captures. Animated feedback and color changes also help to promote users' understanding.

> [!CAUTION]
> You should never rely on animation or color alone to convey meaning in an interface. Many users will have their system set to reduce motion or may not perceive color changes due to vision or display deficiencies.

### Is it a checkbox?

Functionally, a toggle button seems identical to a native HTML checkbox. In fact, we recommend using a native HTML checkbox as the base element when building a toggle button in some cases. Is the difference between a native HTML checkbox and a toggle button purely visual, then?

We would argue "not entirely." Switch controls _outside of a form_ should be implemented with a generic `<button>` element rather than an `<input>` of type `checkbox`. This is because, in that context, the user is not providing input; they are initiating an action.

Either inside or outside a form, a toggle button implies a different interaction than a checkbox. Whereas users should not expect any state change to your application when they merely select or deselect a checkbox, it is common for interactions to a toggle button to have an immediate state-changing effect.

For example:

- **Settings:** Switch controls are often found in system settings, where changing a toggles's on/off status causes the corresponding setting to be immediately changed in response, without needing to submit or save those changes.
- **In-page effects:** Another common use of toggle buttons is initiating an in-page effect, such as a list filter or a display mode toggle. There is (usually) no need to submit the change; it is obvious to the user because of its immediate effect on the page.


But be careful not to make an unexpected change of context [^1] to a webpage when a user interacts with a form input. This can create barriers for users who may not be able to perceive or understand the change or how to control it. If a user's interaction will cause a navigation action, alter the structure or content of the page, or move the keyboard focus, you must warn the user or provide a secondary control like a submit button that indicates that a change of context will occur.

### Look clickable

A toggle button is usually operated with a click interaction like a button. However, it has some visual similarities to a slider, having a horizontal track and a handle that moves from one side of that track to the other. Avoid creating affordances that imply a sliding interaction since this won't be supported at an implementation level.

Designing a toggle button interface that invites the user to hold the mouse down and drag when that interaction is not supported will cause the interface to feel broken and frustrating, especially for users with low experience or cognitive impairments. Switch controls should be clickable and look clickable.

### Readable and consistent labels

Users who rely on voice control software to interact with webpage controls may speak the accessible name of an onscreen element to tell their assistive technology which element to move focus to and to activate it. For this reason labels should be readable and meaningful. Label a toggle button as you would a checkbox, with text that clearly and consistently describes the condition being turned on or off.

Don't toggle the label text as you toggle the button's state or try to include the button's current state within the label. For example, suppose there is a toggle button with a label that toggles between "Spoilers hidden" and "Spoilers visible." When a screen reader user interacts with this control, they will hear "Spoilers hidden, off" and "Spoilers visible, on."

If you don't want spoilers, should "Spoilers hidden" be off or "Spoilers visible" be on? This double logic is likely to confuse users, particularly those with language or reasoning difficulties. To avoid creating understandability barriers, keep the current state of the toggle button separate from the control's label.

:::figure
<img class="invert-when-dark" src="/static/img/guides/toggle-button/spoilers.svg" style="max-width: 20rem; background: white" alt="Switch controls in the off and on state labeled 'Show spoilers.' A circle-slash icon on the handle shows it is off. A checkmark icon shows it is on.">

-- An illustration of a toggle button that uses the handle's position, the track color, and iconography to convey the current state of the control. The label is kept simple and consistent, independent of the the toggle's state.
:::

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for toggle buttons has defined the following:

- What readable text should be used for a toggle button, independent of the buttons's current status?
- How will the current status of the toggle button be communicated? 
- How will this status be perceived by users with color perception deficits, screen reader users, or whilst in high-contrast color mode?
- What fallback (if necessary) will be provided when JavaScript is not available?


## Developer notes

### HTML

#### Buttons and inputs

Which HTML element is the best semantic fit for the basis of a toggle button? We find two different HTML elements fit for this purpose: a `<button>` element and an `<input>` element with `type="checkbox"`. Both elements support mouse and keyboard interactions out of the box. Checkboxes have the benefit of a browser-managed on and off state.

Your decision should be based on the context and, therefore, the user's expectations. 

- Use an `<input>` element with `type="checkbox"` when the control is soliciting _input_ from the user as part of a `<form>`. An input naturally implies an act of data collection. A checkbox also benefits from the fact that the browser can record the on and off state automatically.
- Use a `<button>` element when the control is not part of a form. Generic buttons are well-established interactive controls for in-page effects. A `<button>` element does not imply data collection but rather action. Buttons, however, have no in-built way to manage state, so this must be added using JavaScript. This is an acceptable limitation when the action of the button is also dependent on JavaScript.

#### Labels versus states

Don't mix a control's state into its label. This can confuse and create barriers for some users. The example below shows a checkbox labeled "On. " This does not adequately explain _what_ is on to the user.

```html
<!-- don't do this -->
<label>
  <input type="checkbox" class="toggle-button" name="notifications">
  <span class="on">
    On
  </span>
  <span class="off" hidden>
    Off
  </span>
</label>
```

In the following example, the label for the toggle button is separate from any text used to show the current status of the toggle. We use the `aria-describedby` attribute to link the status text with the `<input>` element.

```html
<!-- possibly do this -->
<label for="notifications">
  Notifications
</label>
<input
  type="checkbox"
  class="toggle-button"
  name="notifications"
  id="notifications"
  aria-describedby="notifications-status"
>
<span id="notifications-status">
  <span class="on" hidden>
    On
  </span>
  <span class="off">
    Off
  </span>
</span>
```

CSS or JavaScript is required to manage which status text is visible in the previous example.

```css
[type="checkbox"]:not(:checked) + #notifications-status :first-child,
[type="checkbox"]:checked + #notifications-status :last-child {
  display: none;
}
```

In fact, the status text may be unnecessary since screen readers will already announce the on or off state of any checkbox, and sighted users can perceive the toggle's status based on the position of the handle and any iconography used in the interface.

### A working example

This demonstration uses an `<input>` element with `type="checkbox` as the base HTML element for the toggle button, so it would be appropriate to use it within a form to collect user input.

:::div{.demo}
  {{ include "_pages/pro/demos/toggle-button/toggle-button-checkbox.html" }}
  <footer><a class="demo-link" href="/pro/demos/toggle-button/toggle-button-checkbox">Open demo page with source code</a></footer>
:::

:icon[flag] Note that the above demonstration uses some techniques documented in our [Checkboxes and Radio Buttons](/pro/guides/patterns/checkbox-radiobutton) Guide.

Using the same CSS file, the next demonstration uses a `<button>` as the base HTML element for the toggle button. JavaScript is required to manage the on or off state of the button. This approach would be suited for a control that did not collect user input and whose effects were implemented with JavaScript.

:::div{.demo .needs-js}
  {{ include "_pages/pro/demos/toggle-button/toggle-button.html" }}
  <footer><a class="demo-link" href="/pro/demos/toggle-button">Open demo page with source code</a></footer>
:::

## Testing notes

### Test summary

When evaluating toggle buttons for accessibility, add these checks to your usual testing process:

- When the toggle button receives keyboard focus, this should be visually indicated by a change with sufficient contrast and indication area.
- When using a keyboard to navigate, the toggle button should be reachable with the <kbd>tab</kbd> key. You should be able to fully operate any non-disabled toggle button with the keyboard only, for example, to change its state using the <kbd>space</kbd> key.
- The toggle button should be announced using a screen reader with the correct control name, label, and state.
- When a user overrides the web page's `font-size` to improve readability (up to 200%), the toggle button should adjust to remain visually connected with the text that labels it.
- When viewing the toggle button in a high-contrast mode or other forced-color mode, all its possible states should be perceivable.

[^1]: See WCAG Success Criteria 3.2.2, regarding [changes of context](https://www.w3.org/TR/2008/REC-WCAG20-20081211/#context-changedef) initiated by form controls: "Changes in context include changes of: user agent; viewport; focus; content that changes the meaning of the Web page. Note: A change of content is not always a change of context. Changes in content, such as an expanding outline, dynamic menu, or a tab control do not necessarily change the context, unless they also change one of the above (e.g., focus)."