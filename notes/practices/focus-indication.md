---
title: Focus Indication
description:  Presenting and managing a visible focus indicator in an accessible way.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [ian]
  published: "2023-09-03"
  changes:
    "2024-05-13": Added clarification regarding the rule of limiting keyboard focus to interactive elements.
    "2024-02-22": Updated browser focus styles illustration to match changes in recent browser releases, added note regarding default focus styles that cannot be overridden.
    "2024-02-21": Based on reviewer feedback, added section "Visible when focused."

assets:
  css: [_pages/pro/demos/focus/button-focus.css]
  js: []
---


## Introduction

Keyboard navigation is used by many people, including those with motor disabilities, visual impairments, or other conditions that make using a mouse difficult or impossible. A visible keyboard focus indicator lets users who rely on the keyboard find and track their location on the web page. This is a basic accessibility requirement for all web pages. [^1]

:icon[flag] Learn more about keyboard navigation in our [Keyboard Navigation](/pro/guides/practices/keyboard-navigation) Guide.

## Designer notes

### Understanding the focus indicator

Just as a visible onscreen cursor is required by users who operate a mouse, a visible keyboard focus indicator is required by keyboard users.

Any user interface component (meaning an interactive element perceived by users as a single control for a distinct function) must show a perceivable focus indicator when a keyboard user is able to interact with it.

> [!NOTE]
> If you use a mouse to control an onscreen cursor, imagine your experience if a website creator decided to hide the cursor. (Maybe they thought their website looked better without cursors?) Or they chose to make your cursor small and hard to find. You are hopefully beginning to understand the barrier created by websites that don't get keyboard focus right.

Developing a visible, recognizable, and consistent design for focus indication will help keyboard users find and track the keyboard focus point on your web page.

### A designed experience for keyboard users

By default, each web browser will display an in-built focus indicator to show which element currently has focus. This will have a different appearance depending on the web browser.

:::figure
<img src="/static/img/guides/focus/focus-indicator-default.png" style="width:100%; max-width:550px;" alt="The first focus indicator is a blue and white double line, the next is a light-blue line, the next is a white and black double line, and the last is a blue and white double line.">

-- Here the navigation link "Latin America" has keyboard focus in four different web browsers. This shows the visual differences of the default focus indicator among those browsers: Chrome, Safari, Firefox, and Microsoft Edge.
:::

 You might think web browsers know best when it comes to accessibility, so you shouldn't override their default focus indicator. Default focus indication styles are not guaranteed to be accessible with your content. It is intentionally left to you, the designer, to decide how to present the focus indicator to your users. This is for two reasons: firstly, you can match the style of your brand and aesthetic, and secondly, to ensure that the focus indicator's contrast and general visibility are sufficient in the context of the rest of your web page.

:icon[flag] Learn more about accessible color contrast in our [Color Contrast](/pro/guides/practices/color-contrast) Guide.

### Design constraints

What constraints exist when designing a focus indicator style? Generally, it must be large enough and noticeable enough for users to spot it on the web page easily. Our recommendation is to follow the  minimum accessibility requirements defined in the Web Content Accessibility Guidelines (WCAG) level AAA. These are paraphrased below: [^3]

- The **focus indication area** is the visible pixels on the screen that change when an element receives focus. So, for example, if the entire element were to change color with sufficient contrast on focus, that would be considered the focus indication area.
- The focus indication area must, at a minimum, cover an area equivalent to a 2 CSS pixel thick line around the component's perimeter.
- The focus indication area must have a change in contrast of at least 3 to 1 when compared to the same area in an unfocused state.
- The focus indication area must have a contrast difference of at least 3 to 1 against the adjacent pixels.

:::figure
<img class="display-inline-block" style="max-width:22rem;background-color:white" src="/static/img/guides/focus/focusindicator-examples.svg" alt="A blue button labelled 'Unfocused' next to five buttons labelled 'Focused' each with a variation of black lines or backgrounds.">

-- Several examples demonstrate focus indication styles which meet the minimum standards. In these examples the black pixels represent the focus indication area.
:::

Be careful when considering creatively-shaped, dashed or dotted focus indicators. It should be easy to recognize a style as a focus indication, typically a line around the focused element. And the constraints that involve areas and line thicknesses all assume a _solid_ line. If using a dashed line, you may have to double the thickness to achieve the same visible area of change.

