---
title: Icons
description: We show you how to design and build web icons that are informative and accessible, including screen reader users.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [ian]
  published: "2023-09-03"
  changes:
    "2024-02-24": Based on reviewer feedback, added information about using <code>aria</code> attributes to give a text equivalent for SVG graphics.
assets:
  css: ["_pages/pro/demos/icons/inline-svg.css", "_pages/pro/demos/icons/spinner-icon.css"]
  js: ["_pages/pro/demos/icons/spinner-icon.js"]
---

## Introduction

Icons are an effective tool to emphasize and clarify your content. If used judiciously, they can improve usability and accessibility for those with reading difficulties, visual impairments, neuro-cognitive differences, or who may not be adept with the language. However, these benefits must be delivered in such a way as to avoid creating barriers for blind users and others who rely upon screen reader (or braille display) devices.

## Designer notes

Using icons that are easy to see and recognize can make callout content easier to find for users with limited sight. It can increase the interactive area of buttons and other controls, benefiting users with fine motor control issues.

Following conventions will help users recognize the intended meaning of a graphic. For example, a magnifying glass graphic is commonly understood to represent a search feature. But be aware that icon meaning can be highly contextual: in a photo gallery, a magnifying glass might mean the magnification of an image. A heart, a star, and a bookmark icon may all be interpreted as a way to save to favorites.

Users with cognitive or neurological conditions, or cultural differences, may find icons confusing. Avoid using icons that are complex, unconventional, or overly abstract.

:::figure
<img style="background-color:white" class="figure-img img-fluid m-2 invert-when-dark" src="/static/img/guides/icons/example-icons.svg" alt="Three symbols: a circular shape with an opening at the bottom and downward arrow, a thermometer shape next to lines and semi-circles, and a double triangle.">

-- Three examples of standardized icons that may be confusing to you if there were no accompanying text to explain what each graphical symbol represents (from left to right): "Drain point for pressurized vessel," "Engine emissions system temperature," and "Hazard warning."
:::

### Provide text equivalents

Icons are graphical, so their meaning can't be perceived by blind or visually impaired users who rely upon assistive technology like text-to-speech or braille displays unless equivalent text is also provided.

The simplest, best supported, and most accessible technique for providing equivalent text to an icon is to treat the icon as if it were purely decorative and use visible text to supply meaning. The visible text will naturally be supported by every user-agent, consistently available to every screen reader and sighted user. In particular, this has the benefit of increasing understandability for sighted users who may need help to recognize the meaning of an icon: users with cognitive, neurodivergent, or socio-cultural differences, for example.

:icon[flag] Text can be perceived by users visually when displayed on a screen, audibly via a text-to-speech (TTS) device, or tactually using a refreshable Braille display.

In some cases, the text equivalent for an icon can be visually hidden but still available to users of assistive technology. This might make sense if the icon's meaning is very well-known and appears with sufficient supporting context. An icon of a magnifying glass next to a text input field at the top of a web page will likely be understood to mean "search."

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for icons has defined:

- Each interactive element must have a unique, accessible label, either as alternative text encoded in the icon, as visible text, visually hidden text, or by using an attribute like `aria-label`. The specification should define the label text for each icon used.
- Sizing for icons should be relative, do not use a fixed unit such as `px`; the `em` or `rem` units are a more accessible choice because they will scale with the rest of the web page for users who need to override the base text size in their web browser. The specification should define these relative sizes.
- Icon colors should have sufficient contrast and ideally respond to user preferences for dark or light color schemes. The specification should define each of these colors.
- Animated icons must have a static alternative for users who have set a preference for reduced motion.


## Developer notes

### HTML structure

#### Use the Scalable Vector Graphics (SVG) format

The options for which format to use when including icons come down to either an icon font or SVG graphics. Other possibilities, like using rasterized images, are always a worse option since they are less flexible and do not scale without looking pixelated. For users who may already have impaired vision or who use a screen magnifier to zoom into web content, blurry, pixelated edges on icons can be especially problematic.

Both SVGs and icon fonts allow for sharp scaling, but there are more downsides to using icon fonts.

Icon fonts will disappear in cases where users override the font families specified in a web page using the web browser or operating system settings. And, since icon fonts are _fonts_, browsers will apply the same anti-aliasing and font-smoothing algorithm to them as to any other text.

And depending on how you include the SVG, the options for color, animation, and positioning are also much greater with SVGs than with icon fonts.

#### Inline SVGs

