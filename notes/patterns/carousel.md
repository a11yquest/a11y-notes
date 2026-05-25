---
title: Carousel
description: Slick, side-scrolling carousel components that also happen to be fully accessible. Our guide will show you how.
section: patterns
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
  published: "2024-03-13"
  changes:
    "2025-01-11": Added link to ACT (testing rules) page for this topic. Updated demo to adapt to <tt>prefers-reduced-motion</tt> OS settings.
assets:
  css: [_pages/pro/demos/carousel/carousel.css]
  js: ["_pages/pro/demos/carousel/carousel.js"]
related:
  "Test Criteria": /pro/tests/carousel
---

## Introduction

The carousel pattern delivers an interface presenting a sequence of content slides that users can navigate by clicking "next" and "previous" buttons, swiping on a touch screen, or it can be scripted to advance automatically.

## Designer notes

Like the [tabbed content](/pro/guides/patterns/tabbed-content) pattern, carousels can help present a long series of content items in a compact and interactive way. This might be appreciated by users who want to avoid large amounts of vertical scrolling on small screens, for example.

### Use cases

Carousels naturally present content in a linear and sequential interface. This makes the most sense when the content items form a collection of related items and represent a serial progression. For example, surveys of carousels to present content in a "story" format showed that user engagement was increased [^3] versus a simple, unorganized listing.

#### Good at hiding

A good use case for a carousel is to hide content from users who may not be interested in it. Like an [accordion](/pro/guides/patterns/accordion), it makes it easier for users to scroll past a collection of content they don't want to bother with. Meanwhile, interested users can choose to dive in.

### Usability concerns

While a carousel pattern brings interactivity and interest to an interface, consider the potential accessibility and usability issues it raises before deciding to apply it:

- **Complexity:** Carousels are prone to unclear keyboard navigation, content that may be partially obscured or that moves in and out of view, multiple controls, and motion/transition effects, all of which add a heavy usability and understandability burden to disabled or assistive technology users.
- **Increased effort:** For users who are already in the habit of scrolling down to see more content, introducing a different interaction model can create a barrier. This requires learning and temporarily exercising a new set of interactions, for example, moving a keyboard focus point back and forth while repeatedly clicking a button.
- **Discoverability:** Carousels are not a standardized component of web browsers so the control interface and supported interactions can naturally vary from site to site and page to page, depending on the design and implementation. Users might not intuitively recognize that the carousel controls are interactive or that hidden content is available.
- **Searchability:** For text-based content, the searchability of hidden keywords and phrases may be limited. Many users rely on the convenience of in-page searches to quickly find content they are interested in. 
- **Hidden information:** Avoid using a carousel pattern to hide critical content you don't want users to overlook.
- **Requires JavaScript:** To support assistive technology such as screen readers, several dynamic states and attributes must be managed as the user interacts with the carousel. No in-built feature is available in any browser or assistive technology to automatically manage that behavior while maintaining the required ARIA semantics. This must be authored with JavaScript, which must be running on the webpage.

#### Introducing timing barriers

Automating the movement of a carousel, perhaps in an attempt to increase the visibility of slide content, exacerbates all of the accessibility problems with carousels in general and introduces new barriers.

- **Uneven reading pace**: Timed content transitions can frustrate users with a faster or slower reading pace. Users with cognitive or attention deficit disorders or who are otherwise managing language or reading barriers need more time to scan and absorb information. Conversely, slower speeds can lead to disengagement and missing out on hidden content.
- **Reaction time requirements:** Barriers are created for users, particularly those with motor skill limitations, who need to start and stop an auto-progressing interaction at the right moment to focus on the content items they are interested in.
- **Distraction:** Carousels with constantly changing content, potentially with transition effects, make it difficult to concentrate on nearby content and increase the likelihood of distraction.

Unless the only purpose of the web page is to play a slideshow, any auto-advancing carousels must incorporate an accessible pause/stop feature for users who find such content to be a barrier. [^5]

#### It's easy to get wrong

