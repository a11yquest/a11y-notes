---
title: Landmarks
description: Give assistive technology a roadmap to your web page with landmark regions.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [ian]
  published: "2023-09-03"
  changes:
    "2024-12-19": Updated advice on the use of "aria-label" for some landmark elements such as the footer element with corrected examples. A working example button was added to highlight landmarks on the guide page.
assets:
  css: []
  js: [_pages/pro/demos/landmarks/show-landmarks.js]
---

## Introduction

Imagine your web page is divided into distinct regions, and all your content lives in one of these regions. The "main" region is where all the core content, such as an article's text or a product listing, hangs out. Then, there are those ancillary regions around the edges: the header, the footer, the navigation(s), and so on.

Visually, these regions are usually obvious from the layout; the main stuff sits in the middle of the page, while the header is at the top, the footer at the bottom, and navigation down the side. Things may not seem so obvious to users who can't see your layout.

For example, a screen reader user who wants to jump straight to the main content might first have to move their "virtual cursor" across all the ancillary content before it. We can help these users by marking up each region with appropriate landmark roles using HTML tags or ARIA attributes.

For example, these are some typical landmark roles found on web pages:

- **banner:** Used for the page header, typically positioned at the top of each web page. Users expect to find content like the company logo, name and tagline, search functionality, and site-wide navigation here.
- **navigation:** Contains links for navigating around a website or within the web page.
- **main:** Used to identify the web page's primary content area. Users expect to find material directly related to the document's core topic, purpose, or functionality here.
- **contentinfo:** Used for the page footer, typically positioned at the bottom of each web page. Users look here to find information such as the copyright, contact links, and site-wide links for policy statements.

When landmark regions are correctly implemented, screen reader users can quickly navigate to specific areas of your page and orient themselves within the overall page content. Ideally, _all of a web page's perceivable content_ should be contained within an appropriate landmark region.

## Designer notes

Although landmarks are implemented in source code, it is still beneficial for designers to think (and communicate) in terms of these regions when creating and documenting layouts.

### Assistive Technology Experience

Screen reader users can quickly navigate web pages by listing the landmark regions. They can then skip over blocks of content and jump directly to regions they are interested in.

#### Navigating by landmark

Some browser extensions are designed to work with web page landmarks by scanning your page and displaying a menu with links to each section. This is similar to how screen readers can navigate landmarks.

:::figure
<img src="/static/img/guides/landmarks/navigate-landmarks.jpg" style="max-width:32rem" alt="A web page with the title 'CBBC.' A menu shows the following sections: BBC-Wide (Banner), Navigation, Search, Navigation, Search, Main, Complimentary, BBC (Navigation), Navigation, and Content Information.">

-- A BBC web page with a landmark menu overlaid. This software lets users find and link directly to the page's main content.
:::

This mode of navigation is especially helpful to users who rely on their keyboard to navigate, including screen reader users. Users of screen readers can activate a landmarks menu and it will read out a list of all landmarks on your page, allowing them to jump directly to each one.

:::figure
<img src="/static/img/guides/landmarks/voiceover-landmarks.svg" style="max-width:32rem" alt="The dialog presented by MacOS VoiceOver screen reader: 'Landmarks: banner, navigation, search, complementary, main, footer, navigation'.">

-- VoiceOver presents a list of landmarks on the web page, allowing users to locate the landmark they are interested in quickly.
:::  

Using landmarks can help users of assistive technology orient themselves as they navigate your web page. The VoiceOver screen reader, for example, announces when its virtual cursor enters a region and offers options for quickly navigating over, into, or out of that region. [^2]

:::figure
  <img src="/static/img/guides/landmarks/voiceover-main.svg" style="max-width:32rem" alt="The dialog presented by MacOS VoiceOver screen reader: 'You are currently on a main, inside web content. To exit this web area, press Control-Option-Shift-Up Arrow.'.">

-- Screen readers will announce the current landmark as users navigate your web page.
:::

### Live example

The following button can visually highlight all the landmarks on this page. Try it! (It requires JavaScript.)

<p>
<button class="aq-button" type="button" onclick="toggleLandmarks(this)" aria-pressed="false">Toggle Visible Landmarks</button>
</p>

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for landmarks and regions has defined:

- Which landmarks should be associated with which content on the web page: `banner`, `complementary`, `contentinfo`, `main`, `navigation`, `region`, and `search`.
- What labels (visible or only for screen readers) should be applied to each region?

## Developer notes

### HTML elements