Web browsers have excellent support for inline SVG, where the source of the SVG is embedded directly into the HTML.

A simple inline `<svg>` element [^4] is all that is required.

For icons, it's reasonable to add an ARIA `role="img"` attribute, which, although not strictly necessary, improves compatibility with some web browsers and assistive technology by giving the SVG document the same semantic role as a simple image.

The `focusable="false"` attribute is useful to prevent some browsers [^5] from allowing the SVG's root element to receive focus unnecessarily.

```html
<a href="#" style="display: inline-block; width: 4rem; height: 4rem;">
  <svg
    role="img"
    focusable="false"
    width="4rem"
    height="100%"
    viewBox="0 0 24 24"
    class="icon"
  >
    <title>Home</title>
    <path
      fill="currentcolor"
      d="M21 20a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V9.489a1 1 0 0 1 .386-.79l8-6.222a1 1 0 0 1 1.228 0l8 6.222a1 1 0 0 1 .386.79v10.51Z"
    />
  </svg>
</a>
```

:::div{.demo}
  <a href="#" style="display: inline-block; width: 4rem; height: 4rem;">
    <svg
      role="img"
      focusable="false"
      viewBox="0 0 24 24"
      class="icon"
    >
      <title>Home</title>
      <path
        fill="currentcolor"
        d="M21 20a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V9.489a1 1 0 0 1 .386-.79l8-6.222a1 1 0 0 1 1.228 0l8 6.222a1 1 0 0 1 .386.79v10.51Z"
      />
    </svg>
  </a>
:::

#### SVG displayed using an `<img>` element

Browsers have good support for using SVG graphics as `src` documents for our old friend, the `<img>` element. [^1]

```html (_pages/pro/demos/icons/img-svg.html)
```

:::div{.demo}
{{ include "_pages/pro/demos/icons/img-svg.html" }}
:::

Notice that the image element has an empty `alt` attribute in the demo. This is because we are treating the icon as purely decorative since the adjacent text already provides the content and meaning of the link.

Note that when including an SVG using an `<img>` element, the paths and shapes within the SVG cannot be styled to match the surrounding text utilizing the CSS `currentcolor` property. [^7] If you want to have the flexibility to use CSS to match the color of an icon to its surrounding text, use the `<svg>` element: either as a link or inline.

#### SVG as a link

An SVG sprite is a single `<svg>` element containing multiple icon symbols. This document can be saved to a separate file and used as the `src` to an image. This allows you to load and cache all of the icons in a single HTTP request, which can improve the overall performance of your website.

This demo shows how to display individual icons from a single SVG sprite file (at `/static/img/icons/social.svg`).

```html (_pages/pro/demos/icons/linked-svg.html)
```

:::div{.demo}
  {{ include "_pages/pro/demos/icons/linked-svg.html" }}
:::

#### Icon labels

The range of techniques for supplying text labels for an SVG icon includes using one of several ARIA attributes and combining SVG `title` and `desc` elements. However, none of these has perfect support in every combination of devices, web browsers, and assistive technology. If you must describe an SVG, a combination of `role="img"` and `aria-label` or `aria-labelledby` has good support.