Studies show that the work of managing usability issues with a carousel is considerable and one that most sites get wrong. [^1] When accessibility requirements are included, additional specialized coding techniques must be implemented correctly, adding to existing testing and support regimes.

This points to considerable implementation and support costs when using complex custom components, which should be weighed against any UX benefits you intend to deliver.

### Anatomy of a carousel

Our working definition of a carousel interface features a series of slides presented one at a time. Variations exist in which the slides are paged and displayed in small groups; the documentation in this guide applies to either implementation.

:::figure
<img class="figure-img img-fluid invert-when-dark" style="max-width: 32rem; background:white; padding:1em" src="/static/img/guides/carousel/carousel-diagram.svg" alt="Diagram of carousel parts showing clipped, inert slides to the side and a visible slide in the center.">

-- Only the current slide (or group of slides) is visible and can be interacted with by keyboard or assistive technology; all other slides are clipped out of view and are non-interactive. Hidden slides cannot receive focus via keyboard navigation.
:::

#### The carousel

Carousels have many working parts, but you should present the entire compound component as a group, visually and to screen readers. This improves the experience of navigating to and around the content.

Giving the carousel a concise summary-like title, displayed in a heading before the rest of the carousel content, will help users who navigate by heading.

#### The slides

The content of a carousel is a series of items that are themselves groups of more specific content. Giving each slide a title, displayed in a subheading before the rest of the slide content, will help users understand and navigate into or across any given slide.

#### The viewport

The core purpose of a carousel is to limit the number of slides visible at any given moment. A typical pattern is to show one slide at a time in a single-slide viewport, but variations exist that present pages of slides. Importantly, slides outside the viewport are not visible and, similarly, should not be accessible to assistive technology until they are moved into the viewport.

For users who navigate by keyboard, the keyboard focus point does not need to travel across and into _every_ slide but only the currently visible content in the viewport. This simplifies <kbd>tab</kbd> key navigation, meaning users are not required to traverse every slide to get across the carousel.

Notice that this differs from a **slider pattern** or simply a side-scrolling content area on a web page. While the distinction can get blurred with hybrid patterns, for this guide, we define a carousel as having a distinct viewport that determines which slide or slides are visible and hidden.

#### The controls

To move slides into and out of the viewport, accessible controls should be provided. Commonly, the "next" and "previous" buttons move a slide (or page of slides) into and out of the viewport.

For an auto-advancing presentation, "play," "pause," or "stop" buttons must be provided.

#### The progress indication

Because only one slide (or a small number of slides) is ever visible, it can be difficult for users to understand where in the overall sequence of slides they currently are.

A progress indicator is useful for visualizing (or, in the case of assistive technology, describing using text) the user's progress. Visually, a small series of dots can represent the overall carousel content, showing the total number and the currently visible slide. For screen readers, the equivalent information must be presented as text, for example, "Slide 1 of 8."

### Accessibility experience

#### Keyboard navigation

> [!NOTE]
> The specific source order of the carousel viewport and controls is subject to design. Whether you place the Previous and Next buttons together, before or after the viewport, or on opposite sides of the viewport, for example, is something you should test with your own usability research.

When keyboard focus arrives at a carousel control, by using the <kbd>tab</kbd> key for example, a clearly visible focus style must indicate this.

Moving the keyboard focus from a point before the carousel to a point after the carousel without traversing through every focusable element on every slide must be possible. In other words, slides that are not currently visible must not be in the keyboard focus order.

#### Screen readers

When a screen reader encounters a carousel, it should announce that it is a "carousel" (or a comparable description in a localized language) and announce its title, such as "Summer recipes, carousel."

Similarly, when a screen reader encounters the currently visible slide, it should announce that it is a "slide" and announce the title of the slide, such as "Agave and Lime Punch, slide."

The controls for the carousel should each be announced as a "button" along with the control label, such as "Next slide, button" or "Previous Slide, button." If a control is not currently usable because there is no previous or next slide to navigate to, the screen reader should announce that the button is disabled or "dimmed."

