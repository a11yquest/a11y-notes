---
title: Hiding Things
description: Dynamic interfaces that include hiding and showing web page elements? We explain the best techniques to manage visibility without compromising accessibility.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [ian]
    reviewer: [phil-sherry]
  published: "2023-07-26"
  changes:
    "2024-04-02": Based on reviewer feedback, modified hidden text in link example to include <code>aria-hidden</code> text.
assets:
  css: [_pages/pro/demos/hidden/font-zero.css, _pages/pro/demos/hidden/hidden.css]
---

## Introduction

While we usually talk about keeping content on a web page accessible, there are cases where we want to make content _inaccessible_ by hiding it in some way. The use cases for this can be grouped based on whom we are hiding content from.

1. **Content that is hidden both visually and from assistive technology.**  
   For example, an alert message in a closed state, a tab that is not currently selected, or a pop-up error message when no error is present.
1. **Content that is hidden visually but still accessible to assistive technology.**  
   For example, a piece of text that would add clarity to a screen reader user but which would be redundant to a sighted user.
1. **Content that is hidden from assistive technology but still displayed visually.**  
   For example, a purely-decorative graphic adding no context or meaning to the surrounding content. These elements serve only to improve the visual appearance of a web page and would be verbose to describe to a screen reader user.

## Designer notes

When developing a design consider adding accessibility annotations to explain situations where:

- Content may be hidden temporarily, and shown based on some action or state.
- Content should be hidden visually only and assistive technology, such as screen readers, will still have access to it.
- Content should be visible but hidden from assistive technology, such as screen readers.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for hidden content has defined:

- Which content should be hidden from all users and based on which actions or states.
- Which content should be hidden visually or from assistive technology, like screen readers.



## Developer notes

### Overview of techniques

The following illustrates how to implement each of the use-cases described above.

1. **Use a CSS declaration or HTML attribute to hide a web page element completely.**  
   The CSS declaration `display: none` or the HTML `hidden` attribute will both hide the content from all users, both visually and from assistive technology.
1. **Use CSS to hide a web page element visually only.**  
   This method uses a collection of CSS declarations to create a "visually-hidden" rule; when applied, it hides the content visually while it remains accessible to screen readers.  
1. **Use an ARIA attribute to hide content only from assistive technology.**  
   The ARIA attribute `aria-hidden="true"` will make the content unreadable by screen readers while not affecting its visibility to sighted users.
   
Note: Adding an HTML attribute of `aria-hidden="false"` to an element is equivalent to having no `aria-hidden` attribute on that element. You can't, for example, _unhide_ a child element within a hidden parent element.

```html
<p aria-hidden="true">
  This is hidden from assistive technology.
  <span aria-hidden="false">
    And so is this.
  </span>
</p>
```
   
### The `visually-hidden` CSS class

Many variations of so-called `visually-hidden` or `sr-only` CSS classes exist, and implementations have evolved over the years as web browser capabilities and CSS versions have advanced. Modern versions generally work by shrinking the hidden element to `1px`, [^2] clipping or hiding the overflow, and using `position:absolute` to prevent it from taking up space in the web page layout. Below is an example we use based on the TailwindCSS `visually-hidden` class:

```css (_pages/pro/demos/hidden/hidden.css)
```

> [!CAUTION]
> You may see examples that use a negative `left` value to position the visually hidden element outside the web browser's viewport. However, if your site displays content in a right-to-left language, those pages may develop horizontal scrollbars when elements are positioned to the left of the viewport, and there may be other layout and performance oddities. Better methods, like the one above, avoid positioning content outside the viewport.

### Deciding when to use `visually-hidden`

Consider the scenario of a screen reader user who prefers to navigate a homepage by filtering it into a simple list of links from that page. The list can then be used to decide where to navigate next. Each link will be presented without its surrounding context in that case. If the user is presented with many links labeled "Read more," for example, they will be confused about what each "Read more" refers to; read more about _what?_ [^3]

You could add extra context to each "Read more" link that is visible and readable by all users. But if the added text was found to create a redundant or cluttered visual interface, you might decide to add `visually-hidden` text to each link instead.

The following example adds _visible_ text to a "Read more" link, but it may result in a cluttered, overly-wordy interface.

