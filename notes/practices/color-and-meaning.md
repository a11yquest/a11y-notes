---
title: Color and Meaning
description: Preventing barriers for people with visual impairments or who interpret color and contrast differently.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [ian, gareth]
  published: "2023-06-12"
assets:
  css: [_pages/pro/demos/color/add-icon.css, _pages/pro/demos/color-chart/patterns.css, _pages/pro/demos/color-svg/color-svg.css]
  js: [_pages/pro/demos/color/add-icon.js]
---

## Introduction

Using color to communicate or emphasize meaning in design can improve usability and accessibility for many users. However, you must not exclude the significant portion of the population who cannot perceive colors fully or at all. This includes individuals with vision conditions but also applies to those who may use devices incapable of displaying color (such as a braille display), who may have intentionally turned off color to improve contrast, or who may be using "reading mode" settings.

To keep your design accessible, you must not use color alone to provide information or to distinguish visual elements from one another. [^2]

## Designer notes

### Unsafe colors

Color vision deficiency (CVD), often called "color blindness," affects about 1 in 12 men and 1 in 200 women. This means that about 300 million people worldwide do not perceive certain color distinctions; for example, reds and greens or blues and yellows appear as similar or the same color; this affects colors that include those hues to varying degrees too.

:::figure
<p style="text-align: center">
<span role="img" aria-label="Red color swatch" class="preserve-color" style="background-color:#FF2E2E;display:inline-block;width:4rem;height:4rem;line-height:4rem;text-align:center;font-weight:bold"> </span>
<span role="img" aria-label="Green color swatch" class="preserve-color" style="background-color:#229805;display:inline-block;width:4rem;height:4rem;line-height:4rem;text-align:center;font-weight:bold"> </span>
<span role="img" aria-label="Ochre color swatch" class="preserve-color" style="background-color:#9E8026;display:inline-block;width:4rem;height:4rem;line-height:4rem;text-align:center;font-weight:bold"> </span>
</p>

-- People with the most common form of CVD (red/green insensitivity) will perceive the three color swatches shown here, colored red, green and ochre, as being the same, or nearly the same, color.
:::

If you are able to choose which colors to use in your working palette, you may try to avoid color combinations that are likely to be problematic for users with CVD. This can be a benefit in limited cases, assuming you can rigorously test your design against the full array of color-perception conditions. Using such a palette, however, is not an alternative to the requirement that you must not rely on color to communicate meaning. Being able to _distinguish_ two colors from each other is not the same as being able to perceive which color is which. For example if using a light red and dark green combination means a user can distinguish the two colors by their different shades, it still does not guarantee all users will know which of the two colors is red and which is green.

### Indicating state

The examples in this section show how states indicated by color can be made accessible by adding icons, text, pattern, or shape.

:::figure
<img class="figure-img img-fluid" style="max-width: 12rem; background: white; padding: 1em" src="/static/img/guides/color-and-meaning/toggle-color-and-icons.svg" alt="Examples of toggles that use color (red or green) to indicate an on or off state but have added icons.">

-- The design for this toggle component uses red and green colors to indicate the on/off state. By incorporating icons or text, the state becomes accessible to sighted users who cannot distinguish red and green colors.
:::

Note that you may find that your toggle switch is accessible without icons as the left means "off" and right means "on" convention for switches is common enough to be understandable. User testing is always recommended and may show that the position of the circle is sufficient to communicate the state.

