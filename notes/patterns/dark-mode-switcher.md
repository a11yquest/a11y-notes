---
title: Dark Mode Switcher
description: Dark, light, or something else? Let users choose which mode works best for them.
section: patterns
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
  published: "2024-08-15"
  changes:
    "2025-01-11": Added link to ACT (testing rules) page for this topic.
assets:
  css: [_pages/pro/demos/dark-light-mode/switcher.css]
  js: []
related:
  "Test Criteria": /pro/tests/dark-mode-switcher
---

## Introduction

Historically, onscreen content was presented in whatever colors worked for the display technology. For example, the Apple Macintosh 128K computer was monochrome with a palette of either black or white. Today, consumers can purchase Apple displays that boast the ability to render more than a billion different colors -- far more than the average human can distinguish. [^1] The number of possible combinations for foreground and background colors, even when we discard _most_ combinations as unreadable, is in the trillions.

We know users are affected by the color themes used in onscreen content. Modern operating systems recognize this fact and give users a setting to indicate their preference for either a dark or light mode. [^2] In this guide, we'll cover how to design and build your website to detect and respond to users' color theme needs and preferences.

## Designer notes

### Options

It's fair to say that there isn't a consensus on dark or light mode. When surveyed, mobile users were evenly split on whether or not they use dark mode. [^nng-research] Many users will say dark mode is better but only in low-light settings and when their eyes are tired, and some operating systems provide an option to automatically swap from light to dark mode, depending on the time of day.

People with a relatively common eye condition known as Astigmatism may see blurred text, experience eye strain from white-on-black themes, and are unlikely ever to want to use dark mode. [^astigmatism]

All this is to say that giving users an option is good for users and good for accessibility.

### Modes, modes, modes

Given the vast range of possible color palettes and users' equally vast range of needs and preferences for different themes in different contexts, you would be forgiven for feeling overwhelmed. In theory, you could provide support for many themes:

- **Light Mode:** The default mode for most operating systems displays a dark foreground on a light or white background. There is convincing evidence to show that text legibility for paragraph text is better in light mode for most people. [^scharff-ahumada] This research, however, does not consider readers with disabilities or who use a computer for relatively long periods.
- **Dark Mode:** A dark mode option is available on most operating systems with a light foreground on a dark or black background. It can benefit users with light-sensitive conditions, such as photophobia. Anecdotal evidence suggests that it can be less tiring for some people to look at for long periods but worse for users with an Astigmatism condition.
- **High Contrast:** Some operating systems also offer the option to "increase contrast," combined with either dark or light mode. High contrast can benefit users with low vision and color-perception impairments, including older adults, those with specific cognitive impairments, and people viewing their screens in bright glare.
- **Low Contrast:** Users with conditions such as photophobia or light sensitivity, and certain cognitive disabilities may find lower contrast themes more comfortable, especially in low light conditions.

### Mode controls

To illustrate the possible approaches to implementing dark and light themes, we surveyed several sites from a list of the most popular websites. [^popular-sites] The common practice can be categorized as either "match" or "modify."

- **Match:** Some websites do not offer an in-page control for users to choose their preferred color theme. Instead, the site will automatically adopt the dark or light mode based on the operating system's settings.
- **Modify:** Other websites provide an in-page control allowing users to select a dark or light theme manually. This setting may be presented with two or three options: "dark," "light," and sometimes a "system" option that reverts to matching the system settings.

:::figure
<picture>
  <source srcset="/static/img/guides/dark-light-mode/theme-picker.webp" type="image/webp">
  <img src="/static/img/guides/dark-light-mode/theme-picker.jpg" alt="A split-screen view of the Google search page settings for dark and light theme. On the left the button text is 'Dark Theme: On' and a moon-shaped icon. On the right, the button text is 'Dark Theme: Off` and a sun-shaped icon.">
</picture>

-- The Google search page provides a single button that can be toggled to set the Dark Theme to "On" or "Off." There is no setting to match the operating system theme.
:::

:::figure
<picture>
  <source srcset="/static/img/guides/dark-light-mode/wikipedia-dark-light.webp" type="image/webp">
  <img src="/static/img/guides/dark-light-mode/wikipedia-light.jpg" alt="A split-screen view of a Wikipedia web page showing a dark theme on the left and a light theme on the right. A drop-down menu is open and has radio buttons for Color labeled: 'Automatic,' 'Light,' and 'Dark.'">
</picture>

-- The Wikipedia website provides three color theme options: "Dark," "Light," or "Automatic." When set to Automatic, the web page will match the operating system's theme.
:::

