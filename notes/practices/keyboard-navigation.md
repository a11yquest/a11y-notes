---
title: Keyboard Navigation
description: Getting keyboard navigation right is a huge part of any accessible interface. We'll show you how to create fully functional and intuitive interfaces; no mouse required.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [ian]
  published: "2023-09-03"
  changes:
    "2024-02-25": Added section to describe navigating using devices that are not keyboards.
    "2024-02-24": Based on reviewer feedback added clarification regarding use cases for <code>tabindex="-1"</code> attribute.
assets:
  css: []
  js: []
---

## Introduction

Some users find navigating and interacting with a web page using a keyboard easier than a mouse. For users with motor-control conditions like hand tremors, joint injuries or disease, or limb differences, and for users who cannot see the screen, using a mouse may be difficult or impossible.

Many assistive input devices, such as a switch control, [^1] can emulate a keyboard, translating the user's input into keyboard equivalents. Because keyboard navigation is so important to so many users with disabilities, it is critical to understand and plan how each part of your web page will work with keyboard navigation. Providing a way for users to interact with your website via a keyboard is a basic accessibility requirement. [^4]

## Designer notes

### The keyboard focus point

Users may utilize various key presses or keystroke combinations to move a virtual **keyboard focus point** around the web page. Screen reader users are a prime example of these users who rely on the keyboard. For example, screen reader software can translate the focused content into Braille or voice, which blind users can perceive.

Developing a designed experience for users who rely on the keyboard that is intuitive, predictable, and usable will help users control the keyboard focus point as it moves around the web page.

### Focus indication

It's important to remember that not all screen reader users are blind, and most users who rely on the keyboard can see or partially see their displays. These users all rely upon a visual **focus indicator** to know which element currently has focus.

:icon[flag] Learn more about designing an accessible focus indicator in our [Focus Indication](/pro/guides/practices/focus-indication) Guide.

### Not all keyboard navigators have a keyboard

The idea of a focus indication point that moves forward or backwards across a series of web page elements has been found to be useful to a range of users who do not operate a mouse. As long as the user can communicate that they want to advance to the _next_ focusable element, or back to the _previous_ one, they can navigate using this model.

- **Switch control:** May look like a joystick, a game controller, or a single button. The device can be tapped or nudged in a variety of ways, with a finger, a head movement, for example, or by sending a sip or puff of air through a plastic tube.
- **Braille display:** Use a series of small physical pins to create refreshable Braille text that can be read when the user moves their fingertips across the display area. A series of buttons on the device, similar to a game controller, allow the user to send input to the computer.
- **Touchscreen:** Users of touchscreen devices may enable software to detect finger swipes or other touch gestures which are interpreted similarly to the input sent by a switch control.

At a technical level, these hardware and software technologies translate user input into the equivalent of a <kbd>tab</kbd> key press. So making an interface that works well with a keyboard, particularly the <kbd>tab</kbd> key, will benefit a huge variety of users, even if they don't physically use a keyboard.

### Tab order

Tab order refers to the sequence in which focusable web page elements receive keyboard focus when users navigate using the <kbd>tab</kbd> key. These users must proceed linearly from one focusable element to the next, like jumping across a string of stepping stones.

While the default tab order is determined by the web page's layout of the HTML elements, it can be overridden in exceptional cases. However, such overrides should only be made when they are shown to improve predictability and usability for users.

You can test the tab order of your web page by enabling it in your web browser. [^2] This will allow you to press the <kbd>tab</kbd> key to move the keyboard focus point forwards to the next focusable element and the <kbd>shift</kbd> <kbd>tab</kbd> key combination to move it backwards to the previous focusable element. A visible focus indicator should make it obvious which element currently has the keyboard focus. Users will expect the keyboard focus point to move in reading direction order, from left to right and from top to bottom, depending on the web page language.

Design a focus order that maximizes predictability and usability for more complex interactions involving **custom components**, such as a branching menu and submenu or a list of grouped selectable elements. Consider this in the context of users who can see the display and those who may experience it as Braille or voice.

### Layout

