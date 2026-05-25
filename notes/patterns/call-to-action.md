---
title: Call to Action
description: Boost engagement with inclusive CTAs. See how in our guide for accessible Call to Action components.
section: patterns
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    reviewer: [ian]
  published: "2023-09-03"
  changes:
    "2024-02-21": Created separate demos for the simple and complex CTA working examples.
assets:
  css: ["_pages/pro/demos/call-to-action/cta.css"]
  js: []
related:
  "Test Criteria": /pro/tests/call-to-action
---

## Introduction

The goal of a call to action (CTA) is to lead the user to consume some content we wish to promote.

There can be some ambiguity regarding what is meant by a "call to action." It can mean any design treatment that adds prominence to an interactive element. By that definition, it is a style rather than a literal component. This guide assumes a CTA to be a component composed of specific elements and with specific behaviors.

By our definition, it can resemble similar patterns, somewhere between a souped-up link and a simplified card. _Functionally_ a CTA should be a link, albeit one that is  designed to sit apart from the main content. A card on the other hand can have more content than a CTA, including multiple links to different resources. A CTA combines these design goals, acting as a link but sitting apart from the main content like a card.

:icon[flag] Learn more about accessible Card components in our [Card](/pro/guides/patterns/card) Guide.

## Designer notes

### Assistive technology experience

Although a CTA can have more content than a simple link, for example, it could have a related image, a heading, and a related description, the CTA should behave like a link functionally. Its purpose is to describe a destination (or resource) and, once activated, to take the user to that destination. Therefore a CTA should present itself to assistive technology as a link in all the expected ways.

- It should appear in the Navigate by Links list for screen readers.
- Keyboard navigators should be able to use the <kbd>tab</kbd> key to move keyboard focus to the CTA, which should be made visible using a focus indication style.
- The CTA should have a text (or text alternative) label presented to the user by assistive technology, for example, read out by a screen reader.
- The CTA should be possible to activate using a mouse click, touch, or with the <kbd>enter</kbd> key when it has focus.
- It should be possible to invoke the browser's link-specific context menu using a <kbd>control</kbd> click, the right mouse button, or <kbd>shift</kbd> <kbd>F10</kbd>. 

### It's not a button

By definition, a CTA should stand out and sit apart from the main body of content. A common design solution to this is to upgrade a link to look more like a button visually. This can be confusing to users of assistive technology.

Links and buttons have different implied meanings and functions. Links are used for navigation, while buttons are used to trigger actions. When a link is styled to look like a button, its meaning and function are less clear.

A screen reader will announce a link as a "link" but a button as a "button." This provides important context for the screen reader user on what the element does and how it should be interacted with. When a link is styled like a button, a sighted screen reader user will see a button but will hear it announced as a "link," which can be confusing.

> [!NOTE]
> Many screen reader users scan a page by listing just the links. If you take the misnomer of "button" literally and build a CTA from a `<button>` element, chances are good those screen reader users won't notice it.

Keep the design of CTAs visually distinct from buttons. Like links, they should look "clickable," the content should make it clear that when clicked, they will navigate to something with more content.

Okay. There are hybrid cases where a CTA does not always strictly function as a link. For example, a CTA that touts "Sign up for our newsletter" could cause a dialog to pop up while remaining on the same page. In this case, a button might seem like the more semantic element. It isn't. The answer to this contradiction is progressive enhancement.

