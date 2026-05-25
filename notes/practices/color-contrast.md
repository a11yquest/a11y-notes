---
title: Color Contrast
description: A guide to designing and implementing color contrast which is accessible.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    reviewer: [ian, gareth]
  published: "2023-09-03"
  changes:
    "2024-04-02": Added information regarding contrast requirements of non-text elements.
assets:
  css: []
  js: []
---

## Introduction

Many people experience barriers when forced to use a website with insufficient contrast. This may include people with low vision, people who are colorblind, people who are using a small or low-resolution screen, or those who are in a high-glare environment, or those who have turned brightness down to preserve the battery life on their device. Insufficient contrast can make basic tasks like reading text, identifying links, and navigating difficult. Displaying content with sufficient contrast is a basic accessibility requirement. [^1]

## Designer notes

### A primer

Terms used when discussing accessibility and color contrast:

- **Color** refers to the combination of hue, saturation, and luminance (HSL).
  - **Hue** is commonly expressed as the name of the color, such as "red" or "blue".
  - **Saturation** refers to the intensity of the color, either intense or dull.
  - **Luminance** refers to the perceived brightness of a color, either bright or dark.
- **Contrast** in terms of accessibility, is the difference in **luminance** between two colors. It is expressed as a ratio between the most bright color and the less bright color, like _3:1_, pronounced "three to one." (More about this ratio is coming up next.)

While color can be adjusted to have higher or lower luminance by adding white or black or by changing the saturation, the colors themselves have an intrinsic luminance. For example, yellow has high luminance, whereas red and blue have low luminance.

:::figure
<img src="/static/img/guides/contrast/example-luminance.svg" style="max-width: 12rem" alt="The first example shows the word Example rendered in medium blue on a medium yellow background. The second example shows the word Example rendered in medium blue on a medium red background.">

-- Medium blue text on a medium yellow background will appear to have a higher contrast (4.7:1), but the medium blue text on a medium red background will appear to have a lower contrast (1.7:1).
:::  

### The ratio

Color contrast is communicated as a ratio that tells us the difference between two colors. The higher the contrast ratio, the more different the colors; the lower the ratio, the more similar the colors.

