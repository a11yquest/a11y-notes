---
title: Skip Link
description:  How to design and build an accessible skip link for your web pages.
section: patterns
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [ian]
  published: "2023-09-03"
  changes:
    "2024-02-22": Based on reviewer feedback, a note was added to clarify the applicability of WCAG Success Criterion 2.4.1 conditions; a note was added regarding WCAG Success Criterion 1.4.13; a note was added regarding Dragon Naturally Speaking and <code>z-index</code> limits.
assets:
  css: []
  js: []
related:
  "Test Criteria": /pro/tests/skip-link
---

## Introduction

A skip link allows users who navigate by keyboard to easily bypass boilerplate elements near the top of the page, such as navigation menus or standard header content. Activating the skip link should move the keyboard focus directly to the page's most relevant and meaningful content.

Most websites have a header containing site-wide branding, navigation, and search elements at the top of every page. This type of content contains a large number of web links, so users who navigate by pressing the <kbd>tab</kbd> key may have to traverse all of them before getting to the primary content, application, or feature of the page – the reason they visited that page in the first place. Providing a way for these users to bypass that header block is a basic accessibility requirement. [^1]

## Designer notes

### Hide and show

It isn't an accessibility requirement that you hide a skip link when it is not in use, but the common convention is that websites only show the skip to keyboard navigators. In that case the skip link will only appear when a user moves the keyboard focus to it and will return to hidden once the keyboard focus moves away. If you follow that convention, consider where it will appear and how that may obscure or affect the content around it. [^2]

### Placement is important

Position the skip link prominently at the beginning of the page so it's easy to get to and easily noticed. Consider that people who use screen magnification may only see a small portion of the screen at any given time, so position the skip link where it is most likely to be seen. It should be the first interactive element encountered when using the keyboard to navigate the page. However, it may need to come immediately after components that ask for user consent for legal compliance reasons.

### Use a good label

Choose a concise and descriptive label for the skip link. Ensure the link text indicates its purpose and destination to assist users in understanding where they will be taken. This is not a time to be cute or creative; follow conventions such as: "Skip to Content" or "Jump to Main Content." 

### Easy to see

You can make your skip link easier to see by using a bold font style, applying a solid color as the background, or adding a visually-distinctive border around the skip link component. Ensure that the font size is large enough to be easily read by users with visual impairments.

Choose colors for the skip link that provide sufficient contrast against the background color or surrounding elements. High contrast helps users with limited sight perceive and differentiate the skip link from the rest of the page. Use color contrast tools to measure contrast; aim for at least a 7 to 1 contrast ratio of foreground colors to the background.

### Targets

A skip link should lead users to a specific and useful target on the page, usually the main content area. Ensure the target element has appropriate focus management to receive focus when the skip link is activated. Some especially complex websites may have multiple skip link targets: such as "Skip to navigation" or "Skip to footer." Only do this if you know it to be more of a benefit to your users than a complication; it rarely is.

### Keyboard Accessibility

It is essential to ensure that the skip link is fully accessible and functional using only the keyboard. Users should be able to easily navigate to the skip link using the <kbd>tab</kbd> key and activate it using the <kbd>enter</kbd> key or <kbd>space</kbd> key.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for skip links have defined:

- Whether or not it should be hidden initially.
- The position on the screen of the skip link component when it is visible.
- The focus style of the link.
- The text of the skip link.
- The target of the skip link.


## Developer notes

### HTML structure

The skip link should, as the name implies, be an intra-page link so that it can receive keyboard focus. Place it as near to the top of the page as possible, ideally before all other focusable content.

The `href` attribute of the skip link should refer to the `id` of an element wrapping the primary content on that page, typically the `<main>` element.

The `<main>` element can be made programmatically focusable using the `tabindex` attribute with a `-1` value.

```html
<body>
  <a class="visually-hidden skip-link" href="#main">
    Skip to Main Content
  </a>
  
  <header>
    Site-wide header content here.
    <nav>link link link</nav>
  </header>
  
  <main id="main" tabindex="-1">
    <h1>The Main Content</h1>
  </main>
```

### Style

The skip link is initially visually hidden using CSS to make it accessible to screen readers but not visible to sighted users. When the skip link receives focus via keyboard navigation, it becomes visible.

The skip link is positioned to sit above the rest of the web page content, in the upper-left corner using `position: absolute` and a small `top` and `left` value. We chose an arbitrarily high value the `z-index`; you should choose any number that will be sufficient for your own web page. [^3]

```css
/* initially visually hidden unless focused */
.visually-hidden:not(:focus):not(:focus-within) {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0,0,0,0);
  white-space: nowrap;
  border: 0;
}

.skip-link {
  display: inline-block;
  position: absolute;
  top: 0.5rem;
  left: 0.5rem;
  min-height: 2.75rem;
  padding: 0 1rem;
  display: flex;
  align-items: center;
  z-index: 99;
  background-color: white;  
  color: black;
  border: var(--border-width-heavy) solid currentcolor;
}
```

:icon[flag] Learn more about visually hiding content in our [Hiding Things](/pro/guides/practices/hiding-things) Guide.

## Testing notes

### Test summary

When evaluating a web page for an accessible skip link, add these checks to your usual testing process:

- If the skip link is visually hidden in its default state, check that it is not visible when the page loads.
- Ensure that the skip link can receive keyboard focus by navigating using the <kbd>tab</kbd> key. It should be the first focusable element encountered when starting keyboard navigation (except for any required requests for the user's legal consent).
- Test that activating the skip link is possible with the keyboard only: using the "Enter" key or spacebar, for example.
- The skip link should have a high contrast and easy-to-see style when it is visible.
- Use a screen reader to confirm that the skip link label is announced properly to users. Ensure that the purpose and destination of the skip link are clear.
- Test if activating the skip link successfully bypasses repetitive or non-essential content, such as navigation menus or header sections. The skip link should lead directly to the most relevant main content of the page.

[^1]: WCAG 2.0 (level A) requires websites to provide a way for users to bypass any repeated content repeated across a set web pages in [Success Criterion 2.4.1, Bypass Blocks](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-skip.html). The definition of what constitutes repeated content and a set of web pages is, to an extent, a matter of judgement.
[^2]: WCAG 2.1 (level AA) [Success Criterion 1.4.13, Content on Hover or Focus](https://www.w3.org/WAI/WCAG21/Understanding/content-on-hover-or-focus.html) doesn't take into account that the content being made visible on focus is the same element that receives focus. As a result there are some interesting edge cases that can be open to interpretation. The best way to avoid failing against a very strict interpretation of SC 1.4.13 is to abide by the clause in the dismissible section: "does not obscure or replace other content".
[^3]: Using `z-index` values of `100` or higher can interfere with the tooltips that Dragon Naturally Speaking software adds. Because of the way `z-index` stacking contexts work, it's rarely a problem to keep values positive but low, `1` for example. Avoid using values over `99`.