Many websites, like BBC.co.uk, ignore the operating system settings and provide no in-page control to set the color theme. However, these sites may still have their color theme overridden using a browser extension.

:::figure
<picture>
  <source srcset="/static/img/guides/dark-light-mode/bbc-weather-page-dark-light.webp" type="image/webp">
  <img src="/static/img/guides/dark-light-mode/bbc-weather-page-dark-light.jpg" alt="A split-screen view of the BBC Weather web page. On the left, the content uses dark grey text on a white background. On the right, the text is orange-yellow with a medium blue background.">
</picture>

-- Websites that do not provide dark and light modes may still have their color themes modified using tools like the Chrome "Color Changer" browser extension. In this case, the extension applied a yellow and blue theme to the BBC Weather website.
:::

> [!TIP]
> The label for a theme switcher control should not include the current state of that control; the label should not change while the state will. For example, a button should not be named "Dark" and change to "Light" when clicked. When a control's name changes, it can confuse some users with neurological or cognitive issues, especially if they rely on assistive technology. Use a fixed label such as "Mode" and show the current state (either light or dark) separately near the label, not in the label itself. 

### Design considerations

Adding a theme selector to your website is only the tip of a dark/light iceberg. The real work is in creating an entirely new color palette. Simply inverting all the colors in a light mode palette is usually a bad idea; this can result in pages that are hard to read, either because the resulting text-to-background contrast is too low or, in some cases, too high.

Developing an entirely new dark-themed palette is likely required. This allows the designer to consider the overall aesthetic and accessibility of each color used. Of course, having multiple palettes increases your project's required design, development, and testing effort.

### You probably don't need dark and light modes

Most websites are not _required_ to provide dark and light modes. The Web Content Accessibility Guidelines (WCAG), for example, do not have light and dark mode criteria for websites that aim to meet their AA level of compliance, the level most websites should aim for. Only websites that aim to meet the enhanced AAA level of compliance need to be concerned with allowing users to customize the color theme of their web pages. [^wcag-visual-customization]

:icon[flag] For more details about WCAG, see our [What is WCAG?](/pro/guides/principles/wcag) guide.

Even sites that aim to meet WCAG's enhanced AAA compliance level may not need to do anything other than avoid interfering with browser settings and extensions that allow the user to override the webpage colors. [^wcag-override]

> [!TIP]
> You might wonder if having a "low contrast" theme on your website would make it non-compliant with the WCAG criteria regarding sufficient contrast. The answer is no; it is perfectly in compliance (and is even encouraged by WCAG) as long as the _default theme_ has sufficient contrast and there is an obvious way for users to switch between the low and default contrast modes. [^wcag-lowcontrast]

### One label, three states

While we think of a website's dark/light mode as having two states, either dark or light, there are, in fact, three states.

- **Light mode:** This state is typically the default, with a light background and dark foreground. If the user has selected this, the page should always be displayed in light mode, regardless of the system settings.
- **Dark mode:** This state presents a dark background and light foreground. If the user has selected this, the page should always be displayed in dark mode, regardless of the system settings.
- **System:** This state means the webpage will adopt whatever state the operating system (OS) uses. This third state is important for users with their OS configured to automatically switch from light to dark mode based on the time of day, for example.

Since we are presenting a three-state (at least) option, it's not ideal to use binary controls like a single checkbox or a button with an `aria-pressed` attribute that can only be `on` or `off`. Screen reader users, for example, will best understand controls that naturally handle multiple options, such as an HTML `<select>` element or a radio-button group.

### Accessibility experience

#### Keyboard navigation

The working demonstration we propose will use a standard HTML `<select>` element so it is already fully keyboard accessible out of the box. Keyboard navigators can use the usual keys, such as the <kbd>tab</kbd> key to move focus to the element and can press the <kbd>space</kbd> bar to open it, the arrow keys to move the selected option, and the <kbd>enter</kbd> key to select it.

#### Screen readers

We use icon-like symbols to illustrate the current state: a sun represents our light theme, and a moon represents our dark theme. Blind users won't see the icon, and because we consider it visual decoration, it is hidden from screen readers using the `aria-hidden` attribute.

#### Voice control

Because we use a standard HTML `<select>` element, voice control users can say the "click" command to click the options menu. Notice that we keep the label "Theme" visible and distinct from the state, either "light," "dark," or "auto." Interactive controls with missing, hidden, or ambiguous labels are a common barrier for users of voice control and other assistive technology.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for a theme switcher control has defined the following:

- What are the possible different themes, including the theme name and every color variation for each theme?
- What shall the default theme be if the user has made no selection?
- How can users return to the default theme?