```html
<div class="cta">
  <h2>A study of the social habits of wild ponies</h2>
  <a href="#more-ponies">
    Read more about a study of the social habits of wild ponies.
  </a>
</div>
```

The example below uses visually hidden text to provide a link text that has more context for screen readers. The shortened version is given an `aria-hidden` attribute to prevent it being read out by screen readers (which would sound redundant).

```html
<div class="cta">
  <h2>
    A study of the social habits of wild ponies
  </h2>
  <a href="#more-ponies">
    <span class="visually-hidden">
      Read a study of the social habits of wild ponies
    </span>
    <span aria-hidden="true">
      Read more
    </span>
  </a>
</div>
```

This solution presents a new problem for users of voice control software. These users cannot perceive the visually-hidden text and so would likely say "Click 'read more.'" as a command. That wouldn't work however because the assistive technology will find no link with exactly that text.

Finding the best solution to this accessibility "three-body problem" might require trying an approach _other_ than visually hidden link text.

```html
<div class="cta">
  <h2>
    <a href="#more-ponies">
      A study of the social habits of wild ponies
    </a>
  </h2>
</div>
```

#### Flattened text

Some techniques used to hide text with CSS involve setting the `font-size` to zero, known as "flattened text." This is shown in the following CSS.

```css (_pages/pro/demos/hidden/font-zero.css#1-5)
```

This demo displays a social media logo but includes hidden text using the following markup: `<span class="flatten">X (formally known as Twitter)</span>`.

:::div{.demo}
{{ include "_pages/pro/demos/hidden/font-zero.html" }}
:::

A screen reader will announce this as, "link, X (formally known as Twitter)."

> [!CAUTION]
> Overriding a website's font size, for example by setting a minimum font size in the browser or OS settings, is an adjustment that people with visual impairments are likely to make. In those cases flattened text may become visible. Test your web page with the minimum font size overridden and ensure it is still usable.

This technique has limitations compared to the `visually-hidden` class presented previously: it can only be used to visually hide text or, more specifically, content rendered with fonts. Some SEO pundits warn (with no way to prove) that search engines might penalize sites for employing this technique, reasoning that it's a dark pattern often used to manipulate keyword-based rankings.

Our recommendation is to use the `visually-hidden` class since it can be used to hide text and other elements as well.

### Hidden but focusable

Interactive elements such as links, buttons, and form elements can receive focus when users navigate a web page using the <kbd>tab</kbd> key. Suppose a focusable element is hidden (either directly or by being within a hidden element). In that case, it may still be possible to navigate to it using the keyboard, depending on which technique was used to hide it. It can be very confusing to users if they can navigate to and interact with content that is hidden.

1. Elements hidden by the `display: none` CSS declaration or the `hidden` attribute **can not** receive focus.

   If you want to prevent focus from moving to a hidden element, this is the most effective way: it is as if the hidden element were removed from the web page entirely. It will not be visible and is ignored by assistive technology.

1. Elements that are hidden using a `visually-hidden` class CSS styles, **can** still receive focus.

   This will confuse sighted users who navigate by keyboard because their focus indicator will seem to disappear when it moves to an element hidden this way.

1. Elements hidden by `aria-hidden="true"`, **can** still receive focus.

   This might seem surprising, but it's because the purpose of `aria-hidden` is to prevent content from being read by assistive technology while in _browse mode_. However, when navigating by keyboard, screen readers automatically switch to _focus mode_, which is unaffected by `aria-hidden`. [^1] For this reason you should never apply `aria-hidden="true"` to an element which is focusable or contains focusable elements.

If you are using a method to hide content that allows that content to receive focus, you should decide how to manage this. One option is configuring the hidden element to revert to visible whenever it receives (or contains) focus.

### Hidden but visible when focused

The `visually-hidden` CSS rule has several caveats implemented as pseudo-selectors.

```css
.visually-hidden:not(:focus):not(:active):not(:focus-within) {
    ...
}
```

This illustrates how to make visually hidden content visible again when it gets focus (or contains an element with focus). Our `visually-hidden` CSS rule explicitly only match when the element being selected _does not_ match the `:focus`, `:active`, or `:focus-within` pseudo-selectors. This should make sense: if an element has focus, or contains an element with focus, then we don't want it to remain hidden. Doing so would effectively hide the keyboard focus indication too, which would be confusing to sighted keyboard navigators.

