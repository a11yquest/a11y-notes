---
title: Tabbed Content
description: Tabs are a common way to organize a series of related views in a limited space. See how to create tabs that work across devices and assistive technologies.
section: patterns
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
  published: "2024-02-14"
  changes:
    "2025-01-11": Added link to ACT (testing rules) page for this topic.
    "2024-03-03": Updated example used in demonstration to make it more comparable with example used in Accordion Guide.
assets:
  css: [_pages/pro/demos/tabbed-content/tabbed-content.css]
  js: [_pages/pro/demos/tabbed-content/tabbed-content.js]
related:
  "Test Criteria": /pro/tests/tabbed-content
---

## Introduction

In-page tabs are used to hide and show chunks of related content so that the user can focus on the aspect of the content they are interested in. In this way, they are functionally similar to related patterns such as [disclosure](/pro/guides/patterns/disclosure), accordion, or carousel.

## Designer notes

The tabbed content interface is well understood in computing; most web browsers organize sets of webpages using tabs, and they are easy to find in most operating systems settings.

### Limitations, considerations, and alternatives

The use of the tabbed content interface within a webpage comes with limitations and considerations.

- **Requires JavaScript:** To support assistive technology such as screen readers, several dynamic states and attributes must be managed as the user interacts with the tabbed content. No in-built feature is available in any browser or assistive technology to automatically manage that behavior while maintaining the semantics of a `tablist`, `tab`, and `tabpanel`. This must be authored with JavaScript, which must be running on the webpage.
- **Poorly suited to narrow viewports:** The usual practice is to arrange tabs in a horizontal row at the top of a tabbed interface. But this arrangement becomes impractical when either the screen is narrow, there are many tabs, or the user has enabled a setting to enlarge the displayed text size.

Assuming the content displayed in a tabbed interface needs to be accessible to all users, alternatives must then be designed and implemented for the relatively common scenarios of a non-JavaScript context or where the screen is too narrow to arrange the tabs according to convention. This effectively means you must develop multiple interfaces for the same content in different contexts.

This challenge is well-known enough that some have tried to create morphing interfaces that start as vertical accordions (which are much better supported in narrow contexts) but "turn into" tabbed components on wider screens. We consider this an anti-pattern. If you know that an accordion interface is adequate and required by some users or in some scenarios, use an accordion all the time. To do otherwise is to accept the additional expended effort and inefficiency of implementing the same feature in multiple ways.

#### Consider the need to switch back and forth

The convention is that a tabbed interface will present one content panel at a time. This naturally makes it a poor design choice when content panels need to be compared to one another. Switching back and forth creates a barrier due to the increased cognitive and memory load necessary to compare one tab to another when you can only see one at a time. When users are likely to want to make side-by-side comparisons, a disclosure interface or a simple page showing all the options is a more accessible interface.

### Understand the working parts

A tabbed interface is a semantic as well as a visual representation. By this, we mean that users who may not be able to see the screen should still understand that they are interacting with each of the semantic parts of the overall component.

As implemented by HTML and ARIA (Accessible Rich Internet Applications) standards, a tabbed interface is composed of the following parts:

- **A tablist:** This element acts as a container for all related tabs. This should be near and immediately preceding (in reading order), the corresponding tabpanel content.
- **tabs:** A series of control elements grouped within a single tablist. They each provide a label and interactive control for a corresponding tabpanel. When a tab becomes selected, its corresponding tabpanel should become visible. Only one tab should be selected at any given time.
- **tabpanels:** Each tabpanel presents the corresponding content made visible when its controlling tab becomes selected. Only one tabpanel should be visible at a time.

<figure>
  <img src="/static/img/guides/tabbed-content/tabbed-content-structure.svg"
       alt="A horizontal rectangle labeled 'tablist' contains three smaller rectangles labeled 'tab'. Below the tablist are three stacked rectangles labeled 'tabpanel.' An arrow connects the selected tab to the topmost tabpanel." class="invert-when-dark" style="max-width:28rem;padding:0.4rem">
  <figcaption>A tablist contains tabs. After the tablist, tabpanels are visible or not visible depending on which tab is selected.</figcaption>
</figure>

### Assistive technology experience

Users of assistive technology must be able to access the content within the tabpanels. This should be true even if JavaScript is unavailable.