The layout of your web page is the primary way to control tab order. You can use tools and browser extensions to visualize this order. For example, the [homepage of the United Kingdom Government](https://www.gov.uk/), pictured below, [^3] shows that the search component is **nine** <kbd>tab</kbd> stops away from the top of the page. If you consider the search feature the primary use case for a web page, would a different layout make it easier to navigate to that component via the keyboard? By comparison, the [homepage of the Canadian Government](https://www.canada.ca/en.html) has a search component that is only **five** <kbd>tab</kbd> stops away from the top of the page while [Google](https://www.google.com/)'s Search component is **zero** <kbd>tab</kbd> stops away.

:::figure
<picture>
  <source srcset="/static/img/guides/focus/taborder-govuk.webp" type="image/webp">
  <img src="/static/img/guides/focus/taborder-govuk.jpg" alt="">
</picture>

-- This graphic visualizes a user's route when using the <kbd>tab</kbd> key to navigate the Gov.UK homepage. This shows that they will need to press the <kbd>tab</kbd> key nine times to move the keyboard focus point to the "Search" component.
:::

### Focus versus activate

When considering keyboard navigation and interaction, keep in mind the difference in user intention when focusing on an interactive element versus activating it. To give an example from the perspective of a mouse user, it is the difference between hovering the cursor over a button versus pressing the mouse to click that button. Think of moving the keyboard focus as a mouse hover; it indicates a different intention than clicking the element.

Keyboard users can use the <kbd>spacebar</kbd> key and / or the <kbd>enter</kbd> key to activate a control after they move focus to it, for example, to click a button, follow a link, or open a menu. Don't design an interaction where a control activates merely because it receives focus.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for keyboard navigation has defined:

- What is the expected tab order of focusable elements on the web page if it doesn't follow the natural layout?
- In the case of custom components, what key presses and key combinations should activate or operate the component actions?
- How the keyboard focus indicator should be presented.


## Developer notes

### HTML structure

#### The `tabindex` attribute

Using a layout that presents web page elements in the natural order in which they are defined in the HTML source code is the best way to ensure that users who rely on the keyboard will find the tab order intuitive, predictable, and usable. In exceptional cases where the visually presented layout must be different than the HTML source order, you can use the HTML `tabindex` attribute to control the tab order. 

The `tabindex` attribute can have three types of values:

- **A negative value:** An attribute and value like `tabindex="-1"` will remove a normally focusable element from the tab order. (_Any_ negative value will have the same effect.)
- **A value of zero:** An attribute and value of  `tabindex="0"` will add a normally unfocusable element to the tab order, according to its position in the web page layout.
- **A positive value:** An attribute and value like  `tabindex="1"` will add an element to the tab order in the position indicated by the attribute value. So a value of `1` would indicate that it should be the _first_ element in the tab order and `3` would make it the _third_, and so on. While this will technically work, it is never a good idea because it makes the web page maintainer responsible for manually keeping all the surrounding focusable elements in a logical tab order. 

An example use case for the HTML `tabindex="-1"` attribute is when you want to make an element focusable programmatically using the `focus()` method or using in-page links to, for example, a heading, but exclude it from the natural tab order. In complex web applications, there may be cases where you need to programmatically move focus to a specific element for a particular user interaction. By setting `tabindex="-1"` on the target element, you enable it to receive keyboard focus without interfering with the rest of the page's natural tab order.

An example use case for the HTML `tabindex="0"` attribute is when you need specific elements that are normally unfocusable to receive focus. An example would be to make it possible to tab to a normally non-focusable element like a `<span>` acting as a control for a custom component. While this can be made to work, it is almost always easier and more accessible to use a more suitable focusable element instead, like a `<button>` element.

> [!WARNING]
> Using a positive `tabindex` is widely considered an anti-pattern because it creates a maintenance problem: the job of manually preserving an accessible tab order as the web page elements evolve over time. Since every `tabindex` is global to the entire web page, difficult-to-control accessibility bugs can easily arise with hard-coded positive `tabindex` values; consider the headache of multiple elements all with the same positive `tabindex` value and content that dynamically updates after the page loads. Instead, change the layout of elements in the HTML source code and let the browser manage the tab order for you. It is guaranteed to get it right more often than you will.

#### Prefer natively focusable elements

When building interactive components, use natively focusable elements as their basis. By using a native `<button>` element, for example, as the interactive element in your component, you gain a host of built-in features, including full keyboard accessibility.

Starting with a more generic element, for example, a `<span>` or `<div>`, will result in an inaccessible experience by default since they won't be keyboard focusable. The example below illustrates the extra complexity required to make a generic element as usable to a keyboard as a `<button>`.

```html
<!-- do this -->
<button
  class="menu-opener"
  onclick="menu.open()"
>
  Open Menu
</button>

<!-- don't do this -->
<span
  class="menu-opener"
  role="button"
  tabindex="0"
  aria-label="Open Menu"
  onclick="menu.open()"
  onkeydown="if (event.code === 'Enter' || event.code === 'Space') this.click()"
>
  Open Menu
</span>
```

#### The `autofocus` attribute

In exceptional cases, where a web page has a singular purpose, such as a sign-in page, the keyboard focus point can be initially set to a specific form input element if it improves usability. There is no need to try manipulating the tab order; use the `autofocus` attribute instead.

The example below shows the `autofocus` attribute on the `username` input, meaning when the web page loads, the keyboard focus point will automatically be on that element. This saves users from having to tab over any links or other focusable elements that may appear above the form input, and they can immediately start typing their credentials.

```html
<form>
  <label>
    Username
    <input name="username" autofocus>
  </label>
  <label>
    Password
    <input name="password">
  </label>
  <input type="submit">
</form>
```

#### Focusable but visually hidden

If you have visually hidden content within a web page, be aware that this won't prevent users from using keyboard navigation to move the focus point to any focusable elements within that content, which will mean the focus indicator could become hidden too. This is an accessibility problem: the focus point must always be visible when users navigate by the keyboard.

:icon[flag] Options and techniques for managing this are discussed our [Hiding Things](/pro/guides/practices/hiding-things#hidden-but-focusable) Guide.

### Style

#### Do not hide the focus indicator

Your design requirements should document how to present the focus indicator (sometimes called the "focus ring"). Removing the focus indicator creates serious accessibility barriers for many users. Alternatively, you can modify the `outline` appearance to better align with your design aesthetic or replace it with an alternative focus indicator.

:icon[flag] Learn more about implementing an accessible focus indicator in our [Focus Indication](/pro/guides/practices/focus-indication) Guide.

### Function and behavior

#### Navigation and action keys

While the specific keyboard interactions required for a custom web component will vary based on its purpose, functionality, and design, there are basic navigation and action keyboard conventions you should follow:

- **Tab Navigation:** The interactive components must be accessible to receive keyboard focus using the <kbd>tab</kbd> key in the web page's tab order.   
- **Enter or Spacebar Activation:** Users should be able activate or open the component using the <kbd>enter</kbd> key or <kbd>spacebar</kbd> key. This is particularly important for components like buttons, checkboxes, or toggles.
- **Arrow Key Navigation:** If your component has a list or selectable options, users should be able to navigate through available options using the arrow keys (<kbd>up</kbd>, <kbd>down</kbd>, <kbd>left</kbd>, <kbd>right</kbd>).
- **Escape Key Exit or Collapse:** If your component expands or opens sub-content, such as a menu or panel, users should be able to collapse or close it using the <kbd>escape</kbd> key. This should allow users easily and return to the previous focus position.

## Testing notes

### Test summary

When evaluating a web page for keyboard navigation accessibility, add these checks to your usual testing process:

- Test the web page's functionality using only the keyboard, without a mouse or other pointing devices: ensure that all interactive elements, links, buttons, form controls, navigation, and custom components can be accessed and operated using only the keyboard.
- Check that non-interactive elements, such as images, text blocks, and headings, are not focusable via keyboard navigation unless they have interactive or actionable functionality associated with them.
- Using the <kbd>tab</kbd> key to navigate to focusable elements, confirm that the tab order follows an intuitive, reading-order flow. The keyboard focus point should not become hidden, jump around to random elements, or move in unexpected directions.
- Check for focus traps -- scenarios where the keyboard focus point cannot be moved away from a component.
- Check that the focus indicator is not removed and that it clearly visually indicates the element's focused state.
- Test for any special keyboard functionality implemented on the web page, such as shortcut keys or keyboard combinations. Ensure they are documented and accessible and don't interfere with any standard keyboard navigation.
- Test with assistive technologies like screen readers or keyboard emulators to verify that the web page is fully accessible and functional with these tools. 

[^1]: Christopher Hill demonstrates how to use a switch controller, _video_, [YouTube](https://www.youtube.com/watch?v=--Jakgk3tpA).
[^2]: Find out how you can use the <kbd>tab</kbd> key to navigate to all controls on the screen: [Use your keyboard like a mouse with Mac](https://support.apple.com/en-gb/guide/mac-help/mchlp1399/mac), MacOS User Guide.
[^3]: This visualization was made using the free [Taba11y](https://chrome.google.com/webstore/detail/taba11y/aocppmckdocdjkphmofnklcjhdidgmga?hl=en) web extension for Chrome.
[^4]: WCAG 2.1, level A, requires websites to provide a way for users to interact with and operate a web page using only a keyboard in [Success Criterion 2.1.1 "Keyboard"](https://www.w3.org/WAI/WCAG21/Understanding/keyboard.html). A very limited number exceptions to this requirement are allowed for interactions that cannot be comparably experienced using a keyboard interface.