```html (_pages/pro/demos/hidden/show-on-focus.html)
```

:::div{.demo .needs-js}
{{ include "_pages/pro/demos/hidden/show-on-focus.html" }}
<footer><a class="demo-link" href="/pro/demos/hidden/show-on-focus">Open demo page</a></footer>
:::

### Hidden but found

Visually hidden content, by definition, exists as otherwise ordinary content on a web page. This can lead to confusing interactions when a person performs an in-page search that matches some visually hidden text. The web browser will indicate the text was found on the page, but the user won't see it.

In the example below, a paragraph is visually hidden, but the content still exists on the web page. A user who does an in-page search for the word "ghost" will be confused to find that the browser indicates the term was found in places on the page that they can't see because it is visually hidden.

:::div{.demo .needs-js}
{{ include "_pages/pro/demos/hidden/hidden.html" }}
<footer><a class="demo-link" href="/pro/demos/hidden/hidden-and-search">Open demo page</a></footer>
:::

### Native elements used to hide content

#### The `<details>` element

The `<details>` element creates a native disclosure component which can be used to hide and show content. Clicking, or pressing the <kbd>enter</kbd> or <kbd>space</kbd> keys while a `<summary>` element has focus, should hide or show the associated content in the `<details>` element.

```html
<details>
  <summary>A more detailed explanation</summary>
  Some additional details here that can be revealed or hidden.
</details>
```

A `<summary>` element should always be used as the first child of a `<details>` element. Keep your summary concise but descriptive.

#### The `popover` attribute (experimental)

Popover elements are hidden by default and are shown when a trigger element (like a `<button>`) is activated by a click or keyboard <kbd>enter</kbd> or <kbd>space</kbd> press.

The HTML required to use a popover:

- A `<button>` or other element with a `popovertarget` attribute pointing to the popover ID.
- The popover element itself, with an ID matching the `popovertarget`.
    
```html
<button popovertarget="my-popover">Open Popover</button>
<div popover id="my-popover">
  Popover content here
</div>
```

## Testing notes

### Test summary

When evaluating a web page for hidden content accessibility, add these checks to your usual testing process:

- Ensure there are methods to reveal the hidden content (hover, focus, click events) that can be used by all users regardless of assistive technology.
- Test with a screen reader to confirm that visually decorative or redundant content is skipped by screen readers.
- Content that is visible should not be hidden from screen readers unless, in exceptional cases, it is purely decorative or it would improve understandability and usability to do so. 
- For content that can be expanded and closed, check that when the content is closed, screen readers cannot access it, and when expanded, screen readers can access it.
- Test with keyboard navigation, using <kbd>tab</kbd> and <kbd>shift</kbd> <kbd>tab</kbd> keys, to ensure the focus indicator does not become hidden when it moves to a hidden focusable element; either the hidden content should be skipped, or the content should become visible when it receives focus.
- When the hidden content becomes shown, verify that it can be accessed and is readable by keyboard navigation, including a screen reader. When it becomes hidden, ensure that the focus moves out of the now-hidden element and back to a logical, visible element.
- Test content hidden using `font-size: 0` or `color: transparent` by overriding the minimum font size to be 32px (or 200% the browser's default font size) [^4] and enabling the OS high contrast mode. Ensure the layout, controls, and content are all still usable with no parts of the content overlapping or being clipped.

[^1]: Screen readers operate in _browse mode_ when the user is reading content, proceeding word-by-word or line-by-line down the page, but will automatically switch into _focus mode_ whenever the user encounters any interactive element, such as a form input. These different modes respond using different keyboard shortcuts and have different interaction models.
[^2]: You may wonder why visually hidden content is set to a one-pixel dimension instead of zero. While having a zero dimension might seem more appropriate for visually hidden content, most web browsers will skip rendering web page elements with a height or width of zero; effectively making it hidden from _all_ users and defeating the point.
[^3]: "It is also a best practice for links with different purposes and destinations to have different link text." [WCAG 2.1, Understanding SC 2.4.4: Link Purpose (In Context) (Level A)](https://www.w3.org/WAI/WCAG21/Understanding/link-purpose-in-context.html)
[^4]: Refers to [WCAG 2.0, Understanding SC 1.4.4: Resize text (Level AA)](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-scale.html)