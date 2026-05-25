---
title:  Display Modes and Preferences
description: "Dark mode, light mode, high contrast, and forced colors: we'll show you how to design and build robust web pages that adapt to different display settings."
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [ian]
  published: "2023-06-21"
  changes:
    "2024-08-14": Added examples of condition affected by color and contrast themes, e.g. Astigmatism.
    "2024-02-22": Based on reviewer feedback, added text descriptions to contrast demonstration; removed examples of dynamic images due to browser incompatibles.
assets:
  css: [ "_pages/pro/demos/display-mode/colormode-icon.css", "_pages/pro/demos/display-mode/themed-image.css" ]
---

## Introduction

For people with certain visual, cognitive, or neurological conditions, the right color combinations and contrast levels can make all the difference in how they read and experience on-screen content. These users are more likely to override and adjust the color and display modes in their web browser or operating system. For our part, we must ensure our web pages respond, enabling alternative presentations.

## Designer notes

Specific color and contrast choices can create barriers for users depending on their condition.

- **Astigmatism:** People with this condition can experience increased eye strain from high-contrast themes, particularly white text on a black background.
- **Color perception conditions:** Different color combinations can significantly impact the ability of people with sensitivities or impairments related to color perception. Specific combinations of colors and contrasts, for example, can affect their ability to process visual information quickly and comfortably.
- **Eye conditions:** People with cataracts, Glaucoma, or Age-Related Macular Degeneration (AMD) can experience obscured, cloudy, or blurred vision. Higher contrast can make content more legible for people with these visual impairments.
- **Neurological conditions:** Light Sensitivity Conditions, Visual Processing Disorders, and Dyslexia are conditions whose symptoms can be alleviated or exacerbated depending on color and contrast themes.

With so many possible barriers, it's essential to design webpages that are responsive to users' display preferences and needs and still offer a designed experience for everyone.

### Color and display modes

Color and display modes may override all or some web page themes with the user's preferred colors and adjust several color-related properties. For example, some high-contrast modes will render fixed-color backplates behind the text, hide background images and colors, and change. In cases where text is overlaid on top of images, these text backplates help improve text legibility.

Examples of these modes include:

- Forced color mode
- High contrast mode
- Inverted color mode
- Color filter mode
- Reading mode
- Night mode

These override modes may be implemented at the operating system level or via browser settings or extensions. Below is an example of how the operating system presents a web page when set to display in inverted color mode.

:::figure
<picture>
<source srcset="/static/img/guides/display-modes/color-mode-forced.webp" type="image/webp" />
<source srcset="/static/img/guides/display-modes/color-mode-forced.jpg" type="image/jpeg" />
<img class="w-auto p-1" src="/static/img/guides/display-modes/color-mode-forced.jpg" alt="Focus colors from a web page. The default is black text on a white background, the inverted colors are white text on a black background, in the inverted mode orange instead of blue is used as the focus outline color." />
</picture>

-- This split screen view shows the U.S. Health and Human Services web page displayed with the site's default colors on the left and the same page with inverted colors mode applied on the right.
:::

### High contrast mode