- **Keyboard only:** The user must be able to move keyboard focus to each (non-disabled) tab control.
- **Perceive tab labels:** The user must be able to perceive the accessible name of each tab. A screen reader may announce the total number of tabs present, for example, "tab, one of three."
- **Perceive tab state:** The user must be able to perceive whether a tab is currently selected or not.
- **Select a tab:** Using a mouse, touch, keyboard, or voice control, the user must be able to select a tab.
- **Perceive content:** Upon selecting a tab, the user must be able to navigate to the corresponding tabpanel and perceive its content.

#### Accessible content without JavaScript

Implementing a dynamic interaction utilizing the `tablist`, `tab`, and `tabpanel` elements for assistive technology without using JavaScript is not possible. This raises the question of how to present tabbed content when JavaScript isn't available.

A suitable fallback experience is to simply display all the tabpanel content. In this state, each tabpanel must have a visible title to differentiate it from its neighboring tabpanels. For this reason, in our working demonstration, we include a descriptive heading at the top of each tabpanel.

The next question concerns the tabs. Without JavaScript, they cannot function as tabs. The option include:

- **Hide the tablist:** When JavaScript is not available, you could hide the tablist (and its tabs) using CSS. This would reduce the entire tabbed interface to just the tabpanel content, which may be sufficient when no better alternative exists.
- **Present the tablist as a local table of contents:** Alternatively you may think of each tab as a link to its corresponding tabpanel content. Without JavaScript these links would function as a table-of-contents. This approach would be suitable if the expanded tabpanel content were very long, and navigating across it all would be made easier by having a list of internal links at the top. [^4]

#### Responsive display

The layout of tabbed content requires enough horizontal space to accommodate all the tab labels, even when the user has enlarged their font size. Many mobile phone users will access your content with a viewport no wider than 400 pixels. [^1] If a user needs or prefers to enable larger text sizes to improve legibility (up to 200% of the default), [^2] that would leave space for only about five average-sized English words arranged horizontally, [^3] roughly three or four tabs.

How should this presentation adapt when there is not enough horizontal space to accommodate all tabs? Unsuitable options are sometimes used:

- **Wrapping tabs:** The thinking goes that if words wrap in a sentence, then tabs should wrap in a tablist. The problem with this is that a tab's position visually connects it to its corresponding tabpanel. This connection is lost when there is a jumble of other tabs in between the two. While this approach does keep the tabs accessible to screen readers, it results in a broken-looking and confusing visual interface.
- **Truncating tabs:** With this approach, the text in the tabs becomes truncated on narrow viewports. So, for example, "Traveling by bus" might be displayed as only "Tra…". It should be obvious why this would create confusion, especially if the most relevant parts of the tab label were truncated away. And users who rely on voice control software would be left to guess the accessible name of the tab when they need to say it.

<figure>
  <img src="/static/img/guides/tabbed-content/tabbed-tide-table.png"
    alt="The text 'Tide tables for the next seven days' heads a carousel-like row of dates. One date is selected, as shown by a darkened background. Below are the high and low tides for that date. An arrow button indicates that more dates can be accessed to the right." class="invert-when-dark" style="max-width:21rem;width:100%;padding:0.4rem">
  <figcaption> Another possible solution is to present the tablist in a side-scrolling interface, as shown in this BBC weather content. This keeps the tabs arranged horizontally and allows access (after scrolling) to all tabs on narrow screens.</figcaption>
</figure>

Always include a fallback presentation to display the tabs accessibly when horizontal space isn't sufficient. It may be unavoidable that the visual link between the selected tab and tabpanel is less obvious under such a fallback. Screen reader users should be unaffected (and unaware) of your narrow-view fallback since the layout changes should be purely visual.

### Variations

So far, we've assumed a usual approach of arranging the tablist across the top with the related tabpanels below. You could also arrange the tablist vertically, to the left of the tabpanels. This will still appear in reading order for users who navigate by keyboard and use a screen reader. Use caution if placing tabs _after_ their tabpanel content however. This will seem unnatural and confusing to users who navigate left-to-right and who will encounter the tabpanel content before its related tab.

