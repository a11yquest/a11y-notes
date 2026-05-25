---
title: Content Order
description: Good web page structure and layout can make content easier to navigate, understand, and interact with for people with disabilities.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    reviewer: [ian]
  published: "2023-09-25"
assets:
  css: [_pages/pro/demos/card/card.css]
  js: []
---

## Introduction

For users who rely on assistive technology, your web page's source order and underlying structure are equally as important as the visual layout, if not more so. Screen readers read content in the order it appears in the document, which in turn is defined via the underlying HTML source code. Proper content ordering and logical grouping of related elements in the source can make your page far more accessible and navigable.

## Designer notes

Understanding how source order and visual presentation relate to and impact each other is a critical skill for designers.

### Understanding source order

The HTML source helps define the top-to-bottom sequence in which elements appear in the visible document; it forms the bones of your web page. Screen readers rely on the resulting structure to understand and vocalize the content to users who may not be able to see the page.

The elements of a web page are hierarchical and ordered, similar to the way you might write an outline. For example, every heading starts a new outline item and the content that follows that heading is logically considered as being underneath that heading. This is what we mean by source order.

### Visual order versus source order

Often, web design starts with the question of how a component will _look_. Designers take for granted that positioning elements together visually will make it clear that they are related. But for users of assistive technology, such as a screen reader, the web page source order controls their experience.

For example, consider a card component that features a heading, some related copy, and a related image. It would be confusing to have the image _before_ the heading that describes it. The image and the copy are both introduced by the heading, so both the image and copy should appear after the heading in the source order of the web page:

- `<section class="card">`
  - `<h2>`: "Blog Post: Title lorem ipsum"
    - `<p>`: "Intro sed ut perspiciatis, unde omnis iste natus error sit voluptatem accusantium."
    - `<img>`: "Placeholder image representing an abstract mountain."

:::figure
<img src="/static/img/guides/content-order/card-layout-card.png" style="padding:0.5rem;width:100%;max-width:32rem;background-color:var(--color-cloud-gray)" alt="">

-- An example card component illustrating a visual layout that matches the source order: heading, copy, and then image.
:::

If the design calls for the image to visually appear _above_ the heading, screen reader users, who encounter the elements linearly from the top of the component to the bottom, will hear about the image _before_ the heading if the source order matched the visual order. It would seem as if the image belonged to the previous heading. Worse, a screen reader user who navigates across a document by jumping from heading to heading will miss the image entirely when they arrive at this card.

Instead, the source order should always represent the _logical_ flow of the content, with CSS techniques used to implement the required visual order. This mismatch of source and visual order should be minimized at the design stage and used only with care.

:icon[flag] Understanding the importance and impact of HTML source order will help you design content that is easier to implement, more robust, and more usable for screen readers.

### Visual order versus tab order

Screen reader users, and other users too, rely on their keyboards to navigate around webpages instead of, or in addition to, using their mouse or other pointing device. These users employ keyboard shortcuts and the <kbd>tab</kbd> key to move focus between interactive elements on a page.

For webpages written in a left-to-right language, such as English, you should ensure that tab-key navigation follows the same direction: moving focus from top to bottom and left to right. There are many examples where failing to follow this rule can lead to confusion for disabled users:

> A user with low vision who uses a screen magnifier in combination with a screen reader may be confused when the reading order appears to skip around on the screen. A keyboard user may have trouble predicting where focus will go next when the source order does not match the visual order.
>
> -- [Making the DOM order match the visual order, Techniques for WCAG 2.0](https://www.w3.org/TR/WCAG20-TECHS/C27.html)

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for content order has defined:

- Identify cases where the visual display of content elements does not naturally follow the hierarchical model created by the HTML markup language. For each instance:
  - What is the expected screen reader experience of this content? It may help to write out what the user is expected to hear as they travel from the first to the last element in the questionable content.
  - In what order should keyboard focus proceed along each interactive element as the user employs <kbd>tab</kbd> key navigation?


## Developer notes

### HTML structure

The example below keeps the card content in the expected order, with the card heading before the content it describes.

```html (_pages/pro/demos/card/card.html)
```

### Style

Assuming that the image is not presentation only (in which case, we can set it to be ignored), the challenge of this demonstration is to implement a design that calls for the image to appear visually at the top of the card. For this, we can use CSS `flex` layout and visually reverse the order using the `order: -1` rule.

```css (_pages/pro/demos/card/card.css)
```

### Working example

This demonstrates how to deliver a specific visual presentation while maintaining a meaningful reading order for screen readers. 

:::div{.demo}
{{ include "_pages/pro/demos/card/card.html" }}
:::

Creating a visual presentation order different from the source order should generally be avoided if it could confuse users who, for example, use a screen reader but can also see the screen. When making an exception to this goal, give priority to users of assistive technology to ensure that you do not change or lose meaning by arranging elements in a non-logical reading order.

## Testing notes

### Test summary

When evaluating a web page for accessibility regarding content order, add these checks to your usual testing process:

- Using a screen reader, check that the order of elements within the web page is consistent with the logical reading order of the page. For example, when content is presented in English, a screen reader should present elements as they visually appear, generally from top to bottom and from left to right.
- Ensure that the implied meaning of related elements is not changed or lost when reading the content using assistive technology versus scanning it visually.