Be careful if using focus indication style dimensions defined using relative CSS units, such as `%`, `em`, and `rem`. The requirement of at least 2 CSS pixels (`px`) must be maintained even in responsive layouts as they grow or shrink.

> [!NOTE]
> Remember, even if a proposed design meets the minimum technical compliance requirements, it should still be tested against your own usability standards.

There are a small number of elements where the focus indication style is determined by the web browser or assistive technology and cannot be overridden by CSS. For those elements the focus style requirements described here don't apply, however you should take care not to style the surrounding elements such that it is difficult or impossible to perceive the in-built focus style.

### Transition and animation effects

Transition and animation effects should never be overused. Flashy visual effects applied to a basic function like the focus indicator are not likely to impress users as much as you might hope. Remember that people who rely on keyboard focus indicators will see a transition effect _every time_ they press the tab key. Some users can even experience dizziness or disorientation in addition to distraction and annoyance, so always provide an alternative design without the transition or animation users can opt into. 

Ensure the focus indicator is fully visible for as long as the web page element has keyboard focus. We recommend that any transition that results in the focus indicator becoming smaller or less visible than the requirement should be avoided.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for focus indication has defined:

- The color, placement, and any transitions applied to focused elements.
- Any color variants for light or dark themes, with modification to ensure sufficient contrast.
- Variations for the range of possible focusable (non-disabled) interactive elements:
  - Web links
  - Buttons
  - Form input fields (text inputs, checkboxes, radio buttons, etc.)
  - Form select boxes
  - Form textareas
  - Any contenteditable elements (having the `contenteditable` attribute)
  - Media elements (`<video>`, `<audio>`) with playback controls
  - Embedded content (`<iframe>` elements) with focusable content
  - Tabular data (`<table>` elements) with focusable cells
  - Elements with a `tabindex` attribute set to a positive value
  - Custom components with interactive elements


## Developer notes

### HTML structure

Web page elements that the browser knows are interactive (inputs, buttons, and links, for example) will already be focusable with the keyboard by pressing the <kbd>tab</kbd> key. When building your own custom controls, the simplest option is to repurpose those built-in elements if appropriate, and focus should just work. In other cases, where you need to build interactive controls using _non-focusable_ elements, you could add a `tabindex="0"` attribute to make them focusable. This technique should be limited to components the keyboard user can interact with. There isn't any reason to make an ordinary block of text or an image focusable.

One exception to this rule is when combining dynamic content with interactive controls. For example, if a button has keyboard focus, and activating the button causes a dialog (or tab panel) to appear, moving keyboard focus to the newly displayed content might make sense if it is not already naturally in the focus order. The decision to do this must be weighed on a somewhat subjective basis of best usability; [^5] the usual rule of not making non-interactive elements focusable should be your default approach.