## Developer notes

There are ways to automatically set your web page color theme based only on the OS settings. Following this approach would mean you don't need to give users in-page control to set this explicitly. We don't recommend this approach because it requires the user to know how to locate and modify this OS setting, something most people aren't familiar with. It also assumes the user will never want to override their system settings to force a dark or light mode on _your_ specific website.

For these reasons, if you provide a customizable color theme, you should give users an in-page control to switch amongst them and revert to following whatever the OS setting is.

### A working example

The demonstration for this guide is nearly a clone of the theme switcher used on this website (which can be found at the bottom of every page).

:::div{.demo .demo-colortheme .needs-js}
{{ include "_pages/pro/demos/dark-light-mode/switcher.html" }}
<footer><a class="demo-link" href="/pro/demos/dark-light-mode/switcher">Open demo page with source code</a></footer>
:::

### HTML

Color themes like dark, light, and system are common options, but you may also want to provide low-contrast modes or other options. This implies that a binary control won't be enough. There are a few multi-state UI options, but the obvious one (to us) is a `<select>` element; it's compact, can handle any number of options, and is accessible out of the box.

#### Using native elements

The most reliable way to support assistive technology is to stick to native HTML elements. You get an awful lot with just a few HTML tags:

```html
<label for="theme-options">Theme</label>
<select id="theme-options">
  <option value="light">Light</option>
  <option value="dark">Dark</option>
  <option value="auto">Auto</option>
</select>
```
All assistive technologies understand the `<select>` element. When encountering this element, a screen reader will announce three critical pieces of information: the label associated with the element, that it is a "combo box" or "drop-down menu," and the currently selected option.

Native elements are already fully keyboard accessible, too. For example, a keyboard user will already be familiar with these steps:

1. **Navigate:** Use the <kbd>tab</kbd> key to move keyboard focus to the `<select>` element (it is a natively focusable element).
2. **Open:** Press the <kbd>space</kbd> bar to open the drop-down menu.
3. **Navigate options:** Use the <kbd>up</kbd> and <kbd>down</kbd> arrow keys to move the selection cursor through the available options.
4. **Select:** Press the <kbd>space</kbd> bar or <kbd>enter</kbd> key to choose the currently highlighted option.
5. **Close:** Or press the <kbd>escape</kbd> key to close the drop-down menu without choosing.

Finally, native elements are already optimized for cross-device rendering, including mobile and kiosk devices. 

### Style

Historically, the native `<select>` element has had a reputation for being hard to style. Today, this is only partly true. The button-like control that `<select>` elements present can be styled in various ways after applying the `appearance: none` CSS rule to remove any system-based style. The options list that pops up when the select "button" is pressed, on the other hand, should be considered _owned_ of the operating system (OS). A native mobile phone user interface may present select options as a scrolling pane at the bottom of the screen, while a desktop may show a smaller pop-up over the web page content.

It's a good idea to use the CSS declaration `color-scheme: dark` or `color-scheme: light` to indicate to the OS that the options menu should have a dark or light appearance. Beyond that, the most accessible presentation of interactive elements is one that is optimized by the OS and which is recognizable by the user based on their experience using similar elements on their own device.

### Scripted functionality

Our theme switcher requires JavaScript to run. This is acceptable since the effect it produces also requires JsvaScript.

When the user does not have JavaScript available, hiding interactive controls that require it is a good idea. According to that approach, the theme switcher would be considered an enhancement, added to the web page when it is known that the user's browser can meet the feature's requirements.

In the example below the component starts with a `hidden` attribute. After the necessary JavaScript runs, the `hidden` attribute is removed. This prevents unusable or broken interactive components from littering the interface.

```html
<div class="theme-switcher" hidden>
  <label for="theme-options">Theme</label>
  <select id="theme-options">
    ...
  </select>
</div>
```

```js
document
  .querySelectorAll('.theme-switcher')
  .forEach((el) => {
    // initialize the theme switcher here
    el.removeAttribute('hidden'); // <= ok to show
  });
```

## Testing notes

There are helpful tools for testing the behavior of dark and light modes under different OS settings. Under the DevTools appearance panel, one especially handy tool is built into the Chrome web browser.

:::figure
<picture>
  <source srcset="/static/img/guides/dark-light-mode/devtools-emulate.webp" type="image/webp">
  <img src="/static/img/guides/dark-light-mode/devtools-emulate.jpg" alt="The Chrome DevTools interface shows a list of options for emulating different CSS media features, such as prefers-color-scheme, prefers-reduced-motion, and print media type.">