On the Windows operating system [Windows High Contrast Mode](https://support.microsoft.com/en-us/windows/change-color-contrast-in-windows-fedc744c-90ac-69df-aed5-c8a90125e696) (WHCM) [^2] is a commonly used example of this type of a forced color mode and is implemented at the operating system level.

WHCM dramatically alters the appearance of the user interface. It can be used to force a high-contrast color scheme, such as black and white or yellow, for example. Window borders, title bars, links, and selected items are emboldened and highlighted to be more visible.

### Display preferences

In most cases, there is little a web page designer can (or should) do to accommodate forced color modes; the whole point of a user _override_ after all, is that it takes the decision away from the web page designer. However, there is a class of color adaptations that you should consider and plan for: **user display preferences**.

In the case of user display preferences, you may have information about the user's preferences made known via browser or system settings. It is left to the designer to decide how to adjust their design to suit those preferences.

Below are the most commonly supported user display preferences available to web page builders:

- **Prefers color scheme dark:** The user prefers a dark background with light text and graphics. This improves readability for some users with disabilities [^1] and benefits all users reading at night. 
- **Prefers color scheme light:** The user prefers a light background with dark text and graphics. This is a traditional color scheme that mimics ink on paper.
- **Prefers more contrast:** The user may have visual impairments requiring higher contrast. It also benefits any user reading outdoors in a bright glare.
- **Prefers less contrast:** The user may be sensitive to bright lights or have certain visual conditions and can benefit from lower contrast settings when viewing a web page. It also helps any user who may have visual strain.
- **Prefers reduced motion:** The user may have motion sensitivity or vestibular disorders exacerbated by movement and animation on a web page. It also benefits users with attention disorders or easily distracted by animations and motion effects.

You should consider how your design could adjust to each of these preferences. For example, if a particular interaction has a sliding or scrolling effect, how should it be presented for users who prefer reduced motion? How should color themes with standard contrast be adjusted to maximize contrast for users who prefer that?

### Examples

Below are examples of light and dark themes that show the measured contrast levels between background and foreground. To be accessible, regular reading text must have a contrast of at least 4.5, although 7 is better. For higher-contrast presentations, aim for a contrast of 10 or higher.

:::div{.demo}
  <div class="pt-3 pb-3 border-bottom">
    <strong>Light Theme<small> (contrast ~7)</small></strong><br>
    Dark gold colored text on a light blue-gray background:
    <div style="background-color:#f6f8f8;color:#6a5100;padding:1em;">
      <span style="font-size:small">An example of small sample text.</span><br>
      <span style="font-size:larger">An example of larger sample text.</span>
    </div>
  </div>
  <div class="pt-3 pb-3 border-bottom">
    <strong>Dark Theme<small> (contrast ~7)</small></strong><br>
    Light straw colored text on a dark slate gray background:
    <div style="background-color:#364e59;color:#f5ecb8;padding:1em;">
      <span style="font-size:small">An example of small sample text.</span><br>
      <span style="font-size:larger">An example of larger sample text.</span>
    </div>
  </div>
  <div class="pt-3 pb-3 border-bottom">
    <strong>Light High Contrast Theme<small>  (contrast ~10)</small></strong><br>
    Dark brown colored text on a pale off-white background:
    <div style="background-color:#fbfbfb;color:#5d3602;padding:1em;">
      <span style="font-size:small">An example of small sample text.</span><br>
      <span style="font-size:larger">An example of larger sample text.</span>
    </div>
  </div>
  <div class="pt-3 pb-3">
    <strong>Dark High Contrast Theme<small>  (contrast ~10)</small></strong><br>
    Pale off-white colored text on a dark slate gray background:
    <div style="background-color:#263d47;color:#fffced;padding:1em;">
      <span style="font-size:small">An example of small sample text.</span><br>
      <span style="font-size:larger">An example of larger sample text.</span>
    </div>
  </div>
:::

### Color-responsive icons

Designs must take into account graphical elements too, and how they need to adapt to different design themes. The example below demonstrates three different icons implemented to automatically adjust to a light or dark color theme according to the user's preferences.

:::div{.demo}
{{ include "_pages/pro/demos/display-mode/colormode-icon.html" }}
<footer><a class="demo-link" href="/pro/demos/display-mode/colormode-icon">Open demo page with source code</a></footer>
:::

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for display modes and preferences have defined:

- All color values for each of the designed color themes: light and dark.
- Note display variations for any icons or graphics in each color theme.
- All color values for each of the designed contrast variations: more contrast and less contrast.
- Note designed contrast for any icons or graphics in each contrast preference.
- Specifications for each designed animation preference: reduced and no-preference motion.
- Note any elements or components which should be exempted from display mode changes.


## Developer notes

### HTML structure

#### Meta tag

Web browsers come with some built-in styles; you may recognize the black Times New Roman on a white background look of an unstyled web page. These defaults are typically reversed when users have enabled the dark preference in their system settings. Modern web browsers will also use default dark or light colors for OS-rendered components like radio buttons, form fields, and scroll bars (which we like to call "page furniture" components).

Using the `color-scheme` HTML meta-tag you can control which of the dark or light default color schemes you want the browser to apply. For example, if you know your page will only ever use a light theme you've authored, you can tell the web browser 

The following HTML meta-tag, in the `<head>` of your web page document lets the browser know _not_ to update any browser-native UI elements to darkened colors, even if the user sets their `prefers-color-scheme` setting to `dark`. Adding this limitation is not ideal for accessibility so we aren't recommending it, merely explaining the effect with an example.

```html
<!-- not recommended -->
<meta name="color-scheme" content="only light">
```

Using a `color-scheme` of `dark` tells the browser that it should prefer the in-built dark color scheme. This affects the styling of any browser-native UI elements, such as form controls, as well as any content rendered with the browser's default styles, within any affected element.

On the other hand, if do you wish any browser-native UI elements to automatically adapt to the user's `prefers-color-scheme` setting, you would set the `color-scheme` value  to `light dark`, meaning the browser should apply either a light or dark, depending on the user's setting.

### Style

#### Dynamic color themes

Suppose you've developed alternative themes for your website. In that case, you can organize the CSS so that all your default styles are in one file, and any dark-theme-specific styles are in a separate file conditionally rendered whenever the user has dark mode enabled in their system settings.

Note that the browser will always load both files, regardless of which color theme is in effect. The example below will behave as if the entire contents of the `dark-theme.css` file were wrapped in the `(prefers-color-scheme: dark)` media feature query.

```html
<link rel="stylesheet" href="default-theme.css">
<link rel="stylesheet" href="dark-theme.css" media="(prefers-color-scheme: dark)">
```

Alternatively, combine your themes within the same CSS file. Here we use CSS variables to help organize the different sets of style values.

```css
/* default theme, light */
:root {
  --color-background: lightyellow;
  --color-foreground: darkslategrey;
}

@media (prefers-color-scheme: dark) {
  /* dark theme overrides */
  :root {
    --color-background: darkslategrey;
    --color-foreground: lightyellow;
  }
}

body {
  background-color: var(--color-background);
  color: var(--color-foreground);
}
```

This could apply to user preference for higher contrast too.

```css
:root {
  --color-border: lightgrey;
}

@media (prefers-contrast: more) {
  :root {
    --color-border: black;
  }
}
```

And here, using SASS this time, we show how to combine a light theme with a higher contrast theme.

```css
@mixin lightTheme() {
  --color-background: lightyellow;
  --color-foreground: darkslategrey;
}

@mixin lightHighContrastTheme() {
  @include lightTheme;
  --color-background: white;
}

@media (prefers-color-scheme: light) and (prefers-contrast: more) {
  :root {
    @include lightHighContrastTheme;
  }
}
```

#### Dynamic images

You can load and display images based on media queries too. The technique shown below will only download and display one of the available images, depending on the `prefers-color-scheme` media query. 

:::figure
<div class="p-4 text-align-center">
<picture>
  <source
    srcset="/static/img/guides/display-modes/logo--dark.svg"
    media="(prefers-color-scheme:dark)"  
  />
  <img
    class="w-75 my-4"
    src="/static/img/guides/display-modes/logo--light.svg"
    alt="Example rainbow-colored logo with medium-tinted letters on a white background."
  />
</picture>
</div>

-- The example image has two variations, one for a light color theme (default), and another for a dark color theme. The one that is loaded and displayed will depend on whether your system settings have the 'dark' or 'light' option enabled.
:::

```html
<picture>
  <source
    srcset="/static/img/guides/display-modes/logo--dark.svg"
    media="(prefers-color-scheme: dark)"  
  >
  <img
    src="/static/img/guides/display-modes/logo--light.svg"
    alt="Example rainbow-colored logo.">
</picture>
```

If you are relying on user preference classes such as `.p-color-theme-dark`, you can acheive the same effect using a CSS-based technique: 

:::div{.demo}
{{ include "_pages/pro/demos/display-mode/themed-image.html" }}
<footer><a class="demo-link" href="/pro/demos/display-mode/themed-image">Open demo page with source code</a></footer>
:::

#### Exempting elements from forced colors

In rare cases, the color _is the information_, for example, if a component needs to display the options available for a custom color. [Recent browsers](https://developer.mozilla.org/en-US/docs/Web/CSS/forced-color-adjust) make the `forced-color-adjust: none` CSS rule available for these exceptions so that the web page author can override the forced colors for specific elements.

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
  <legend>Choose a color for your free gift:</legend>
  <div>
    <input type="radio" id="cranberry" name="color" value="cranberry">
    <label for="cranberry">
      <span class="swatch swatch-red preserve-color"></span>
      Cranberry red
    </label>
  </div>
  <div>
    <input type="radio" id="kiwi" name="color" value="kiwi">
    <label for="kiwi">
        <span class="swatch swatch-green preserve-color"></span>
        Kiwi green
    </label>
  </div>
</fieldset>
```

Keep in mind that `forced-color-adjust` does not yet have full browser support and its purpose is only for _exceptional_ cases. Limit its use only to instances where color is intrinsic to the meaning of the content.

### Function and behavior

#### Generating preference-based classes

Although we've shown the `prefers-color-scheme` media query being used directly in our CSS examples, this isn't the most flexible way to manage theme switching. A better approach is to set a global CSS class based on those media queries. Using that approach, you can control those classes independently of the user's system settings, for example, when providing an in-page "dark mode" switch.

JavaScript can be used to automatically add user preference classes (we've followed a `p-` prefix convention) to the HTML document element and add event listeners to automatically update these values if the user should change them after the page loads.

```js (_pages/pro/demos/display-mode/colormode-detect.js)
```

This means you can apply theme changes using these CSS class names instead of CSS media queries directly:

```css
:root {
  --color-background: lightyellow;
  --color-foreground: darkslategrey;
}

.p-contrast-more {
  --color-foreground: black;
}

.p-color-theme-dark {
  --color-background: darkslategrey;
  --color-foreground: lightyellow;
}

.p-color-theme-dark.p-contrast-more {
  --color-foreground: white;
}

:root {
  background-color: var(--color-background);
  color: var(--color-foreground);
}
```

## Testing notes

### Test summary

When evaluating a web page for accessibility under different display modes and preferences, add these checks to your usual testing process:

- Enable any forced color modes available in the operating system, for example Windows High Contrast Mode, to test that all content meaning is perceivable, and all interative features are still operable.
- Modify any user display preferences in the operating system, for example Dark Mode and More Contrast to test that all content meaning is perceivable, and all interactive features are still operable.
- Check that all color contrast checks still pass under each of the tested user display preferences: a minimum of 4.5 should be measured for all ordinary reading text (even for a Low Contrast theme). A contrast of at least 10 should be measured for High Contrast themes. 

[^1]: The [Survey of Users with Low Vision #2](https://webaim.org/blog/low-vision-survey2-results/) found that 71.2% of users that adjust page contrast prefer light text on a dark background.
[^2]: Available as [Contrast themes](https://support.microsoft.com/en-us/windows/change-color-contrast-in-windows-fedc744c-90ac-69df-aed5-c8a90125e696#WindowsVersion=Windows_11) in Windows 11.