:icon[flag] Learn more about applying the `tabindex` attribute in our [Keyboard Navigation](/pro/guides/practices/keyboard-navigation#html-structure) Guide.

### Style

Web browsers use the CSS `outline` property to style the keyboard focus indicator by default.

- The `outline` does not occupy space in the box model, which is good because otherwise the page layout would reflow every time the user moved focus to a new element. Any replacement style you develop should also have this quality.
- You can only have an outline on all sides of an element; there is no way to specify just the top or right outline, for example.

#### Do not remove the `outline`

Suppose you want a focus indicator style to appear only on one or two sides of a focused element. In that case, the `outline` CSS property won't be much good to you: it will always appear surrounding the entire focused element. A popular alternative is to use the `box-shadow` CSS property instead. While this approach is acceptable, you must not remove the `outline` property.

Why? Because if the user is viewing your page in a [high contrast mode](/pro/guides/practices/display-modes#high-contrast-mode), the browser won't display your background color or box-shadow styles and without an outline that leaves no focus indication at all. Instead, when using `box-shadow` to indicate focus, keep the outline, but set its color to `transparent`. This works because forced color mode will override that transparent color with a more visible replacement while simultaneously removing the box shadow.

```css
button:focus-visible {
  outline: 2px solid transparent; /* preserve for high contrast mode */
  box-shadow: 0 3px goldenrod; /* draw on bottom only */
} 
```

#### Visible when focused

It can be confusing to people who navigate by keyboard if their focus point moves to an element that is currently hidden or which is obscured behind another element. It might appear as if their cursor has suddenly disappeared! If an element can be focused, you must ensure that it is visible (not hidden or obscured) while it has focus.

For example, a banner may cover part of the underlying webpage content if it is in a fixed position in the viewport. It must be possible for users who navigate by keyboard to see any elements that might be covered by that banner if those elements can receive keyboard focus.

#### Use `:focus-visible`

Web browsers try to be clever when they show the native focus indicator ring. [^2] For example, they will show it if you use a mouse to click a text-input field but not if you use a mouse to click a button. That feels natural, and users expect this.

If you use the `:focus` pseudo selector to author your own focus style, however, you may be surprised that the browser shows it unconditionally, no matter how the element received focus. To resolve this, a new CSS pseudo selector, `:focus-visible` (also called the "focus indicated" selector), was created. Think of `:focus-visible` as a _smart_ version of the `:focus` pseudo selector because it considers conventional expectations but can also be affected by user preference settings.

* `:focus` pseudo selector styles are **always** applied to focused elements, regardless of how they receive focus or any user preferences.
* The `:focus-visible` pseudo selector is applied conditionally. It only shows your focus style when it would show the _in-built_ focus ring. For example, your focus style will be shown when text input fields receive focus via a mouse or keyboard, but buttons will only show it when they receive focus via the keyboard.

:::div{.demo}
{{ include "_pages/pro/demos/focus/button-focus.html" }}
<footer><a class="demo-link" href="/pro/demos/focus/button-focus">Open demo page with source code</a></footer>
:::

#### Focus indicator transition

Adding a transition to the CSS `outline` property with the `:focus-visible` pseudo selector is possible.

```css
*:focus-visible {
  outline: var(--border-width-heavy) solid var(--color-focus);
  outline-offset: 1px;
}

@media (prefers-reduced-motion: no-preference) {
  *:focus-visible {
    transition: outline 0.2s ease-in-out;
  }
}
```

As with any animation or transition effect, consider users who may find them an accessibility issue. The `prefers-reduced-motion` query can be used to detect if a user has a preference for less animation.

:icon[flag] Learn more about detecting user display preferences in our [Display Modes and Preferences](/pro/guides/practices/display-modes#hidden-but-focusable) Guide.

## Testing notes

### Test summary

When evaluating a web page for accessibility of focus indication, add these checks to your usual testing process:

- Ensure the focus indicator is visible and distinct from the surrounding content. Check that it has accessible contrast and size.
- Navigate through the web page using <kbd>tab</kbd> key. Ensure that the focus indicator moves logically and expectedly among interactive elements such as links, buttons, form controls, and other actionable items. It must not appear on elements that are not interactive to keyboard users. Verify that it appears on interactive elements when they receive focus and disappears when the focus moves away.
- Ensure the focus indicator has a consistent, recognizable style throughout the web page.
- Combine the focus indicator with other interactive states such as mouse hover and active (pressed). Verify it remains visible and does not interfere with the interactive element's usability.
- Check the focus indicator on various web browsers, including desktop and mobile browsers. Test it on different operating systems and devices to ensure consistent behavior.
- If the web page includes custom components, such as drop-down menus or modals, ensure that the focus indicator works appropriately within those components.

[^1]: The [WCAG 2.1 Success Criterion 2.4.7 for Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance-minimum.html) (Level AA) requires that any keyboard operable user interface displays an accessible keyboard focus indicator  (except when the appearance of that focus indicator is prevented by the web browser or else the user has disabled it).
[^2]: A more detailed explanation of this is available in the [W3C Selectors Level 4 documentation](https://www.w3.org/TR/selectors-4/#the-focus-visible-pseudo).
[^3]: The [WCAG Success Criterion for Focus Appearance](https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance-minimum.html) details of many more example cases if you are interested in a deeper dive into the technicalities.
[^5]: There are no WCAG criteria forbidding the practice of making non-interactive elements keyboard focusable, but it is _usually_ pointless and confusing to do so. Best practice recommends against it except in rare cases where doing so can be shown to improve usability.