> [!NOTE]
> Relying on symbols and colors that are culturally associated with the concepts of positive or negative to communicate an on/off state may be problematic for more than just users with CVD; some cultures have a [different meaning associated with those same colors](https://www.researchgate.net/publication/256252646_Up_or_Down_How_Culture_and_Color_Affect_Judgments) or icons and so could assume the opposite meaning to what you intended.

Using only color to signal an error state, like the red color in the example form below, is similarly inaccessible. Add additional affordances, such as icons and text elements, to avoid excluding users who cannot perceive color.

A notification dot relying only on color to show state is another example of an inaccessible interface. Having different shapes for each state would give users another way to perceive the meaning of the notification.

:::figure
<img class="figure-img img-fluid" style="max-width:14rem; background: white; padding: 1em" src="/static/img/guides/color-and-meaning/color-notice-dots.svg" alt="Four examples of user notification dots illustrating the use of shapes like a red circle outline, a solid green circle, a solid gold triangle, and a black and white question icon.">

-- The shape of the notification dot helps to communicate the meaning.
:::

## Developer notes

### Accessible graphics

Scalable Vector Graphics (SVG) elements can be styled using patterned backgrounds instead of solid colors. For sighted users unable to distinguish colors, adding a pattern can help make it easier to identify which chart items relate to their corresponding swatches in the key.

:::div{.demo}
{{ include "_pages/pro/demos/color-chart/patterns.html" }}
:::

### Screen readers

Users of assistive technology such as text-to-speech (TTS) or a braille display will also miss out on color-based meaning since these devices do not typically communicate the style or color of text.

The example below shows an attempt to communicate the original and on-sale price of some merchandise. The original price is visually presented in red and with a strike-through style, while the on-sale price is emboldened.

:::figure
<p style="text-align: center"><span style="color:var(--color-error);text-decoration: line-through;">$199.99</span> <span style="font-weight:bold">$77.00</span>
</p>

-- The meaning of the text is conveyed by color and style, and so is inaccessible.
:::

However, people who use a screen reader may be unaware of the style or color of the displayed prices. Apple's VoiceOver screen reader, for example, will read this content with no indication of the strike-through style or red color of the pre-sale price.

:::figure
<p style="text-align: center">
"one hundred ninety-nine dollars and and ninety-nine cents, seventy-seven dollars."
</p>

-- When read out by a screen reader, the text color and style is no longer perceptible.
:::

You may wonder if ARIA (Accessible Rich Internet Applications) attributes, such as `aria-label` or `aria-describedby`, could be used to supply the missing information about the prices for screen reader users. In this case, no. For non-interactive web page elements, such as the `span` in our example, [those ARIA attributes are not supported](https://html5accessibility.com/stuff/2020/11/07/not-so-short-note-on-aria-label-usage-big-table-edition/).

It might be possible to add visually hidden "screen reader only" content to explain the two prices. However, this is generally a worse option than just adding visible text that will be helpful to everyone.

:::figure
<p style="text-align: center"><span style="color:var(--color-error)">was <span style="text-decoration: line-through;">$199.99</span></span> now <span style="font-weight:bold">$77.00</span></p>

-- The added text makes the meaning clear even without color or style.
:::

### Users may override color

People with certain neurological or visual conditions find it easier to read content with customized levels of contrast between background and foreground. Forced color mode was designed to enhance the readability of web page content by allowing users to override the contrast and color schemes on a web page.

Forced color mode may override all or some web page colors, adjust several color-related properties, and render flat-color backplates behind web page text. (In cases where text is overlaid on top of images, these color backplates help improve legibility.) These overrides may be implemented at the operating system level, using browser settings, or by browser [extensions](https://chrome.google.com/webstore/detail/high-contrast/djcfdncoelnlbldjfhinnjlhdjlikmph?hl=en).

If your content assumes a fixed color rendering, you will confuse these users by referring to parts of your web page by their color, for example, "Please double-check the items highlighted in red," or "As you can see in the blue tab…".

### High contrast mode

On the Windows operating system [Windows High Contrast Mode](https://support.microsoft.com/en-us/windows/change-color-contrast-in-windows-fedc744c-90ac-69df-aed5-c8a90125e696) (WHC) is convenient and oft-used[^1] way to override color. WHC mode is implemented at the operating system level and can force the display to be white-on-black only, black-on-white only, or some other custom combination set by the user.

The Mac operating system has similar modes that can be activated in the OS Settings under the Accessibility / Display tab. These settings allow the entire display to have its colors inverted, tinted, limited, or removed entirely.

Testing your web page in WHC mode is strongly recommended; some web page authors find it surprisingly unyielding in how it applies its high-contrast styles to elements.

> WHC mode also cares not for your ARIA roles, states, or properties. Screen readers will read a `<a href="#" role="button">` as a button, but to WHC mode, it remains a link and receives link colors.
>
> -- [_Use of Color_](https://www.w3.org/TR/WCAG21/#use-of-color) Web Content Accessibility Guidelines (WCAG) 2.1

> [!NOTE]
> Not every override is intended to achieve _higher_ contrast: some users will customize the presentation [to lower contrast](https://blog.tiia.rocks/web-apps-why-offering-a-low-contrast-mode-makes-you-more-accessible-not-less), or to use a specific color combination that benefits them.

### Working with forced colors

#### Allow SVG colors to be overridden

Forced color mode won't affect color values hardcoded within SVG markup. However, suppose you have a simple SVG icon that uses only a single color, and you want that to match the surrounding text color even in forced color mode. In that case, you can use the relative value `currentcolor` on your SVG's `fill` and `stroke` attributes. This allows the color of the SVG fill to match the color of the surrounding web page element, whatever that may be.

```html
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24">
  <path fill="currentcolor" d="m5.825 22l1.625-7.025L2 10.25l7.2-.625L12 3l2.8 6.625l7.2.625l-5.45 4.725L18.175 22L12 18.275L5.825 22Z"/>
</svg>
```

So if the surrounding text is rendered dark gray in the default mode, then `currentcolor` is dark-gray. But if in forced color mode, the text becomes white, your SVG icon will be rendered white to match.

:::div{.demo}
{{ include "_pages/pro/demos/color-svg/color-svg.html" }}
:::

#### Transparent is treated like any other color

One fact that catches developers out is that forced color mode treats a `transparent` "color" just as it would any other color. If you use transparent elements as invisible placeholders to position elements on the page, those previously transparent placeholders will suddenly become visible in forced color mode.

You can also use this effect to your advantage if you want a style to be transparent in the default mode but visible in high contrast mode.

An example is when styling an element's focus indicator. Using `box-shadow` for focus indication is common as it solves certain styling issues, but in WHC mode, `box-shadow` is removed from the presentation. If you've also removed the outline by setting `outline` or the `outline-style` to `none` you will end up with no visible focus indicator. Instead, when using `box-shadow` for focus indication, leave the outline in place, but set its color to transparent.

```css
:focus-visible {
  outline: var(--border-width) solid transparent;
  box-shadow: 0 0 8px 2px rgba(0, 0, 0, .8);
}
```

This means the `box-shadow` will be visible on focus in the default mode, while the `outline` is transparent. In WHC mode, the `box-shadow` won't be displayed, while the `outline`'s color will be overridden and thus visible.

#### Overriding forced colors

In rare cases, the color _is the information_, for example, if a web page needs to display the options available for a custom color. [Most browsers](https://developer.mozilla.org/en-US/docs/Web/CSS/forced-color-adjust#browser_compatibility) make the `forced-color-adjust: none` CSS rule available for these exceptions.

```css
@media (-ms-high-contrast: active), (forced-colors: active) {
  .preserve-color {
    -ms-high-contrast-adjust: none;
    forced-color-adjust: none;
  }
}
```

Now any element with the `preserve-color` class should not be affected by the forced colors on the rest of the page.

```html
<fieldset>
  <legend>Choose a color for your gift:</legend>
  <div>
    <input type="radio" id="zingberry" name="color" value="zingberry">
    <label for="zingberry">
      <span class="swatch swatch-zingberry preserve-color"></span>
      Zingberry Red
    </label>
  </div>
  <div>
    <input type="radio" id="lavalime" name="color" value="lavalime">
    <label for="lavalime">
        <span class="swatch swatch-lavalime preserve-color"></span>
        Lavalime Green
    </label>
  </div>
</fieldset>
```

It's worth remembering two caveats: `forced-color-adjust` does not have full browser support yet, and its purpose is only for the _exceptional_ case where color is intrinsic to the meaning of the content and would be confusing or useless without it.

### User preferences

Users may not go so far as to override colors completely, they may instead make their _preference_ known via [browser or system settings](https://caniuse.com/?search=prefers-contrast) and let the web page author handle the adjustments to accommodate. Such accommodations can be handled within Cascading Style Sheets (CSS) using the `prefers-contrast` media query. This allows you to author bespoke styles for any possible values: `no-preference`, `more`, `less`, `custom`, or the `prefers-color-scheme` query, with possible values of `light` or `dark`. The example below shows some possible custom styles that could be applied if the user has indicated they prefer more contrast.

```css
@media (prefers-contrast: more) {
  .more-contrast {
    background: #fff !important;
    border: 2px solid #000 !important;
    color: #000 !important;
  }
}
```

Now any element with a `more-contrast` class should be presented with a high-contrast black-on-white color scheme when the user has indicated that they prefer more contrast. Naturally, you can customize this however you wish.

## Testing notes

### Test summary

When evaluating color and meaning for accessibility, add these checks to your usual testing process:

1. Ensure that your core content is perceivable and understandable without color, for example, by using a filter to remove color (rendering in grayscale only) or to simulate common color perception conditions. Include checks using High Contrast Mode.
3. Ensure that graphs or controls where meaning is provided using color (e.g., where errors are only indicated by a change to red color) use alternative, non-color, means of communicating the same information.

[^1]: The 2018 WebAIM Survey of Users with Low Vision found that High Contrast Mode or settings were used by 30.6% of respondents, and Browser settings were used to change colors by 13.7% of the respondents.
[^2]: The [WCAG 2.1 Success Criterion 1.4.1 for Use of Color](https://www.w3.org/WAI/WCAG21/Understanding/use-of-color.html) (Level A) requires that color is not used as the only visual means of conveying information, indicating an action, prompting a response, or distinguishing a visual element.