Consider a user who has a functionally limited web browser (say, when [JavaScript is not active](https://www.kryogenix.org/code/browser/everyonehasjs.html) or is not capable of opening a dialog). In that case, the fallback should be a link. For example, it could link to a form at the bottom of the page, which could be used to sign up for your newsletter. If JavaScript is not active, it still works. If JavaScript is active, then the link can be enhanced to show the form in a pop-up dialog instead but it would still be a link, albeit with an event handler, which shows a dialog.

### An accessible label

The CTA will function like a link and be built from an HTML `<a>` element. But a CTA can have more content than just a link. For example, a CTA may have a heading like "Sign up for our newsletter." It may also have a small amount of supporting text like "Get a summary of the best ideas from our experts delivered to your inbox each Tuesday." In that case the accessible label for the CTA should be "Sign up for our newsletter," so this will be the link's content.

Including the _entire_ copy in the link would be cumbersome for a screen reader. When a screen reader user is quickly searching for content they may jump from link to link, listening for any keywords. To have the entire contents of the CTA announced (if it's more than a sentence) would not be helpful.

:icon[flag] Learn more about accessible links and labels in our [Links and Anchors](/guides/patterns/links-and-anchors) Guide.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for a CTA has defined:

- The CTA link text and destination.
- Any hover, focus, visited, or active styles to apply when the user interacts with the CTA link. 


## Developer notes

### HTML structure

The main implementation work for this component is managing the link **target area**. Since the CTA is meant to stand out, it is usually bordered and has padding to make it larger than the typical link. This can improve the accessibility of the component over a simple link because it makes the CTA easier to see and increases the touch-target area.

For a simple CTA, the base HTML element can be an HTML `<a>` element with some styling added to give it more visual prominence. For a more complex CTA with additional content, the body of the link should be limited to the actual call to action text, like "Sign up for our newsletter." [^1]

```html (_pages/pro/demos/call-to-action/cta-simple.html)
```

We used an `<aside>` element to wrap the more complex example, which is intended to signal that the text is separate from but related to the main body content.

```html (_pages/pro/demos/call-to-action/cta.html)
```

### Style

For a CTA with a link and description, the expectation is that if the user clicks _anywhere_ inside the CTA, the associated link will be activated. We use a "stretched link" technique defined in our `.stretched-link::after` CSS selector. This inserts absolutely positioned empty content that sits in a layer above the CTA and stretches the link to cover the entire CTA area.

```css
a.stretched-link::after {
  content: '';
  position: absolute;
  inset: 0;
  z-index: 1;
}
```

This achieves our goal of making the entire CTA clickable but does mean that the CTA text is now below a stretched link element, making it impossible to interact with, for example, if you wished to select and copy a single word in the CTA copy. This is usually considered an acceptable tradeoff to make the entire CTA clickable. The alternative of trying to wrap the entire CTA content in an `<a>` element, is worse for usability reasons: having so much text as the content of a link can be annoying for screen reader users.

```css (_pages/pro/demos/call-to-action/cta.css)
```

### Working example

 The following demonstration shows a simple link-only version of a CTA.

:::div{.demo}
{{ include "_pages/pro/demos/call-to-action/cta-simple.html" }}
:::

This demonstrates a more complex CTA with a linked heading and descriptive text.

:::div{.demo}
{{ include "_pages/pro/demos/call-to-action/cta.html" }}
:::

## Testing notes

### Test summary

When evaluating a web page for accessibility with CTA components, add these checks to your usual testing process:

- The CTA link must appear in the Navigate by Links list for screen readers.
- It must be possible to use the <kbd>tab</kbd> key to move keyboard focus to the CTA, and this should be made visible using a focus indication style.
- The CTA must have a text (or text alternative) label presented to the user by assistive technology, for example, a screen reader. This text should concisely describe the destination of the CTA link.
- It must be possible to activate the CTA link with a mouse click, touch, or the <kbd>enter</kbd> key when it has focus.
- Clicking anywhere inside the CTA should activate the link.
- The size of the clickable area of the CTA link must comply with WCAG (Level AAA) criteria for [Target Size, SC 2.5.5](https://www.w3.org/WAI/WCAG21/Understanding/target-size.html) as it relates to buttons, and be a minimum 44 by 44 CSS pixels.
- It must be possible to invoke the browser's link-specific context menu using a <kbd>control</kbd> click, the right mouse button, or <kbd>shift</kbd> <kbd>F10</kbd>.
 

[^1]: In the demo, we put our link inside a heading. According to the [HTML5 specification](https://html.spec.whatwg.org/multipage/text-level-semantics.html), it is also valid to reverse that and put the heading inside the link.