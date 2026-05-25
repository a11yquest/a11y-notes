---
title: Card
description: Present an accessible, compact preview of more in-depth content that a user can access when they engage with a card pattern.
section: patterns
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [ian]
  published: "2023-09-03"
assets:
  css: ["_pages/pro/demos/card/card.css"]
  js: []
related:
  "Test Criteria": /pro/tests/card
---

## Designer notes

The card pattern provides a compact preview of more in-depth content that a user can access when they engage with the card. They may contain text, images, links, or multimedia.

Visually, the layout of the card provides such a strong visual association between the elements that it can seem reasonable to arrange the card's contents in creative ways. However, this can lead to barriers for users of assistive technology who will experience the card's content based on the order of elements in the source code rather than only visually. If they find a heading in the middle, a subheading before that heading, and an image before that, it becomes a confusing mishmash of information.

It is essential to consider both visual and source code structure when creating card components to ensure accessibility.

### The screen reader experience

Consider the screen reader experience of a card component:

- What should a screen reader user, who may not be able to see the card, _hear_ when they first encounter the card?
- Cards are almost always presented as a tout for more content so that an HTML link will be involved. Which element in the card will be read out to the screen reader user as the link?
- Will there ever be multiple links within a single card? How will this complicate your design strategies for screen reader users?
- What should happen if the user clicks on the card? Does your answer apply to _any_ part of the card, or must they click on specific elements?

Screen reader users will hear the contents of a web page read out in a linear order dictated by the source code. Stepping through the card contents one element at a time, it makes sense that the heading should be heard first: it functions as the title of the card, and all other content logically belongs under that title.

Suppose there is a related image with content value (meaning it is not merely decoration). That image should not be presented to assistive technology users before the heading that introduces it. However, most visual designs are not so slavish to such a logical outline. Luckily, there are technical tricks to present card content in visually creative ways while still being understandable to assistive technology.

:icon[flag] Learn more about accessibility and content order in our [Content Order](/pro/guides/practices/content-order) Guide.

### What to link

Assuming a card is also a call-to-action, consideration must be given to which parts of the card will be linked; either the entire card acts as a link, or the card has links within it, and sometimes both. 

It is common for a card component to be presented as one single link target, where clicking anywhere within the card's borders initiates the link action. This design must be coded carefully to prevent likely accessibility and comprehension issues.
 
> [!CAUTION]
> Screen readers will try to read out the full-text content of a link. If an entire card is implemented as an HTML `<a>` element, the experience for screen reader users can be overly lengthy and confusing.

Decide on a single, concise textual element (such as a heading or call-to-action phrase) to be presented as the card's primary interactive label. Use additional links only sparingly for secondary interactions, such as linking to an author attribution.

Using a "stretched link" approach, described further down, it is possible to meet this requirement and still allow users to follow the card's link by clicking anywhere on the card.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for cards has defined:

- Which parts of the card will act as a link? What should happen if the user clicks on any of the elements in the card?
- For those that navigate using a keyboard, pressing the <kbd>tab</kbd> key, for example, which parts of the card should receive keyboard focus?
- How will the card be presented to screen reader users? What should they hear when they encounter the list of cards, each card, and then each part of a card?
- Are elements presented visually in a different order than expected based on the HTML source? (A common example is a card image above a card heading.) How will this be managed in the implementation?


## Developer notes

### Working example 

We demonstrate two variations of a card: a standard portrait-oriented layout and a more compact, horizontal layout.

In both cases, we assume the image is meaningful (and so there are `alt` attributes describing the meaning of each image). Semantically, the image content should be described below the heading element to screen reader users. However, the visual design showing the image at the start of each card can still be implemented.

:::div{.demo}
{{ include "_pages/pro/demos/card/card.html" }}
<footer><a class="demo-link" href="/pro/demos/card">Open demo page with source code</a></footer>
:::

A "mini" variation of a card:

:::div{.demo}
{{ include "_pages/pro/demos/card/card-mini.html" }}
:::

## Testing notes

### Test summary

When evaluating a card component for accessibility, add these checks to your usual testing process:

- Use the keyboard to navigate to the card using the <kbd>tab</kbd> key. Ensure it is possible to move the keyboard focus to each link associated with the card. Ensure that you can use the keyboard to navigate to each link destination. Applying keyboard modifier keys should work as expected.
- Open a "navigate by links" menu with a screen reader. Ensure that any links within the card are visible and have a meaningful label in that context (not merely "click here," for example).
- Open a "navigate by headings" menu with a screen reader. If the card contains a heading, ensure that you can navigate to that heading. Then, proceed to move the screen reader cursor forward. Ensure that all meaningful content in the card can be reached by proceeding from the heading. (This includes images with a non-empty `alt` attribute.)
- Use the browser settings to set the font size to "Large" or an equivalent that renders text at 200% of its default size. Ensure that no content in a card becomes clipped, overlapped, or otherwise unusable.