A simpler approach is to supply equivalent text along with the icon and style this label to be visible or visually hidden (while still available to screen readers). This has the advantage that if the browser is in a state where it cannot apply CSS, any visually-hidden text will helpfully become visible again. In these examples, the `visually-hidden` class is used to accomplish this. There are similar definitions of this class in many CSS frameworks, like [Tailwind](https://tailwindcss.com/docs/screen-readers) and [Bootstrap](https://getbootstrap.com/docs/5.2/getting-started/accessibility/#visually-hidden-content).

```html
<button>
  <svg
    role="img"
    focusable="false"
    aria-hidden="true"
    class="icon icon-inline"
    style="font-size: 2rem; margin: 0.2em 0.4em;"
  >
    <use href="/static/img/icons/social.svg#mastodon"></use>
  </svg>
  <span class="visually-hidden">
    Send toot
  </span>
</button>
```

:::div{.demo}
<button>
  <svg
    role="img"
    focusable="false"
    aria-hidden="true"
    class="icon icon-inline"
    style="font-size: 2rem; margin: 0.2em 0.4em;"
  >
    <use href="/static/img/icons/social.svg#mastodon"></use>
  </svg>
  <span class="visually-hidden">
    Send toot
  </span>
</button>
:::

### Style

SVG icons are relatively straightforward to style. You can go a long way with just a few lines of CSS, like the following:

```css (_pages/pro/demos/icons/inline-svg.css)
```

This sets a few basic styles useful when mixing icons and text.

Setting the `forced-color-adjust: auto` CSS property on all icons asserts the default: that when users have a forced color mode enabled on their computer, our icons should be modified as necessary.

The `pointer-events: none` CSS property is useful if you intend to use the icon as part of an interactive element like a button. Because an SVG document can itself contain links, [^6] browsers will send click events to the SVG instead of the parent button. (So the click event's `event.target` will be an `<svg>` element, not the expected `<button>` element.) By setting the CSS `pointer-events` property to `false` as we have done, you tell the browser to treat the entire SVG document as a single block that will not receive any pointer (neither mouse nor touch) events.

Setting an SVG icon's `fill` to the CSS `currentcolor` property means it will match the surrounding text color, and by setting the `height` and `width` in `em` units, its size will be relative to the surrounding text too.

The `icon-dark` class is useful for icons included using an `<img>` element. The `<img>` element (even if it uses an SVG as its source) cannot be styled with the CSS `currentcolor` property. Instead, we use a CSS `filter` to invert the image when the user has chosen a dark color scheme. Assuming you've styled your web page to have a dark background when in "dark mode," this filter ensures that dark image icons are displayed as light so they remain visible.

:icon[flag] Learn more about working with display mode preferences in our [Display Modes and Preferences](/pro/guides/practices/display-modes) Guide.

### Animating icons

Spinners icons are a widely recognized signal to sighted users that some process is underway and that they should wait for it to complete. As graphical elements, these can be implemented using icons and CSS animations.

The demo uses a screen reader "live region" [^2] to announce changes of state to users who cannot see the spinner.

:::div{.demo .needs-js}
{{ include "_pages/pro/demos/icons/spinner-icon.html" }}
<footer><a class="demo-link" href="/pro/demos/icons/spinner-icon">Open demo page with source code</a></footer>
:::

## Testing notes

### Test summary

When evaluating a web page for icon accessibility, add these checks to your usual testing process:

- Use an automated accessibility evaluation tool, like the Site Improve browser extension, to check that all elements that use icons have unique labels that can be read by assistive technology.
- With images disabled on the browser, confirm that you can still discern the meaning of any content that includes icons.
- Check that all icons scale with their surrounding content when resizing the web page.
- For each supported color scheme (light or dark), check that each icon remains visible and has sufficient contrast.
- Lower the display screen's brightness to about 15% of its maximum to confirm that icons are still sufficiently visible and distinct.
- Check that each icon remains visible using forced color modes like Windows High Contrast Mode.
- When testing icons that function as spinners, check with a screen reader that all state changes are announced as expected.

[^1]: All modern browsers and 98.88% of browsers in total support SVG displayed using the `<img>` tag. [caniuse.com](https://caniuse.com/svg-img)
[^2]: [_ARIA live regions_](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Live_Regions), mdn web docs
[^3]: [_Providing Accessible Names and Descriptions_](https://www.w3.org/WAI/ARIA/apg/practices/names-and-descriptions/#x5-4-naming-techniques), W3C ARIA Authoring Practices Guide (APG)
[^4]: "For SVG, HTML, and MathML, the namespace is implied and therefore optional." [mdn Namespaces crash course](https://developer.mozilla.org/en-US/docs/Web/SVG/Namespaces_Crash_Course)
[^5]: By default, the `<svg>` element can receive keyboard focus in older MS Internet Explorer and Microsoft Edge versions. In certain cases, such as when it serves as the root element of a browsing context (a window, iframe, or object), some older versions of Firefox also allow keyboard focus on the `<svg>` element.
[^6]: "Just like (X)HTML, SVG supports linking to content within the document and to external resources, for example, other SVG documents, HTML or XML documents, images, videos, or any other kind of typical resource you may want to link to." See [W3C SVG Links](https://www.w3.org/wiki/SVG_Links)
[^7]: There is a [known limitation with the `currentcolor` property in SVGs](https://github.com/w3c/svgwg/issues/707) that prevents it from being applied if the source of the SVG is hosted on a different domain than the page where the SVG is being rendered. This is related to CORS restrictions and is intended to increase the privacy and security of the page displaying the SVG. You can work around this issue using client-side JavaScript. A good example of this is detailed in the README page of the open source [Feather Icons project](https://github.com/feathericons/feather#client-side-javascript).