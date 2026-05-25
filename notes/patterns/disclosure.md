---
title: Disclosure
description: Hide content that may not interest everyone and allow users to disclose it if they wish.
section: patterns
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
  published: "2024-02-14"
  changes:
    "2025-01-11": Added link to ACT (testing rules) page for this topic.
    "2024-03-03": Updated CSS used in the demonstration to make it more compatible with the demonstration used in the Accordion Guide. Clarified information regarding semantics and the <code>summary</code> element.
assets:
  css: [_pages/pro/demos/disclosure/disclosure.css]
related:
  "Test Criteria": /pro/tests/disclosure
---

## Introduction

The disclosure pattern presents an interactive control that can be activated to expand and collapse a panel of related content.

## Designer notes

Hiding content behind a disclosure interface delivers both benefits and barriers. By temporarily hiding long passages of content that most users may not be interested in, you can reduce cognitive load for users. However, the additional effort required to interpret and operate the interface may offset this benefit.

> [!NOTE]
> In our opinion, disclosure components are generally overused. One perfectly justified use case is hiding "spoilers" or similar content warning protected information that users might have a good reason for _not_ wanting to accidentally read. 

### Don't overuse

It's important not to overuse the disclosure pattern. It can make it difficult for users to find the information they need. Reserve this pattern for supplementary content or when it improves the overall usability and accessibility of the page.

### Look like what you do

A disclosure control should not look like a link or button. This can give users the impression that the web browser will load a new page if they click on it. User research [^3] indicates that this can be a barrier for users who may confuse the disclosure control for a web link or a form submit button.

To address this, our demonstration disclosure control element includes a prominent caret icon [^4] and applies a border to the interactive area rather than underlined text.

### Consider use cases

Limit the content you hide within a disclosure component to simple supplemental information. A range of everyday use cases are made more difficult or impossible by a disclosure interface:

- **Printing:** To print all content on a page with hidden sections, the user must open each hidden section first. Alternatively, allowing a user to hide content from being printed may also be beneficial.
- **Searching:** When using the browser to do an in-page search for a term hidden by a disclosure pattern, some browsers (of those we tested) will erroneously report that the term does not exist on the page.
- **Sharing:** Sharing an in-page link directly to content hidden by a disclosure pattern may be impossible, depending on which browser the person you are sharing the link with uses.
- **Reloading:** If a disclosure pattern controls a form, reloading the page to display a form error becomes more confusing if the form error is in a hidden section. 

### Assistive technology experience

Users of assistive technology must be able to access all content within a disclosure pattern. This should be true even if JavaScript is unavailable.

An assistive technology user must be able to:

1. **Focus controls:** Move the keyboard focus to each disclosure control used to expand and collapse the related content.
2. **Perceive labels:** Read the text label of a disclosure control. A screen reader may also indicate that the component is a "disclosure" control, though some may say "disclosure triangle," "button," or "summary."
3. **Determine state:** Perceive whether the disclosure component is collapsed or expanded.
4. **Toggle state:** Using a mouse, keyboard, or voice control, activate the disclosure control to toggle the expanded state.
5. **Access content:** After expanding the disclosure control, perceive the revealed content.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for a disclosure interface has defined the following:

- What text will be used as the label for the disclosure control element?
- How will the disclosure control's keyboard-focused, expanded, and collapsed states be visually indicated? How will these indicators be visible and understandable without color or in a forced-color display mode where background colors may be removed or overridden?
- What is the expected navigation experience for keyboard-only users?
- When JavaScript is unavailable, how will the content be presented to users, including those relying on assistive technology?


## Developer notes

### HTML

#### Using native elements

HTML5 introduced native elements that directly implement all the requirements of a disclosure interface in modern browsers. Support for the HTML `<details>` and `<summary>` elements is very good in almost all browsers and assistive technology. [^1]

```html
<details>
  <summary>Tell me more</summary>
  Okay. Here you go…
</details>
```

#### Label disclosure control

For assistive technology, the label for controlling a disclosure element is determined by its accessible name. This is generally the text or text alternative in the case of images, inside the first `<summary>` element in the `<details>` element (although this can be overridden by ARIA attributes).