</picture>

-- Testers can use [Chrome DevTools](https://developer.chrome.com/docs/devtools/rendering/emulate-css?hl=en#emulate_css_media_feature_prefers-color-scheme) to quickly emulate a range of OS settings and user conditions. This image shows the option to emulate the `prefers-color-scheme` system preference.
:::

You can find similar controls in other browsers.

- **Firefox DevTools:** In the toolbar of the Rules tab, look for the sun icon to apply the light preference emulation and the moon icon ("toggle color scheme simulation for the page") to apply the dark preference.
- **Edge and Chrome DevTools:** In the Styles pane, look for the **paintbrush** icon ("toggle common rendering emulations" ) to open the standard rendering emulations menu and choose one of the `prefers-color-scheme` options.
- **Safari:** In the DevTools toolbar, look for the **nested half-circles** icon ("override user preferences") to open a drop-down menu. Under the "Appearance" heading, you can modify the color scheme.

### Test summary

When evaluating a theme switcher for accessibility, add these checks to your usual testing process:

- **Color Contrast:** Ensure sufficient contrast between text and background colors in the default theme. Tools like the [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) can measure contrast levels against WCAG criteria; for an AA level of compliance, aim for a minimum contrast ratio of 4.5:1 for normal text and 3:1 for large text. For optional "low contrast" themes, these ratios can be relaxed but must still be applied to the default theme.
- **Color Independence:** Check that no information is communicated by color alone. The design and content should use alternative indicators like text, icons, or patterns to distinguish content rather than just color.
- **Input Controls:** Interactive and form elements, such as text input fields, buttons, and scroll bars, must be visible and accessible in dark and light modes. Similarly, check that focus states and focus indicators have adequate contrast in every theme.
- **Elements to Double Check:** Be sure to check the various edge cases that can become a problem when switching color themes: hover and focus effects on elements like hyperlinks, form inputs, and labels; icons and graphical elements with informational content, like SVGs may also be hard to see if not implemented correctly; and error and success states. All must be distinguishable and usable in every theme.

[^1]: The estimate of how many colors the typical human can distinguish is widely cited by organizations such as the [American Academy of Ophthalmology](https://www.aao.org/eye-health/tips-prevention/how-humans-see-in-color).
[^2]: For example, [Apple provides documentation](https://support.apple.com/en-gb/guide/mac-help/mchl52e1c2d2/mac) on how to adjust the system appearance to either dark, light, or auto.
[^nng-research]: According to _Nielsen Norman Group_, when [asked what mode they generally have their mobile device in](https://www.nngroup.com/articles/dark-mode-users-issues/), roughly 1/3 said dark mode, 1/3 said light mode, and 1/3 said a combination of both.
[^scharff-ahumada]: See [_Why is light text harder to read than dark text?_](https://jov.arvojournals.org/article.aspx?articleid=2132608), Lauren V. Scharff and Albert J. Ahumada, Journal of Vision September 2005, Vol.5, 812.
[^popular-sites]: As defined by the Wikipedia page entitled "[List of most-visited websites](https://en.wikipedia.org/wiki/List_of_most-visited_websites)," that comes with the disclaimer, "data is compiled from Similarweb and Semrush as of July 2024."
[^wcag-visual-customization]: The [WCAG Success Criterion 1.4.8: Visual Presentation, Level AAA](https://www.w3.org/WAI/WCAG21/Understanding/visual-presentation.html) recommends allowing users to select foreground and background colors of blocks of text but does not explicitly mention dark and light modes.
[^wcag-override]: [WCAG Technique G156](https://www.w3.org/WAI/WCAG22/Techniques/general/G156.html) describes a user who can "change the foreground and background colors in the browser settings so they are different than those specified in the content." This could be satisfied by avoiding things like running JavaScript to force the color of web page content, overriding a user's preference.
[^wcag-lowcontrast]: See [Contrast (Minimum), Understanding SC 1.4.3](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html) which points out that, "Some people with cognitive disabilities require color combinations or hues that have low contrast, and therefore we allow and encourage authors to provide mechanisms to adjust the foreground and background colors of the content. Some of the combinations that could be chosen may have contrast levels that will be lower than those found in the Success Criteria. This is not a violation of this Success Criteria provided there is a mechanism that will return to the default values set out in the Success Criteria."
[^astigmatism]: According to a systematic literature review published in [Optometry and Vision Science in 2023](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10045990/), the prevalence of astigmatism tends to increase with age. One study found that the rate of astigmatism increased from 14.3% in those under 15 years old to 67.2% in those over 65 years old.