We also recommend requiring users to reveal each new tabpanel using a deliberate action, such as clicking the tab or pressing the <kbd>return</kbd> key. In some implementations, merely moving the keyboard focus point to a tab will cause it to become selected. This means that when a screen reader user moves keyboard focus over a list of tabs, possibly just to hear the options, they will also activate every tab and reveal every tabpanel as a side effect.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for tabbed content has defined the following:

- What content will label the tab for each section of tabbed content?
- How will the keyboard-focused, selected, and unselected states of a tab be visually indicated? How will these indicators be visible and understandable without color or in a forced-color display mode where background colors may be removed or overridden?
- How will the tablist accommodate a list of tabs wider than the available display space on a narrow viewport?
- What is the expected navigation for keyboard-only users? Can the user skip the tabbed content? How shall they navigate across the tablist or from a selected tab to the corresponding tabpanel and back?
- When JavaScript is unavailable, how will the content be presented to users, including those relying on assistive technology?


## Developer notes

### HTML

#### Tablists and tabs

The semantics for HTML elements acting as a tablist or tab are derived from its `role` attribute. The example below uses a `<div>` element as the HTML basis of the tablist and `<button>` elements as the basis of the tabs.

```html
<div role="tablist">
  <button role="tab" aria-selected="true">First Tab</button>
  <button role="tab" aria-selected="false">Second Tab</button>
</div>
```

Be aware that the `tablist` and `tab` roles and semantics are incompatible with other competing semantics. For example, if you assign a `tablist` role to a `<ul>` element, you must _remove_ the list item semantics by assigning it a `role="presentation"` attribute.

```html
<!-- be careful, list item semantics are not supported in a tablist role -->
<ul role="tablist">
  <li role="presentation">
    <button role="tab" aria-selected="true">First Tab</button>
  </li>
</ul>
```

You could use other base HTML elements as tabs; semantically, they will be communicated as whatever their `role` is. But remember, your base element should degrade to a sensible default when JavaScript is unavailable. For example it would make sense for each element in a tablist to fallback to an `<a>` or `<button>` element when it could not be enhanced into a functioning tab.

:icon[flag] Adding a `role="tab"` attribute to an HTML element will cause it to be announced to assistive technology as a "tab," but it will not make it behave any differently than it otherwise would. To make a tab _behave_ as a tab, you must add the appropriate JavaScript to implement that behavior.

To avoid the scenario where an element has a `role` of `tab` but JavaScript isn't available to make it behave as a tab, don't manually add the `role` to the base HTML element; use JavaScript to upgrade the base element with the appropriate `role` while also adding the correct behavior all at the same time.

#### Readable, meaningful tab names

Users who rely on voice control software to interact with webpage controls may speak the accessible name of an onscreen element to tell their assistive technology which element to move focus to and to activate it. Provide a label for each tab that is readable and meaningful.

#### Indicate which tab is selected

It must be discernible which tab is currently selected, for screen readers as well as visually. Don't rely only on changes to a tab's background color for this since background colors are overridden when users enable forced color mode settings. We use changes in the tab borders to visually indicate which tab is selected in our demonstration. Element borders remain visible when forced color mode is enabled.

#### Disabled tabs?

Disabling tabs could be confusing to users. Does the related tab content still exist when a tab is disabled? Is it still reachable and readable? If not, how should this be communicated to users of assistive technology (even when JavaScript is unavailable)?

If you plan to disable a tab, you should choose a base element for your tab that already supports the intended behavior. Assuming your tabs are scripted to react to a `click` event, it makes sense to use a `<button>` element as your tab element since a `<button>` will already ignore `click` events when disabled.

Our demonstration includes tabs created from both `<a>` and `<button>` HTML elements and shows how a disabled tab would be presented.

#### Tabpanels

The semantics of a tabpanel is created with the `role="tabpanel"` attribute.

```html
<div role="tabpanel">First Panel</div>
<div role="tabpanel">Second Panel</div>
```

There are different options for associating each tab to its corresponding tabpanel. How you choose to do this depends on how you intend to author the JavaScript that will control the tabbed content behavior; there isn't any standardized method built into browsers. For example, you might think that adding an `aria-controls` attribute to a tab would be a sensible way to associate it with the tabpanel it controls. Unfortunately, this attribute is poorly supported and has well-known practical issues. [^6]