HTML elements that represent landmarks:

- `<aside>` - implies the `complementary` landmark role by default; used for content that relates to and supports the core content but can be understood separately.
- `<footer>` - when used in the body of a document, implies the `contentinfo` role; typically used for site-wide copyright information and secondary navigation to organization policy and information statements.
- `<header>` - when used in the body of a document, implies the `banner` landmark role by default; typically used for site-wide navigation links and logo.
- `<main>` - implies the `main` role by default; used for content that expresses or relates directly to a web page's core content.
- `<nav>` - implies the `navigation` role by default; intended to present navigational links to content within the web page or the website.
- `<section>` implies the `region` role when the element has an accessible name, via `aria-labelledby` or `aria-label`; used for a generic region of related content within a web page when a more specific semantic element isn't appropriate.

We recommend that you stick to native semantic HTML tags, like the `<nav>` element, versus an unnecessarily more complex alternative using ARIA attributes such as `<div role="navigation">,` or even worse `<nav role="navigation">,` etc. It's unnecessary because the `<nav>` element automatically implies a role of `navigation`.

Remember the First Rule of ARIA:

> If you can use a native HTML element or attribute with the semantics and behavior you require already built in, instead of re-purposing an element and adding an ARIA role, state, or property to make it accessible, **then do so**.
>
> -- [First Rule of ARIA](https://www.w3.org/TR/using-aria/#rule1)

### Organizing a web page

An example web page can be divided into regions using a general structure:

```html
<body>
  <header>
    <nav aria-labelledby="heading-nav-site">
      <h2
        id="heading-nav-site"
        class="visually-hidden"
      >Site Links</h2>
      ...
    </nav>
  </header>
  
  <main>
    <nav aria-labelledby="heading-nav-page">
      <h2
        id="heading-nav-page"
        class="visually-hidden"
      >Page Links</h2>
      ...
    </nav>
    ...
  </main>
  
  <footer>
    <nav aria-labelledby="heading-nav-footer">
      <h2
        id="heading-nav-footer"
        class="visually-hidden"
      >More Links</h2>
      ...
    </nav>
  </footer>
</body>
```

Based on this markup, the browser will identify each region based on its role.

- Banner
    - Site Links (Navigation)
- Main
    - Page Links (Navigation)
- Content information
    - More Links (Navigation)

### Roles

Landmark elements automatically create ARIA roles, which are then exposed to assistive technology. For example, the `<footer>` element implies the `contentinfo` role, identifying content that describes the website, such as copyright and privacy statements.

If no native HTML element is suitable for creating a role, an appropriate `role` attribute must be added. 

For example, the `search` role is used to identify the form element (or elements) on a web page that provides the ability to search the site, the page, or some other related data source. The `search` role should be added to the `<form>` element or the element surrounding the search form.

``` html
<form role="search" action="/search">
  <label for="search-input">
    Search
  </label>
  <input id="search-input" name="q">
  <button type="submit">Submit</button>
</form>
```

### Put a label on it (or not)

When a screen reader encounters a landmark region, it will announce that region's role and any associated label. Labeling a landmark is not always useful; landmark labels are helpful when multiple regions of the same type are present to distinguish them. For example, if your web page only has a single search form (or page header, page footer, etc), labeling it would most likely add nothing to the accessible experience.

> [!NOTE] To clarify, the term "label" in this context does not refer to a `<label>` element, as would be used in a form. Regions are given labels using the `aria-label` or `aria-labelledby` attributes.

In cases where multiple instances of the same type of landmark exist, for example, if two forms on the same page both had `role="search"`, but one was for searching the site while the other was for searching available products, an explicit label would be useful to distinguish the two. In the following example, assistive technology would identify the landmarks as "search, Site search" and "search, Search our products."

```html
<form role="search" aria-labelledby="search-site">
  <h2 id="search-site">Search this site</h2>
  ...
</form>

<form role="search" aaria-labelledby="search-products">
  <h2 id="search-products">Search our products</h2>
  ...
</form>
```

In the example above, each search region already has an element to act as a label, an `h2` heading element, so we use an `aria-labelledby` attribute that references each heading's `id` attribute.

> [!TIP]
> We _prefer_ to use heading elements as region labels, for example `<h2>` or `<h3>` with an `aria-labelledby` attribute, as shown above. This supports the widest range of assistive technology devices. [^1] The heading can be styled with a `visually-hidden` class if you are certain the visual clutter of visible headings would be unhelpful. Alternatively, if an area does not have a heading element, you can provide a label using the `aria-label` attribute.

:icon[flag] To learn more about hiding content in accessible ways, see our [Hiding Things Guide](/pro/guides/practices/hiding-things/#the-visually-hidden-css-class).

Organizing a web page using `<section>` elements to create landmarks with descriptive labels can help users of assistive technology navigate lengthy or complex content.

In the following example the section will be identified by assistive technology as "Latest News (Region)," and screen reader users can jump directly to this content if they wish.

```html
<section aria-labelledby="latest-news">
  <h2 id="latest-news">Latest News</h2>
  ...
</section>
```

### The main stuff

The `main` role identifies the central content that is the subject of that particular web page. If the `title` describes the central content of the web page, the element with the `main` role contains that content.

> The main content area consists of content directly related to or expands upon the central topic of a document or the main function of an application.
>
> -- [ARIA: main role](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/main_role), MDN web docs

You should only create one `main` landmark on a web page. Multiple `main` landmarks would defeat its purpose: identifying the central content.

People who navigate by keyboard are likely to want the option to skip any header content at the top of the page and get directly to the main content. Adding a "skip link" near the top of the `<body>` element that points to the `<main>` element is a common and valuable feature.

```html
<a href="#main">Skip to main content</a>
<main id="main" tabindex="-1">
  ...
</main>
```

:icon[flag] Learn more about Skip Links in our [Skip Link](/pro/guides/patterns/skip-link) Guide.

### Section

By default, the `<section>` element implies a generic `region` role. Use this to logically break up a large web page into manageable content areas that a screen reader user may wish to navigate to. Sections are a very generic landmark and should only be used when no other more specific landmark role makes sense.

Be sure to include a heading element, for example `<h2>` or `<h3>`, in each section; there would typically be no point in having a separate section of content unless that content had a new heading.

```html
<section>
  <h2>Recipes</h2>
  ...
</section>
<section>
  <h2>Brands</h2>
  ...
</section>
```

### Footer

The `<footer>` element of a `<body>` implies a `contentinfo` role by default.

```html
<body>
  ...
  <footer>
    <h2>More Links</h2>
    <a href="/subscribe">Get our newsletter.</a>
  </footer>
</body>
```
The document itself should only have one footer, so it isn't usually necessary to label it. In the example above, we used a `<h2>` element (which could be visually hidden) to give a heading to our footer rather than a label.

> [!TIP]
> Confusingly, it is possible for elements other than the body to have a footer (or header, for that matter). Several `<article>` or `<section>` elements could each have their own footers, for example. In those contexts no region is created so don't label those headers or footers; it isn't necessary or even valid.

### Nested landmarks

The various landmarks may be related to one another according to logical rules. Some regions are not permitted to be contained within others, while others are often found within others. For example, a `<nav>` element is frequently a child of the `complimentary` element, creating a sidebar for the web page.

:::figure
<picture>
  <source srcset="/static/img/guides/landmarks/nested-landmarks.webp" type="image/webp" />
  <source srcset="/static/img/guides/landmarks/nested-landmarks.jpg" type="image/jpeg" />
  <img class="w-auto p-1" src="/static/img/guides/landmarks/nested-landmarks.jpg" alt="" />
</picture>

-- The landmark regions on this US Government web page have been highlighted and labeled. The `main` region contains a `navigation` region (in the form of breadcrumb links) and a `complimentary` region, which also contains a `navigation` region (in the form of a lefthand sidebar).
::: 

## Testing notes

### Test summary

When evaluating a web page for accessibility of regions and landmarks, add these checks to your usual testing process:

- Test the landmarks with assistive technology, such as screen readers.
- Ensure the landmarks and regions are organized logically and hierarchically.
- Check the labels for all landmarks to ensure they are correct and accessible to assistive technology.
- Check that each landmark is assigned the correct role, such as banner or navigation.

[^1]: For example, screen reader testing by Russ Weakly (from a few years ago) [found that the JAWS screen reader](https://russmaxdesign.github.io/accessible-forms/landmarks-footer04.html) did not announce the `aria-label` attribute from a `<footer>`, but did read the heading element.
[^2]: For example, on MacOS, when VoiceOver is active, press the VoiceOver option key/s and <kbd>u</kbd>, then press the <kbd>right arrow</kbd> key until a list of landmarks is shown. See Apple's [VoiceOver documentation](https://support.apple.com/en-gb/guide/voiceover/vo35709/mac) for more details.