If the `<summary>` element is empty or missing, the value defaults to the word "details". Providing a meaningful accessible name is important for users who rely on voice control software and who will say this name to identify and interact with the control.

#### Indicate the state

The state of the disclosure component, either expanded or collapsed, must be visually discernible and detectable by assistive technology such as a screen reader. Browsers provide a native status indicator, called a marker. It appears as a black triangle, either right-pointing when collapsed or down-pointing when expanded.

Adding a custom status indicator requires hiding or removing the built-in one; any effort to re-style the built-in marker will be limited. [^5]

Browsers will remove the built-in marker from a `<summary>` element if you set the CSS `display` property on the `<summary>` to anything other than `list-item`. (This feature is more often a way of _accidentally_ removing the built-in marker, we suspect.) Alternatively you can set the CSS property `list-style` to `none` on the `<summary>` element. The Safari browser, however, uses a non-standard CSS pseudo-element `::-webkit-details-marker` to target the marker. Setting the CSS property `display: none` on this pseudo-element will remove it.

Be aware that older versions of the FireFox [^6] browser may not always announce the expanded or collapsed state of the disclosure component via a screen reader once the default status indicator is removed. In our demonstration code we are careful to _visually hide_ the default status indicator without actually removing it.

Testing across your supported clients is recommended if you intend to remove the default status indicator.

Finally, when designing your own status indicator styles, don't rely only on changes in color or backgrounds since these are overridden when users enable forced color mode settings.

### A working example

:::div{.demo}
  {{ include "_pages/pro/demos/disclosure/disclosure.html" }}
  <footer><a class="demo-link" href="/pro/demos/disclosure">Open demo page with source code</a></footer>
:::

## Testing notes

### Test summary

When evaluating a disclosure interface for accessibility, add these checks to your usual testing process:

- Using only the keyboard, it must be possible to operate and consume all content within the disclosure interface, for example, pressing the <kbd>space</kbd> or <kbd>enter</kbd> when a disclosure control element is focused should toggle the expanded state of the content.
- When accessing a disclosure component a screen reader should identify it as such; you may hear "disclosure triangle," "button," or "summary" depending on the browser and screen reader.
- When a disclosure control element is encountered, a screen reader should announce the accessible name of the control and the state, for example, either "expanded" or "collapsed."
- Any content in an expanded disclosure interface must be visible and accessible to assistive technology. Content in a collapsed disclosure interface must not be visible or accessible to assistive technology.
- It must be possible to read all content in a disclosure interface when the document's font size is forced to display at 200% of its default size. This must be true on the narrowest viewport you support.
- It must be possible to determine the current state of a disclosure interface visually, either expanded or collapsed. This must be true even when forced color mode is in effect.
- Activating a disclosure interface control using voice control software must be possible by speaking "click" and the visible legend.

[^1]: The most recent [caniuse.com browser statistics](https://caniuse.com/details) for the `<details>` element is over 97% globally of all users.
[^3]: "…participants were concerned that they'd lose their progress if they clicked the perceived link." GitHub, [Details (Hidden text)](https://github.com/alphagov/govuk-design-system-backlog/issues/44#issuecomment-629122091).
[^4]: "Using a caret is definitely better than using no icon at all or a random icon in terms of conveying the expectation to stay on the page (and open an accordion); Using an arrow or a plus is not better than using no signifier at all." See _Accordion Icons: Which Signifiers Work Best?_ August 23, 2020, [Nielsen Norman Group](https://www.nngroup.com/articles/accordion-icons/).
[^5]: The `::marker` pseudo element is intended to be a plain text character or string. Consequently the [limited list of CSS properties](https://developer.mozilla.org/en-US/docs/Web/CSS/::marker#allowable_properties) are focused on text display: all `font` properties, the `white-space` property, `color`, `content`, `animation` and `transition` properties, as well as the `text-combine-upright`, `unicode-bidi`, and `direction` properties.
[^6]: See the [related issue from the Bugzilla](https://bugzilla.mozilla.org/show_bug.cgi?id=1783925) issue tracker: "with macOS Firefox + VO, if one were to style away the marker then no announcement of state is made at all, as the state change doesn't appear to be announced." This appears to be fixed in the current version.