When the currently visible slide changes, the screen reader should indicate this change by announcing the progress, for example, "Slide two of five."

#### Voice control

When a voice control user speaks the command "click," followed by the label of a carousel control, the carousel should respond as if a mouse had been used to click the control.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for a carousel pattern has defined:

- What will the title/heading of the carousel be? Screen reader users may use this to navigate to the feature.
- What will each slide's title/heading be? What will the content be? Screen reader users may use this information to identify the topic of the current slide.
- How will each of the carousel controls be presented? What is the expected source order as the keyboard focus moves through the content?
- Will the carousel be configured to progress automatically? If so, how will users opt in to, opt out of, or disable this feature?


## Developer notes

### HTML

#### Landmarks and groups

We wrap the entire carousel in a `<section>` having a label. This creates a landmark that a screen reader user can navigate to (or skip over if they choose).

Having an HTML heading at the top of the carousel gives screen reader users the benefit of being able to find the content when navigating by heading too.

```html
<section
  aria-labelledby="carousel-heading"
  aria-roledescription="carousel"
>
  <h3 id="carousel-heading">
    Featured Recipes
  </h3>
  …
</section>
```

Notice that we use the `aria-roledescription` attribute. This attribute allows you to override how a screen reader announces the role of an element. In our use case it is helpful because it means a screen reader can describe the area as a "carousel" rather than just a generic section.

> [!WARNING]
> Use the `aria-roledescription` attribute with caution. It can impede accessibility if it causes a screen reader to announce an element in ways that confuse or obscure the purpose or intended user interaction for that element.

We wrap each slide in an element with the `role="group"` attribute. As above, we override the role announced by screen readers using the `aria-roledescription="slide"`.

```html
<div
  role="group"
  aria-labelledby="slide-1-heading"
  aria-roledescription="slide"
>
  <h4 id="slide-1-heading">Agave and Lime Punch</h4>
  …
</div>
```

Notice that we gave the slide a role of `group` and then overrode that role for screen readers to be `slide`. Why the double roles? The `aria-roledescription` attribute is specified [^4] as a way of _overriding_ an existing role, so we need to provide an existing role of `group`.

:icon[flag] The `aria-roledescription` attribute can only be used to override elements that already have an explicit or implicit role.

#### Indicating progress

A row of dots displayed below the carousel viewport is a typical way to visualize both the number of slides and the current slide's position in that series. This must be implemented so that it remains visible when the user has enabled high contrast mode (HCM) or forced color mode.

Typically, when in HCM, the web browser overrides all colors, including background colors (and background images too). For this reason you cannot use background color to accessibly differentiate a "current" progress dot from its neighbors.

In the demonstration, we use the dot's border width to create the appearance of an empty or a filled-in circle. This works because `border-width` is not affected by high contrast or forced color display modes.

:icon[flag] Read more about high contrast mode in our [Display Modes and Preferences Guide](/pro/guides/practices/display-modes).

Naturally, the dots are only a visual indicator; we must also provide a text equivalent for screen readers.

```html
<div class="carousel-progress">
  <span
    class="visually-hidden"
    aria-live="polite"
  >
    Slide 1 of 5
  </span>
  <span class="dot" data-current="true"></span>
  <span class="dot"></span>
  <span class="dot"></span>
  …
</div>
```

