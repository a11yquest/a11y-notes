---
title: Paged Navigation
description: Help users click through your paged results like a pro! We cover accessible navigation for paged content such as search results.
section: patterns
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
  published: "2024-04-07"
  changes:
    "2025-01-11": Added link to ACT (testing rules) page for this topic.
assets:
  css: [_pages/pro/demos/pagination/pagination.css]
related:
  "Test Criteria": /pro/tests/pagination
---

## Introduction

This pattern presents a series of links to what may be a large number of search result pages. The links allow the user to navigate to each results page.

## Designer notes

The design should communicate:

- **How many:** Indicate the total number of available pages. This gives an overall summary of how many or few results were returned.
- **Where you are:** From all the available pages, indicate which page the user is currently being shown.
- **What's left out:** When there isn't room to show a link to every available page, indicate that the list has been elided, for example, by replacing a chunk of links with an ellipsis.

### Assistive technology experience

When a screen reader user encounters a paged navigation component, they should be able to perceive:

- **What this is:** A screen reader should announce the component's label and that it is navigation, such as "More results, navigation."
- **What these are:** For each page link, it should announce the link's label and that it is a link. For example, "1, link."
- **Which one I am on:** For the current page, it should announce the link's label and that it is the current page. For example, "1, current page."
- **What's not shown:** If any links are omitted, the screen reader should identify the separator, for example, "horizontal splitter."
- **When I leave:** Announce that the end of the paged navigation has been reached. For example, "end of, More results, navigation."

### Watch that target size

The ideal minimum target size for interactive elements is no less than 44 by 44 CSS pixels. [^1] This ensures that users, even those with motor impairments, can accurately tap or click the intended target without accidentally triggering adjacent elements.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for paged navigation has defined the following:

- What text should be used to label the navigation for screen readers?
- How will the navigation item for the current page be distinguished from links to other pages? 
- In case some links are omitted from the series of links, due to insufficient space to display them all, how will this gap be indicated visually?
- How should the design respond when there is very limited horizontal space on narrow displays?


## Developer notes

### HTML

#### It's navigation

Our recommended implementation wraps a series of pagination links in an HTML `<nav>` element with an `aria-labelledby` attribute. Semantically, the HTML `<nav>` element represents a collection of navigational links, such as a menu, table of contents, or website index. You could also use a more generic element along with an explicit `role` attribute, for example `<div role="navigation">`. This establishes a labeled navigation landmark for users of assistive technology. [^2]

```html
<nav aria-labelledby="my-navigation-title">
  <div hidden id="my-navigation-title">More results</div>
  <a aria-current="page">1</a>
  <a href="?page=2">2</a>
</nav>
```

The `aria-labelledby` value is important because most screen readers will, when prompted to do so, [^3] provide a list of all the landmarks on a web page, allowing the user to identify and jump to a specific navigation they are interested in. The label supplied by `aria-labelledby` helps to distinguish each group of navigational links from one another when the screen reader presents them all together in a list. Avoid generic labels like "links" or "menu" as do nothing to distinguish a particular navigation.

> [!NOTE]
> In our example, we visually hide the navigation label (while keeping it accessible to assistive technology) using an [accessible hiding technique](/pro/guides/practices/hiding-things). This isn't a required part of the pattern; we did it for aesthetic reasons. The component's visual presentation already communicates a list of links to more results, so the visible label would only be redundant information to sighted users.

To improve the assistive technology experience, we've added an `aria-describedby` attribute to our example that refers to the `id` of an element that summarizes the component's contents, for example "Page 1 of 75."  This gives a helpful overview of the navigation without requiring a screen reader user to move through each link to discover how many pages are available in total.

```html
<nav
  aria-labelledby="results-label"
  aria-describedby="results-description"
>
  <div hidden id="my-navigation-title">
    More results
  </div>
  <div id="results-description">
    Page 1 of 75
  </div>
  …
</nav>
```

#### Too many pages to display?

You may have dozens of pages in a result set. Rather than showing links to every available page, a common solution is to elide the results list with an ellipsis. The user may see a few links and then an ellipsis to signal that some links were omitted.

For this, we applied the `role="separator"` attribute. This role, when used on a non-interactive element, like our `<span>` element, will cause screen readers to treat the ellipsis in the same way it would an HTML `<hr>` element, providing a visible and logical division in a series of content items.

```html
 <nav aria-labelledby="my-navigation-title">
  <h3 class="visually-hidden" id="my-navigation-title">More results</h3>
  <a href="?page=1" aria-current="page">1</a>
  <a href="?page=2">2</a>
  <a href="?page=2">3</a>
  <span role="separator">…</span>
  <a href="?page=99">99</a>
</nav>
```

#### You are here

It's common in navigation to have one of the options available refer to the current location. For example, in a list of available pages, the first option might be the page you are already on. In this case, the link to the current page can be given an `aria-current` attribute. This attribute provides a way to inform assistive technology about the user's current position in a series of related items, such as the current `page` in a breadcrumb trail or the current `step` in a multi-step process. Other useful values include `location`, `date`, and `time`, depending on the meaning and purpose of the component.

```html
<a aria-current="page">1</a>
<a href="?page=2">2</a>
```

Providing a link to a page you are already on may be confusing, so we removed the `href` from the current page's link. This "turns off" the link and removes it from the keyboard focus order.

### A working example

:::div{.demo}
  {{ include "_pages/pro/demos/pagination/pagination.html" }}
  <footer><a class="demo-link" href="/pro/demos/pagination">Open demo page with source code</a></footer>
:::

## Testing notes

### Test summary

When evaluating paged navigation for accessibility, add these checks to your usual testing process:

- When activating the _navigate by landmark feature_, the screen reader should list the paged navigation's label and landmark amongst all the landmarks on the page. For example if the paged navigation is labelled "More results", the screen reader should list something comparable to, "More results navigation."
- Each link in the navigation must be keyboard accessible, using the <kbd>tab</kbd> key for example.
- It must be clear to screen reader users what each link is, for example that it is a link to page 1, 2 and so on. 
- If some links in the series are elided (visually replaced with ellipsis, for example), this should be communicated to a screen reader as a horizontal rule would.

[^1]: [WCAG 2.1 AAA level requirements](https://www.w3.org/WAI/WCAG21/Understanding/target-size.html) indicates that all interactive targets should be at least 44 by 44px large, except in cases where the target is part of a body of text (a link in a sentence for example).
[^2]: Screen readers can provide consolidated menus that allow the user to navigate a webpage by listing important types of elements, such as all the headings, forms, links, or landmarks on a page. This feature enables screen reader users to efficiently find and skip to the areas of a complex web page they are interested in.
[^3]: For example, on MacOS, when VoiceOver is active, press the VoiceOver option key/s and <kbd>u</kbd>, then press the <kbd>right arrow</kbd> key until a list of landmarks is shown. See Apple's [VoiceOver documentation](https://support.apple.com/en-gb/guide/voiceover/vo35709/mac) for more details.