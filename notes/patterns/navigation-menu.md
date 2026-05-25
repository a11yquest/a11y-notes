---
title: Navigation Menu
description: A classic drop-down style navigation menu, perfect for site links.
section: patterns
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
  published: "2024-05-03"
  changes:
    "2025-01-11": Added link to ACT (testing rules) page for this topic.
    "2024-10-08": Renamed to make a distinction with Application-style Menu clear. Reworded text accordingly and added link to application-style menu demo. 
assets:
  css: [ "_pages/pro/demos/menu/navigation-menu.css" ]
  js: [ "_pages/pro/demos/menu/navigation-menu.js" ]
related:
  "Test Criteria": /pro/tests/navigation-menu
---

## Introduction

A navigation menu is a user interface pattern allowing users to hide and show navigation links by toggling a control element.

## Designer notes

### What's a menu?

The navigation menu pattern refers to an interaction in which a control is activated to reveal a list of navigational options. The options appear overlaid above any other content on the screen. This primarily functional definition is based on [interface design of menus in computers](https://en.wikipedia.org/wiki/Menu_(computing)) but has been widely adopted for use in web design.

The meaning of the word "menu" has become blurred to the point that nearly any list-like thing that pops up or drops down can be called a "menu" by somebody. However, imprecise language can cause confusion and inaccessible implementations when designing for assistive technology. For example, labelling something as a "menubar" creates a very specific set of expectations for how a screen reader user can interact with the component. [^2]

A _true_ menu will be presented to screen reader users not as a "button" and "link" but as a "menu" and "menu item," with no mention of the underlying HTML element being used. The reason is that these are meant to be used for _application-style_ menus with purely function-based options, like the well-known "Cut," "Copy," and "Paste" options in an "Edit" menu of a word processor.

### What's not a menu?

Navigation links should not try to mimic all the functionality of an application menu interface. A list of links, for example, would be _less_ usable if it followed all the expected interactions of an application menu. The added complexity would only obscure what would otherwise be an already well-understood convention: a list of links.

You may need to base your approach on your own user testing and any conventions you already have on your website. [^1]

### What we mean by navigational menu

We are careful to describe this pattern using the word "navigation" to distinguish it from a true application-style menu. Our recommended implementation uses no menu semantics, relying instead on `navigation` and `link` semantics while adding some helpful keyboard assistance.

### Accessibility experience

A focus indication must appear when a keyboard user encounters the control for a navigation menu. Opening and closing the associated menu must be possible by pressing the <kbd>enter</kbd> or <kbd>space</kbd> keys.

:icon[flag] Learn more about focus indication in our [Focus Indication](/pro/guides/practices/focus-indication) Guide.

It should be possible to <kbd>tab</kbd> from one navigation menu control to the next without requiring the user to traverse across every link in every intervening menu.

When a menu is opened, the focus should automatically move to the first link.

Pressing the <kbd>escape</kbd> key must close the currently focused menu and move focus back to the element used to open it.

#### Screen readers

When a screen reader encounters a menu control, it should announce that it is a button and currently "collapsed" or "expanded." The screen reader should also announce the menu control's label.

#### Voice control

When a voice control user speaks the command "click," followed by the label of a menu control, the expanded or collapsed state of the corresponding links should be toggled.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for a menu has defined:

- What interactions will be supported for navigation menu items, for example, if an item is a link but also controls the opening and closing of a submenu? Will navigation lists expand when hovering the control, clicking the control, or both? Will this be different on touch screens?
- Confirm the expected keyboard navigation order and what focus indication will be visible.
- Will navigation menus be exclusive, meaning only one can be open simultaneously?

## Developer notes

### HTML structure

Navigation menus should use HTML `<nav>` element semantics. You may provide a label by referencing a visually hidden heading element.

```html
<nav aria-labelledby="navmenu-title">
  <h2 id="navmenu-title" class="visually-hidden">Site Links</h2>
  ...
<nav>
```

The menu control will be a simple button, with some ARIA added to describe the collapsed or expanded state to screen reader users. The menu items will be a list of links, forming the navigation promised by our use of the `<nav>` element.

```html
<button id="articles-menu" type="button" aria-expanded="false">
  Articles
</button>
<ul aria-describedby="articles-menu">
  <li><a href="#news">Latest News</a></li>
  <li><a href="#tutorials">Tutorials</a></li>
</ul>
```

Note that JavaScript must toggle the `aria-expanded` value when the button is clicked or the user closes the menu another way.

### Demonstration

:::div{.demo .needs-js}
  {{ include "_pages/pro/demos/menu/navigation-menu.html" }}
  <footer><a class="demo-link" href="/pro/demos/menu/navigation-menu">Open demo page with source code</a></footer>
:::

We also created an [application-style version](/pro/demos/menu/menu-popover) of the menu that uses the new Popover API.

## Testing notes

### Test summary

When evaluating a navigation menu for accessibility, add these checks to your usual testing process:

- Using only the keyboard, it must be possible to operate and use all content within the navigation menu interface, for example, pressing the <kbd>space</kbd> or <kbd>enter</kbd> when a navigation menu control element is focused should toggle the expanded state of the related links.
- When a navigation menu control element is encountered, a screen reader should announce the accessible name of the control and the state, for example, either "expanded" or "collapsed."
- Any content in an expanded navigation menu must be visible and accessible to assistive technology. Content in a collapsed menu must not be visible or accessible to assistive technology.
- When a navigation menu control has keyboard focus and is activated to open a menu, the focus should move to the first navigation menu item.
- If a navigation menu item has keyboard focus and the navigation menu is closed, by pressing the <kbd>escape</kbd> key or clicking outside the expanded content, the focus should move back to the navigation menu control element used to open it.
- It must be possible to read all content in a navigation menu when the document's font size is forced to display at 200% of its default size. This must be true on the narrowest viewport you support.
- It must be possible to determine the current state of a navigation menu visually, either expanded or collapsed. This must be true even when forced color mode is in effect.
- Activating a navigation menu control using voice control software must be possible by speaking "click" and the visible name.

[^1]: When we reviewed navigational menus on several top websites we consider to have good accessibility awareness, we found a mix of approaches being used or recommended. Some presented navigational menus using the `menu` and `menuitem` semantics (NetFlix, Adobe Spectrum, and Deque, for example). In contrast, others stuck to the `navigation` and `link` semantics (NY Times, Mozilla, BBC, Sainsbury's, US Department of Health & Human Services, and GitHub). There is not a single convention in general use. This may have changed since the time we last checked.
[^2]: The [WAI-ARIA Authoring Practices Guide (APG)](https://www.w3.org/WAI/ARIA/apg/patterns/menubar/) specifies the expected keyboard interactions for components with `role="menu"`, which includes using <kbd>enter</kbd> or <kbd>space</kbd> to open the menu and <kbd>escape</kbd> to close it (and return focus to the opening control), <kbd>up</kbd> and <kbd>down</kbd> arrow keys to navigate between menu items arranged in a vertical orientation, <kbd>home</kbd> and <kbd>end</kbd> keys to move to the first and last items, and <kbd>enter</kbd> or <kbd>space</kbd> to activate a selected menu item. Typing a printable character should move focus to the menu item starting with that character.