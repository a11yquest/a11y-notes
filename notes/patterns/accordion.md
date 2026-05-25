---
title: Accordion
description: Condense multiple sections of content into a coordinated, interactive, and accessible accordion pattern.
section: patterns
layout: layouts/article.vto
meta:
  contributors:
    author: [michael, ian]
    reviewer: [phil-sherry]
  published: "2024-03-04"
  changes:
    "2025-01-11": Added link to ACT (testing rules) page for this topic. Updated information regarding Firefox support for the <tt>name</tt> attribute in a <tt>&lt;details&gt;</tt> element.
    "2024-05-29": Added note about media players embedded in accordions.
    "2024-04-02": Based on reviewer feedback, added reference to WCAG "Label in Name" documentation; emphasized the usefulness of creating a semantic group; added reference to WCAG "Using aria-labelledby to name regions and landmarks" documentation.
    "2024-03-06": Clarified information about the use of ARIA grouping elements.
assets:
  css: [_pages/pro/demos/disclosure/disclosure.css, _pages/pro/demos/accordion/accordion.css]
  js: ["_pages/pro/demos/accordion/accordion.js"]
related:
  "Test Criteria": /pro/tests/accordion
---

## Introduction

An accordion pattern consists of a series of [disclosure](/pro/guides/patterns/disclosure)-like components, typically arranged in a stack. These are visually and semantically connected, and coordinated to act as a single component.

## Designer notes

Like the [tabbed content](/pro/guides/patterns/tabbed-content) pattern, accordions can help manage large amounts of content in a small space by allowing users to hide and show content sections they may or may not be interested in. This might be appreciated by users who want to avoid large amounts of vertical scrolling on small screens, for example.

### Usability concerns

While an accordion pattern can benefit the user experience, consider the potential accessibility and usability issues it raises before deciding to apply it:

- **Discoverability:** Users might not intuitively recognize that the accordion controls are interactive or that hidden content is available.
- **Searchability:** Hidden content, a feature of the accordion pattern, can hinder users' ability to search for keywords on a web page. Many users rely on the convenience of in-page searches to quickly find content they are interested in. 
- **Hidden information:** Avoid using an accordion pattern to hide critical content you don't want users to overlook.

An accordion pattern where only one content panel is visible at a time (called an "exclusive accordion") can create a barrier for users who might want to compare the content of two or more panels. Switching back and forth increases effort due to the required cognitive and memory load. When users are likely to want to make side-by-side comparisons, consider an accordion where multiple content panels can be opened or a simple page showing all the options.

### Anatomy of an accordion

#### The control

Each section of an accordion must have a control showing a visible label. This provides an interactive area that the user may click or otherwise activate with assistive technology.

The text (or text alternative) that labels the control acts as a legend. It should clearly and concisely describe the topic or purpose of the corresponding content, which could be collapsed or expanded at any given time.

A status indicator, such as a plus and minus sign, or a pointer, chevron, or arrow, can visually signal that the area is interactive and what its current state is. Research indicates that users will most readily understand a caret (or arrow) status indicator. [^1]

> [!CAUTION]
> Avoid making the control look like a link or a submit button. Users will be hesitant to click a control that looks like it might navigate them away from the current page, especially if there's a chance they will lose the work they've invested into filling out a form or configuring controls on the web page.

#### Content Sections

Content sections may initially be collapsed but become expanded based on user interaction with the corresponding control element. When in a collapsed state, the content must be visually hidden as well as hidden from keyboard navigation and assistive technology.

While it's possible to apply an accordion pattern to many types of content, such as text, images, playable media, and web forms, this can create confusion for some users, especially those unfamiliar with it or who have cognitive impairments. Keep the content inside an accordion simple to ensure better usability for such users.

> [!CAUTION]
> Don't assume that an embedded media player in an accordion will stop playing when the accordion closes. In every player we tested, the video or music kept playing even after it was hidden by closing the accordion. This can be confusing and disruptive for users, especially those who rely on being able to hear a screen reader.

#### Limiting how many content panels can be expanded

Variations of accordions exist based on how many content panels can be expanded at once. For example, an accordion limited to never showing more than one panel at a time is referred to as an **exclusive accordion**. In some variations, exactly one panel must _always_ be open at any time; this is referred to as an **exact exclusive accordion**.

Deciding whether an accordion should be exclusive or not depends on the type of content you are presenting and how your users might need to interact with it. We generally recommend you give users the option to decide which accordion panels are opened or closed; if a user clicks an accordion control because they want to close it, we can't think of a good reason why a UI specification should deny then that outcome.

If in doubt, we recommend that you conduct user testing to determine if making an accordion exclusive creates a barrier or a better experience for your users and in your use case.

### Accessibility experience

#### Keyboard navigation

When a keyboard navigator encounters an accordion, keyboard focus should arrive on the first control within the accordion. A clearly visible focus indication must indicate this.

:icon[flag] Learn more about focus indication in our [Focus Indication](/pro/guides/practices/focus-indication) Guide.

Using the <kbd>tab</kbd> key, the keyboard focus should move logically from one visible focusable element to the next. This will include the controls for each accordion section.

#### Screen readers

When a screen reader encounters an accordion control, it should announce that it is a disclosure component (some browser and screen reader combinations will use different terms, such as "disclosure triangle group," "button," or "summary"). The screen reader should also announce the control's label (generally, its text content) and its state, either "collapsed" or "expanded."

#### Voice control

When a voice control user speaks the command "click," followed by the label of an accordion control, [^4] the expanded or collapsed state of the corresponding content panel should be toggled.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for an accordion pattern has defined:

- What will the label of each section's control element content be? What will the content be?
- What visual indicator will show the current collapsed or expanded state? This should include a specification of each state and any transition effect.
- Will the accordion be configured to allow multiple content panels to be opened at once or limited to only a single panel?


## Developer notes

### HTML

#### Using details and summary

There have been a few attempts, and a few criticisms of those attempts, to use the `<details>` and `<summary>` elements as a way to build accordions in the past. The criticism has largely been withdrawn over the years as browser and screen reader support has increased. [^3] Since about the beginning of 2024, browser support has grown [^2] even further to feature more accordion-like behavior.

> [!NOTE]
> Since we're using a collection of disclosure components to build an accordion, much of the technical detail is already covered in the developer notes for the [Disclosure Guide](/pro/guides/patterns/disclosure#developer-notes). We won't repeat that here, but we will explain how to combine those components as parts to create an accordion.

#### Being together

Collecting the related disclosure components into a semantic group will be helpful to users of assistive technology. 

A `<section>` element or another block element with `role="region"` can be used to group the accordion parts. An accessible name that describes the content of the accordion should be provided using an `aria-label` or `aria-labelledby` attribute. [^5]

Our demonstration uses the `aria-labelledby` attribute, referencing a heading element:

```html
<section role="region" aria-labelledby="travel-options">
  <h3 id="travel-options">Getting to the venue</h3>
  …
</section>
```

In our demonstration, we've also arranged the `<details>` elements in a `<ul>` list. This isn't required, but it might benefit screen reader users who can hear the total number of items in the list when they first encounter it.

#### Being exclusive

A distinguishing characteristic of an accordion versus several unrelated disclosure components is that the accordion sections are coordinated; most implementations follow an _exclusive_ accordion model. To accomplish this, we need to arrange for no more than one accordion section to be open at a time.

The most straightforward way to accomplish this is to create a series of `<details>` elements that all share the same `name` value. In recent browsers this will cause each `<details>` element to behave in a coordinated way, where expanding one will automatically collapse the others.

```html
<!-- only one travel-options disclosure will be open at a time -->
<details name="travel-options">
  <summary><h4>Traveling by bike</h4></summary>
  …
</details>
<details name="travel-options">
  <summary><h4>Driving yourself</h4></summary>
  …
</details>
```

Notice that we use `<h4>` heading elements as the content for each `<summary>`. This is not required; plain text would work just as well. Our aim for using headings is to give screen reader users more options for finding and navigating the accordion summaries.

### Working example 

:::div{.demo}
{{ include "_pages/pro/demos/accordion/accordion.html" }}
<footer><a class="demo-link" href="/pro/demos/accordion">Open demo page with source code</a></footer>
:::

## Testing notes

### Test summary

When evaluating an accordion component for accessibility, add these checks to your usual testing process:

- Use the keyboard to navigate to the accordion using the <kbd>tab</kbd> key. Ensure that focus is clearly visible and that moving the keyboard focus to each accordion control is possible.
- Check that when using the <kbd>tab</kbd> key, keyboard focus moves in a logical, reading-like order from top to bottom and left to right (in English language content, for example). Focus must not disappear or jump around in an unexpected sequence.
- Toggle the expanded and collapsed state of an accordion section using only the keyboard, either by pressing the <kbd>space</kbd> key or <kbd>enter</kbd> key while an accordion control has keyboard focus.
- Using voice control software, ensure you can operate each accordion control by saying "click" and the visible text in the control. This should have the same effect as clicking it with a mouse.
- Use a screen reader to navigate to the accordion. Check that the screen reader announces the control element's label and whether it is expanded or collapsed.
- When accessing an accordion control, a screen reader should identify it as such; you may hear "disclosure triangle," "button," or "summary" depending on the browser and screen reader.
- It must be possible to read all content in an accordion interface when the document's font size is forced to display at 200% of its default size. This must be true on the narrowest viewport you support.
- With JavaScript disabled, check that all accordion content (or a comparable alternative) is available.

[^1]: "Using a caret is definitely better than using no icon at all or a random icon in terms of conveying the expectation to stay on the page (and open an accordion); Using an arrow or a plus is not better than using no signifier at all." See _Accordion Icons: Which Signifiers Work Best?_ August 23, 2020, [Nielsen Norman Group](https://www.nngroup.com/articles/accordion-icons/).
[^2]: Webkit-based browsers, such as Chromium, have generally shipped with support for `<details>` elements having a `name` attribute since the end of 2023. Firefox shipped with this feature in July 2024. See [Can I Use](https://caniuse.com/mdn-html_elements_details_name) for more specifics.
[^3]: A good example is the [Progressively Enhanced HTML Accordion](https://adrianroselli.com/2023/08/progressively-enhanced-html-accordion.html#Not) tutorial which uses `<details>` and `<summary>` to build an accordion, a follow up to a previous article entitled "Details/Summary Are Not [insert control here]."
[^4]: WCAG [Success Criteria 2.5.3: "Label in Name"](https://www.w3.org/WAI/WCAG21/Understanding/label-in-name.html) (Level A) documents this requirement, which aims to "ensure that the words which visually label a component are also the words associated with the component programmatically. This helps ensure that people with disabilities can rely on visible labels as a means to interact with the components."
[^5]: This technique of providing names for regions of a page that can be read by assistive technology is documented in more detail on the _Techniques for WCAG 2.0_ guide [ARIA13: Using aria-labelledby to name regions and landmarks](https://www.w3.org/TR/WCAG20-TECHS/ARIA13.html).