There may not be any _harm_ in using `aria-controls` to indicate to your JavaScript that a certain tab controls a certain tabpanel. Just don't expect it to be helpful to most screen reader users on its own. We prefer to use a generic `data-target` attribute on each tab and avoid the ARIA support questions altogether.

It is best practice to give each `tabpanel` a label. A common approach is to add an `aria-labelledby` by attribute to the tabpanel which references the related tab. This adds no functionality to the tabpanel but does cause screen readers to announce the content of the referenced tab when it encounters the tabpanel. This may be helpful to some users.

> [!CAUTION]
> The intended purpose of the `aria-labelledby` attribute is unrelated to tabbed interfaces. Logically, it may be assigned multiple values, any of which may have nothing to do with tabs. Use caution when assuming this general accessibility attribute automatically creates a relationship between a tabpanel and a tab; that's not its purpose and it doesn't.

```html
<div role="tablist">
  <button id="tab-1" role="tab" data-target="#panel-1" aria-selected="true">
    First Tab
  </button>
  <button id="tab-2" role="tab" data-target="#panel-2" aria-selected="false">
    Second Tab
  </button>
</div>

<div id="panel-1" role="tabpanel" aria-labelledby="tab-1">
  First Panel
</div>

<div id="panel-2" role="tabpanel" aria-labelledby="tab-1">
  Second Panel
</div>
```

### A working example

:::div{.demo .needs-js}
  {{ include "_pages/pro/demos/tabbed-content/tabbed-content.html" }}
  <footer><a class="demo-link" href="/pro/demos/tabbed-content">Open demo page with source code</a></footer>
:::

## Testing notes

### Test summary

When evaluating tabbed content for accessibility, add these checks to your usual testing process:

When accessing tabbed content (that is not disabled) using assistive technology, and when JavaScript is active:

- Using only the keyboard, it must be possible to operate and consume all content within the tabbed content, for example, pressing the <kbd>space</kbd> or <kbd>enter</kbd> to select a tab and reveal the corresponding tabpanel content.
- When a tab is encountered by a screen reader, it should announce "tab," the name of the tab, and "selected" if it is selected.
- A screen reader should announce the accessible name of the tabpanel and "tabpanel" when a tabpanel is focused.
- It must be possible to access a tabpanel having a selected tab. A tabpanel that does not have a selected tab must be hidden, including from accessible to assistive technology.
- It must be possible to read the entire accessible name of any tab when the document's font size is forced to display at 200% of its default size. This must be true on the narrowest viewport you support.
- It must be possible to distinguish which tab is currently selected, visually and when using a screen reader This must be true even when forced color mode is in effect.
- It must be possible to select any tab using voice control software by speaking the visible name of the tab.

When accessing tabbed content that is disabled and when JavaScript is active:

- The visual appearance of the tab should indicate that it is disabled.
- It must not be possible to select the disabled tab.

When using assistive technology and JavaScript is not active:

- A screen reader must not announce the semantics of the tabs and tabpanels.
- The content of all tabpanels must be reachable and readable using the keyboard and screen readers.

[^1]: Mobile phone viewport statistics via [Statcounter GlobalStats, Mobile Screen Resolution Stats Worldwide Jan 2023 - Jan 2024](https://gs.statcounter.com/screen-resolution-stats/mobile/worldwide).
[^2]: We aim to support 200% text enlargement following WCAG (Web Content Accessibility Guidelines) Success Criteria 1.4.4, [Resize Text (Level AA)](https://www.w3.org/WAI/WCAG21/Understanding/resize-text.html).
[^3]: This is based on an average of 4.7 letters per English word. See [English Letter Frequency Counts: Mayzner Revisited](http://norvig.com/mayzner.html).
[^4]: There are arguments for and against treating a tablist as a table-of-contents. But we were convinced by a study conducted by the BBC News digital design team into this question, which included blind and partially sighted participants. While all approaches were found to be problematic in some way, the most usable compromise was one where tab semantics were implemented when JavaScript was available, and the interface behaved as a simple table-of-contents (moving focus to panels on tab activation) without JavaScript. See [BBC GEL, Tabs, Related research](https://bbc.github.io/gel/components/tabs/#related-research).
[^6]: We direct your attention to this article by our friend Heydon Pickering, named [Aria-Controls is Poop](https://heydonworks.com/article/aria-controls-is-poop/).