Notice that the text version of the progress indicator is visually hidden (using [a CSS class](/pro/guides/practices/hiding-things#the-visually-hidden-css-class)) while the dotted version is visual only (since they contain no accessible content). When providing the same information in different ways like this, it's crucial to ensure they offer a comparable experience or level of information.

The `aria-live="polite"` attribute on the text version of the progress indicator means that a screen reader will announce any change to the content of that element, but _politely so_, meaning without interrupting any already in-progress announcements.

### Accessible content without JavaScript

Implementing a dynamic and accessible carousel (as we define "carousel") without using JavaScript is not possible. This raises the question of how to present the carousel content when JavaScript isn't available.

A suitable fallback experience is to simply display all the carousel slides. In this state, each slide must have a visible title to differentiate it from its neighboring slides. For this reason, we include a descriptive heading at the top of each slide in our working demonstration.

The ARIA semantics of the carousel that only make sense when it is interactive are intentionally added using JavaScript. This ensures that, in the absence of JavaScript, we don't accidentally leave carousel semantics in place for assistive technology when it doesn't apply.

For CSS styles that are only appropriate on the JavaScript-enhanced version we use a CSS class name added by JavaScript.

:icon[flag] Read more about controlling CSS styles based on JavaScript in our [Progressive Enhancement and Responsive Design Guide](/pro/guides/practices/progressive-design#reacting-to-a-no-javascript-context).

This allows us to target the carousel's style based on the presence of JavaScript. For example, the progress indication dots are useless without JavaScript and would confuse users if left visible. The following CSS rule tidies them away in that case.

```css
.no-js .carousel-progress .dot {
  display:none;
}
```

### Working example 

:::div{.demo .needs-js}
{{ include "_pages/pro/demos/carousel/carousel.html" }}
<footer><a class="demo-link" href="/pro/demos/carousel">Open demo page with source code</a></footer>
:::

## Testing notes

### Test summary

When evaluating a carousel component for accessibility, add these checks to your usual testing process:

- Use the keyboard to navigate the carousel using the <kbd>tab</kbd> key. Ensure that focus is visible and that moving the keyboard focus to each carousel control is possible.
- Check that when using the <kbd>tab</kbd> key, keyboard focus moves in a logical, reading-like order from top to bottom and left to right (in English language content, for example). Focus must not disappear or jump around in an unexpected sequence.
- Ensure that it is possible to advance the carousel slides forwards and backward with the carousel controls, using the mouse or the keyboard, either by pressing the <kbd>space</kbd> key or <kbd>enter</kbd> key while a carousel control has keyboard focus.
- Using voice control software, ensure you can operate each carousel control by saying "click" and the accessible name of the control. This should have the same effect as clicking it with a mouse.
- Use a screen reader to navigate to the carousel. Check that the screen reader announces the "carousel" role and the title of the carousel.
- It must be possible to read all content in a carousel interface when the document's font size is forced to display at 200% of its default size. This must be true on the narrowest viewport you support.
- With JavaScript disabled, check that all carousel content (or a comparable alternative) is available.

[^1]: Jamie Holst, 2019. "Our UX benchmark reveals that only 41% of the sites that have a homepage carousel have an implementation that's largely free from usability issues." [9 UX Requirements for a User-Friendly Homepage Carousel Design (If You Need One)](https://baymard.com/blog/homepage-carousel).
[^2]: Keya, Rashika Tasnim, 2020. "Carousel has many accessibility and usability issues which suggested that it is better to avoid using a carousel on any kind of website." [Universal design and usability investigation into carousel interaction](https://oda.oslomet.no/oda-xmlui/bitstream/handle/10642/9250/keya_mauu2020.pdf) [PDF].
[^3]: Socialinsider and Bannersnack, conducted 2017 to 2020. A survey of user interaction on Instagram found that "carousels bring higher engagement rates than videos or images," with "1.92% average engagement per post." [https://www.socialinsider.io/data-geeks/Instagram-Carousel-Study.pdf](https://www.socialinsider.io/data-geeks/Instagram-Carousel-Study.pdf) [PDF].
[^4]: See Accessible Rich Internet Applications (WAI-ARIA) 1.1, [specification of WAI-ARIA roles, `aria-roledescription`](https://www.w3.org/TR/wai-aria-1.1/#aria-roledescription).
[^5]: See WCAG, Success Criteria 2.2.2, [Pause, Stop, Hide (Level A)](https://www.w3.org/WAI/WCAG22/quickref/?versions=2.1#qr-time-limits-pause) "For any auto-updating information that starts automatically and is presented in parallel with other content, there is a mechanism for the user to pause, stop, or hide it or to control the frequency of the update unless the auto-updating is part of an activity where it is essential."