Contrast ratios range from 1:1, meaning _no difference_ between the two colors, up to 21:1, meaning the greatest possible difference. This ratio is easy to measure using [any of the free tools](https://webaim.org/resources/contrastchecker) available online.

Web Content Accessibility Guidelines (WCAG) define the requirements for contrast for web content to be considered accessible. For example, to reach WCAG Level AA [^2] standard:

- Small text should have a contrast ratio of 4.5:1 or higher against its background
- Large text and user interface (UI) components should be 3:1 or higher

Note that text is considered "large" if it is at least 18pt (or approximately 24px) in size when not bold or 14pt (or approximately 18.7px) in size when it is bold.

When aiming for a higher AAA level of accessibility, text contrast should be 7:1 or, for large text and UI components, 4.5:1. [^color-picker]

No contrast requirement exists for purely decorative elements (which contribute no meaning to the content) or elements in a disabled state. Neither does it apply to a brand logotype.

### Shape matters

For people with limited sight, readability is affected by more than _just_ contrast. Larger text with heavier character strokes is generally more legible at a lower contrast than smaller or thinner text is. This is why the contrast requirement for larger text is lower than for smaller text. In effect, you can use a wider range of color combinations for large or heavy text, which can be helpful for the design of pages, particularly headings.

:icon[flag] Learn more about font weight in our [Typography](/pro/guides/practices/typography#font-weight) Guide.

### Non-text elements

Not all information on a web page is expressed with text. Icons, form elements, and charts, for example, convey information without using text. What are the contrast requirements for these elements?

Essentially, if a visual element conveys information that is required for understanding or using the content, it requires a contrast ratio of at least 3:1 against the surrounding, adjacent colors.

For example:

- **State indicators:** Users should not struggle to see if the checkmark is present in a checkbox input, for example. If a visual change must be perceived to detect a state change, that must be presented with sufficient contrast.
- **Target boundaries:** The edges of interactive elements like buttons or form input elements must be perceivable so that users know where to click to activate those elements. This is generally indicated with borders. Since users require this information to use the elements, it must be presented in sufficient contrast.
- **Icons:** Where icons are used to express information visually, sufficient contrast must be provided.

#### Exceptions

This guidance wouldn't apply to graphical elements that are purely decorative. Imagine the element was made invisible; could you just as easily understand and use the web page? If so, it may be considered decorative. Decorative elements have no contrast requirement.

The other exception is for cases where the color _is_ the information. As an example, we have a graphic illustrating low contrast. Since the information conveyed is the low contrast, it can be allowed; the information itself would be lost or contradicted if we raised the contrast. (We also make the same information available as sufficiently-contrasted text, so that all users can perceive it.)

### Differences in perception

Not everyone perceives colors in the same way. A significant portion of the population [^4] is less able to distinguish certain hues from each other: red from green or blue from yellow, for example. The specific contrast requirements defined in WCAG generally consider this, so the contrast ratio should be effective regardless of the hues being compared. [^3]

{{# @COMMENT: The approached being defined for WCAG 3 further takes this into account and used a different way to calculate contrast. It might be worth mentioning here, but still leaning on WCAG 2 approach for now. #}}

:icon[flag] Learn more about how to design for color blindness in our [Color and Meaning](/pro/guides/practices/color-and-meaning) Guide.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for contrast has defined:

- Ensure that you have been given the exact color values, as hex or HSL for example, for each element in the design.
- If possible you should also have alternatives for users who prefer higher or lower levels of contrast.


## Developer notes

### HTML structure

When using images as the background to an element, be aware that you should be prepared for scenarios where the image does not load. For example, if the design calls for white text over a dark image, will the text still be readable if the image doesn't load?

This possibility is common enough that you should also give such elements a dark `background-color` as a fallback.

### Style

You can code alternative color themes to use if the user has set the `prefers-contrast` preference in their operating system.

> [!NOTE]
> Some users prefer **less** contrast. This setting could be automated, for example, based on the time of day, dimming the brightness of their screen at night. Or it might be set to prevent triggering migraines or to assist with dyslexia by users who find high-contrast text difficult to read.

```css
/* default theme */
:root {
  --color-background: lightyellow;
  --color-foreground: darkslategrey;
}

@media (prefers-contrast: more) {
  :root {
    --color-background: white;
    --color-foreground: black;
  }
}

@media (prefers-contrast: less) {
  :root {
    --color-background: lightgray;
    --color-foreground: darkslategrey;
  }
}

body {
  background-color: var(--color-background);
  color: var(--color-foreground);
}
```

:icon[flag] Learn more about working with user display preferences in our [Display Modes and Preferences](/pro/guides/practices/display-modes) Guide.

## Testing notes

Testing for sufficient contrast is most easily conducted using automated testing tools, but manual testing is also recommended.

### Emulating blurred vision

Sufficient contrast is essential when users may be experiencing your web with blurred vision, in bright glare, or when distracted. Enabling a blurred vision emulation is a great way to test that text is adequately legible.

When using the Chrome web browser this emulation is available by following the steps below:

- Ensure that Chrome's DevTools interface is open: Use the _More Tools → Developer Tools_ application menu to open DevTools.
- Type the <kbd>command</kbd> <kbd>shift</kbd> <kbd>p</kbd> keyboard combination and then enter the text "render" to see all available rendering options.
- Scroll down to "Emulate vision deficiencies" category.
- Then select the "Emulate blurred vision" option.

To check contrast and legibility for users with color perception deficiencies, choose the "Achromatopsia" (to remove all color) option.

### Low screen brightness

The user experience can be very different between a screen at full brightness and one at lower brightness, perhaps due to power saving when the battery level is low on a device. While there is no good metric to assess this against, a manual test with brightness reduced to 75% of the device's maximum may give an idea of how colors may be perceived in these situations.

### Automated testing

The [Site Improve](https://www.siteimprove.com/integrations/browser-extensions/) browser extension is a simple way to check the color contrast of an entire web page quickly. It has settings for testing to WCAG levels A, AA, or AAA and will reveal each failing instance on the page under test.

[^1]: The [WCAG 2.1 Success Criterion 1.4.3 for Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance-minimum.html) (Level AA) requires that website provide enough contrast between text and its background.
[^2]: WCAG acknowledge that perfect accessibility is logically impossible (you can never provide all things to all people) so they rank levels of accessibility by how relatively few people are excluded. A level of AAA would exclude less, while a level of A would exclude more. _Any_ level of accessibility is far better than none, but there is a point of diminishing returns in effort versus the benefit that reaches impracticability. In general, most websites aim for AA level, but AAA is certainly not impossible. This website (which you are currently using) passes most AAA requirements.
[^3]: The scientific [Rationale for the Ratios Chosen](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html#visual-audio-contrast-contrast-73-head) is detailed in WCAG "Understanding SC 1.4.3" for those who want a deep dive. Not everyone agrees that this methodology is adequate though; the current algorithm, in WCAG 2, has been under review and plans for WCAG 3 include the use of an improved algorithm, called APCA (Advanced Perceptual Contrast Algorithm). This guide will be updated to reflect this change as new WCAG criteria are published.
[^4]: About 1 in 12 men have a color vision deficiency (color blindness), according to [US National Eye Institute](https://www.nei.nih.gov/learn-about-eye-health/eye-conditions-and-diseases/color-blindness).
[^color-picker]: Tools like our [Color Contrast Filter](https://codepen.io/micmath/full/bGPoZZg) can help.