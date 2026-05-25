---
title: Resize and Zoom
description: Create websites that continue to look good and work well when users adjust text size and page zoom.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
  published: "2023-09-03"
assets:
  css: ["_pages/pro/demos/resize-and-zoom/size-accessibility.css"]
  js: ["_pages/pro/demos/resize-and-zoom/width-display.js", "_pages/pro/demos/resize-and-zoom/size-accessibility.js"]
---

## Introduction

Many users benefit from being able to increase the size of elements on a web page. This includes anyone with difficulty reading small text (perhaps tired or in bright glare) and people with visual and reading disabilities.

For example, the following types of disabilities can benefit from enlarged text and page zoom:

- **Visual impairments:** People with visual impairments may need to increase the text size to be able to read it.
- **Reading difficulties:** People with various reading impairments, such as dyslexia, may prefer to increase the text size. [^4]
- **Motor-control impairments:** People with conditions such as arthritis, cerebral palsy, muscular dystrophy, multiple sclerosis, spina bifida, ALS (Lou Gehrig's Disease), or Parkinson's disease may need to increase the size of interactive elements, such as buttons and links, to be able to click on them accurately.
- **Age-related vision changes:** As people age, their vision naturally declines. This can make it difficult to read small text.

## Designer notes

Users who need to enlarge web page content can override the display size specified in the web page in the following ways:

- **Page zoom:** Most browsers have a "page zoom" feature that allows users to zoom in or out on the entire page. For example by pressing the <kbd>command</kbd> <kbd>+</kbd> or <kbd>command</kbd> <kbd>−</kbd> keyboard combinations on MacOS (or <kbd>control</kbd> <kbd>+</kbd> or <kbd>control</kbd> <kbd>−</kbd> on Windows) to zoom in or out. Alternatively, this may be adjusted using a "Zoom" menu in the browser application, or by holding the <kbd>command</kbd> (or <kbd>control</kbd>) key while rolling your mouse wheel up.
- **Pinch to zoom:** For devices that have a gesture-aware trackpad or touchscreen you may be able to magnify the page view using a finger spread gesture.
- **Adjusting the browser's text size setting:** Most browsers allow users to set a preferred default text size for all web pages or a minimum text size.
- **Using a browser extension:** Several browser extensions [^1] allow users to add their own CSS overrides to websites. These extensions work by creating custom CSS code that is injected into the web page.

### Text resize versus zoom

- **Text resize:** When you resize text on a web page, only the text gets bigger or smaller. The images and other non-text elements do not resize except to allow wrapping and reflowing to make room for the larger text and to prevent horizontal scrolling.
- **Page zoom:** When you using page zoom, all elements on the page get bigger or smaller, including the text, images, and layout. A fully responsive web page will reflow as the zoom level changes to prevent the need for horizontal scrolling.
- **Pinch zoom:** Is most like a magnified view of the web content; everything visible in the viewport is enlarged. Unlike page zoom, this will not trigger any responsive layout or reflow any elements.

:::figure
<picture style="background:rgba(255,255,255,0.1);display:block;max-width:20rem;margin-left:auto;margin-right:auto">
  <source srcset="/static/img/guides/resize-and-zoom/compared.webp" type="image/webp" />
  <source srcset="/static/img/guides/resize-and-zoom/compared.jpg" type="image/jpeg" />
  <img class="w-auto p-1" src="/static/img/guides/resize-and-zoom/compared.jpg" alt="" />
</picture>

-- A BBC Food web page with dessert recipes is shown in its default state (top), with the text enlarged (middle), and with the page zoomed (bottom). In the default state, six recipes are visible in the browser. Only three recipes are visible, with the text enlarged and the images unchanged.  When the page is zoomed, the images and text grow so that only part of a single recipe is visible.
::: 

> [!NOTE]
> Users can employ software called a _screen magnifier_ to enlarge everything on the screen, including the web browser, all operating system (OS) interfaces, and all application windows. It is like looking at the monitor or screen through a magnifying lens. This differs from page zoom or text resize because it is implemented at the OS level and affects all applications.

### Page Zoom

Users who want to get an enlarged view of a web page can use browser settings, keyboard combinations, or, on a touchscreen, gestures like pinch and spread to zoom in or out of the browser view. Users might zoom out to see more content at once on one page or zoom in to see more detail when the content is small.

The demonstration below displays your current browser-reported page width. When you zoom in by pressing your web browser page zoom key combination, you will notice that the reported page width _decreases_ while your browser window size does not change. This illustrates how page zoom works: the page is made smaller and stretched to take up the same space in the window.

This way of enlarging the view by shrinking the page has an advantage in that if you have any page styles or script events configured to take effect at small screen sizes, they will apply as the user zooms in. 

:::div{.demo .needs-js}
  {{ include "_pages/pro/demos/resize-and-zoom/width-display.html" }}
  <footer><a class="demo-link" href="/pro/demos/resize-and-zoom/width-display">Open demo page with source code</a></footer>
:::

### Text resize

When text is resized, the web page elements that contain text (such as a card component) should also resize to accommodate the enlarged text. To achieve this:

- **Avoid setting a fixed width _and_ height on container elements:** Allow container elements to grow in height automatically based on their content.
- **Use a flexible layout:** Elements should reflow without clipping or overlapping surrounding elements as text size increases.
- **Avoid the need for horizontal scrolling:** Allow body text to wrap vertically rather than forcing horizontal scrolling when text overflows a container. [^3]

:::figure
<picture style="background:rgba(255,255,255,0.1);display:block;max-width:30rem;margin-left:auto;margin-right:auto">
  <source srcset="/static/img/guides/resize-and-zoom/200pc-textsize.webp" type="image/webp" />
  <source srcset="/static/img/guides/resize-and-zoom/200pc-textsize.jpg" type="image/jpeg" />
  <img class="w-auto p-1" src="/static/img/guides/resize-and-zoom/200pc-textsize.jpg" alt="" />
</picture>

-- A news website illustrates the problems when text size is enlarged and the layout cannot accommodate. The three video cards have fully readable headlines at the default text size (top), but when the text is enlarged to 200%, the headlines are mostly clipped and become unreadable (bottom). 
::: 

The illustration above uses text resized to 200% of its default value. This is not an arbitrary value. WCAG (Web Content Accessibility Guidelines) Success Criterion [1.4.4 Resize text (Level AA)](https://www.w3.org/WAI/WCAG21/Understanding/resize-text.html) requires that users should be able to resize text up to 200 percent without loss of content or functionality.

### Designing with enlarged views in mind

People who have enlarged their view of a web page will only be able to see a fraction of the same content visible at the default setting. This can cause problems when a web page design assumes that the user can see a larger portion of the screen at one time.

For example, suppose a dynamic error message associated with a form input element is not displayed near the interactive area of that element. In that case, a user looking at the content with a magnified view may be unaware of the error (as it is not in their viewport) or unable to read the error message while interacting with the form element.

Try to keep dynamic feedback located near to the element that initiated that feedback. Don't assume that a user can see more than an area of about 480 pixels of a web page at any given time. 

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for resized and zoomed content has defined:

- What maximum and minimum text sizes will the designed layout support? A maximum of 200 percent is required for WCAG AA compliance.
- How elements that contain text should reflow at the maximum and minimum text sizes.
- As part of an overall responsive design approach, how elements should reflow in relation to each other as the viewport decreases when the page is zoomed. This should not result in the need for horizontal scrolling.


## Developer notes

### Meta tag

The `viewport` meta tag, in the head of the HTML document, provides information to the browser about how the web page should be displayed on the device. A correctly written `viewport` meta tag will allow the page to be scaled and sized to remain readable on the user's device screen. This prevents tiny, unreadable text on small screens, for example.

The following example shows how to set the dimensions of your web page so that it fills the browser window from edge to edge.

```html
<meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
```

The `width=device-width` attribute sets the viewport's width (the user-visible area of the web page) to the width of the device screen. So, if the device has a width of 500 pixels, the viewport width will be 500 pixels.

The `initial-scale=1` attribute sets the initial zoom level when the page loads to `1` (meaning the page will be displayed at 100% of its actual size).

The `shrink-to-fit=no` attribute (combined with `width=device-width`) disables the default shrink-to-fit behavior of the Apple Safari browser, where a page is scaled down to fit any content outside the viewport.

#### Don't disable zoom

Do not set the `user-scalable` attribute on the `viewport` meta tag to `no` to stop users from zooming in or out of a web page. This likely won't work [^2] and, if it did, would create an accessibility barrier for low-vision users who rely on p[age zoom to make text readable.

### Avoiding zoom on focus

On mobile devices like an iPhone, you may notice the browser zoom in on a form element when filling out a form.  This makes it easier for the user to see what they are typing, but it can also disrupt the page display, even after the user has finished interacting with the form.

:::figure
<picture style="background:rgba(255,255,255,0.1);display:block;max-width:30rem;margin-left:auto;margin-right:auto">
  <source srcset="/static/img/guides/resize-and-zoom/zoom-on-focus.webp" type="image/webp" />
  <source srcset="/static/img/guides/resize-and-zoom/zoom-on-focus.jpg" type="image/jpeg" />
  <img class="w-auto p-1" src="/static/img/guides/resize-and-zoom/zoom-on-focus.jpg" alt="" />
</picture>

-- An illustration of a text input element on an iPhone. When the form input gets focus (by touching the input box), the browser zooms the page view so that the text input is more easily visible while the user is typing.
::: 

If the user knows the gesture to zoom back out, they can always do so, but you may not consider that an ideal user experience. How can this issue be prevented?

The browser is zooming in on the form field due to an insufficient `font-size` set on that element. If your CSS renders a font of at least `16px` (which is the default font size in almost all browsers anyway), then the browser won't zoom on focus.

The following code sample can be used on mobile devices to prevent zoom on focus.

```css
input,
select,
textarea {
  font-size: 1rem;
}
```

Notice that we gave the relevant form elements a `font-size` of `1rem`. The `rem` unit specifies a multiple of the web page base font size. Almost all browsers will default to a base font size of `16px` (therefore, by default, `1rem` would be `16px`, `2rem` would be `32px`, etc.). So why don't we set the `font-size` to `16px` directly? Users may override the default font size, setting it to some larger value, for example. The `px` unit is not relative, so if we used a value of `16px` directly, our text wouldn't scale up in response to that override.

> [!NOTE]
> For text sizes, you should use relative units, like `rem`, `em`, or `%`. That will allow for maximum flexibility to accommodate users who need to resize text. When using `rem` be aware that this is a multiple of the web page base font size, which is, by default, `16px` in almost all browsers.

### Responding to accessibility text size settings

The user can configure a preferred text size in the settings on many operating systems. This setting is likely to be adjusted by users who need larger text due to visual disabilities (including those, like this author, who often misplace their reading glasses).

:::figure
<picture style="background:rgba(255,255,255,0.1);display:block;max-width:30rem;margin-left:auto;margin-right:auto">
  <source srcset="/static/img/guides/resize-and-zoom/accessibility-text.webp" type="image/webp" />
  <source srcset="/static/img/guides/resize-and-zoom/accessibility-text.jpg" type="image/jpeg" />
  <img class="w-auto p-1" src="/static/img/guides/resize-and-zoom/accessibility-text.jpg" alt="The note on the settings screen reads: 'Apps that support Dynamic Type will adjust to your preferred reading size below.'" />
</picture>

-- Three screen captures from an iPhone. The leftmost screen shows an iOS accessibility settings page at _Accessibility → Display & Text Size_. This allows the user to configure their preferred text size. The next two screens show the NY Times app before and after the text size setting was adjusted; it's about 250% larger after the setting was changed.
::: 

On iOS devices, such as an iPhone, it is possible to dynamically resize the text size of web pages based on this accessibility setting, too.

This technique is particular to iOS devices, so it is necessary to detect the user's operating system using JavaScript and add a CSS class before we continue.

```js (_pages/pro/demos/resize-and-zoom/size-accessibility.js)
```

The following CSS defines a CSS class that will apply the text settings from the OS settings.

```css
@supports (font: -apple-system-body) {
  :where(.ua-ios .a11y-text-dynamic) {
    font: -apple-system-body;
  }
}
```

The demonstration below shows text that will display using a size that responds to your iOS accessibility settings.

:::div{.demo .needs-js}
  {{ include "_pages/pro/demos/resize-and-zoom/size-accessibility.html" }}
  <footer><a class="demo-link" href="/pro/demos/resize-and-zoom/size-accessibility">Open demo page with source code</a></footer>
:::

## Testing notes

### Test summary

When evaluating a web page for accessibility involving resized text and page zoom, add these checks to your usual testing process:

- Increase and decrease the page zoom by pressing the <kbd>command</kbd> <kbd>+</kbd> or <kbd>command</kbd> <kbd>−</kbd> keyboard combinations on MacOS (or <kbd>control</kbd> <kbd>+</kbd> or <kbd>control</kbd> <kbd>−</kbd> on Windows). Check for any layout breakage or horizontal scrolling on the page.
- If the website provides a feature on the page for text resizing, ensure that it works properly and that the text is readable at all possible sizes.
- Modify the minimum text size in the web browser to 32px (which is 200% of the typical default text size). Check that all text is still fully visible and readable. There should be no clipped or overlapping content.
- On an iOS-based browser, check any form input elements do not automatically cause the browser to zoom when interacting with those elements.
- If the web page was designed to respond to the operating system settings for accessible text size, check that the page text resizes according to that setting, and check for any layout breakage or horizontal scrolling on the page.

[^1]: Representative examples include (without endorsement): Stylebot for [Chrome](https://chrome.google.com/webstore/detail/stylebot/oiaejidbmkiecgbjeifoejpgmdaleoha) and [MS Edge](https://microsoftedge.microsoft.com/addons/detail/stylebot/mjolbpfednnbebfapicajpifliopnnai), [CSS Override](https://addons.mozilla.org/en-GB/firefox/addon/css-override/) for FireFox, and [PageExtender for Safari](https://apps.apple.com/gb/app/pageextender-for-safari/id1457557274).
[^2]: Since iOS 10, the browser will ignore any `maximum-scale`, `minimum-scale`, or `user-scalable` values set by the web page author. Presumably, to stop the practice of web page authors trying to override the user's ability to page zoom when needed.
[^3]: WCAG (Web Content Accessibility Guidelines) [Success Criteria 1.4.10, Reflow (Level AA)](https://www.w3.org/WAI/WCAG21/Understanding/reflow.html) makes an exception for the objective of avoiding horizontal scrolling for content that is not body text, for example tables and charts.
[^4]: A study found "evidence that readability, measured via mean fixation duration, increased significantly with font size." _[Make It Big! The Effect of Font Size and Line Spacing on Online Readability (PDF)](https://www.superarladislexia.org/pdf/2016-Luz%20Rello-Big-chi.pdf)_.
