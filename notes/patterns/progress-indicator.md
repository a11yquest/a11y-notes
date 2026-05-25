---
title: Progress Indicator
description: Keep users updated. Learn how to clear and detailed feedback on long-running processes in an accessible way.
section: patterns
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [ian]
  published: "2023-09-28"
assets:
  css: [_pages/pro/demos/progress-bar/progress-bar.css]
  js: [_pages/pro/demos/progress-bar/progress-bar.js]
related:
  "Test Criteria": /pro/tests/progress-indicator
---

## Introduction

A progress indicator communicates the status of a running process where the user must wait for it to complete. When used appropriately, progress indicators enhance the user experience by managing expectations, showing that work is occurring, and allowing the user to monitor its status. They provide reassurance that the system is functioning properly and prevent frustration when a process cannot be completed immediately.

This is especially important for users with disabilities, who may rely on a screen reader or other assistive technology to understand the changing state of a web page.

A progress indicator can be either determinate or indeterminate.

- A **determinate** progress indicator will present an endpoint. This is often expressed as a percentage, for example, "Uploading: 90% complete." Users can see how much farther the progress has to go to reach completion.
- An **indeterminate** progress indicator, by contrast, will not present an endpoint, just a loading or not-loading state. A loading spinner, for example, lets the user know that some process is underway but not how far along the process is.

## Designer notes

### Provide a label

The bar or spinner is a _visual_ representation of progress, and for many users, this will be the primary way they perceive the progress information. However, people who rely on assistive technology and cannot see the bar or spinner will require an updated _text-based_ version of the same information.

You should always provide a text-based label for every progress indicator. The label should clearly explain what is happening and what the current status is. Your use case _may_ dictate that the label is visually hidden, but the text must still be accessible to screen readers.

:icon[flag] Learn more about visually hidden content in our [Hiding Things](/pro/guides/practices/hiding-things) Guide.

An accessible label should describe the ongoing process and, in the case of a determinate process, the amount of progress completed so far. For example:

- When the user submits a new profile image: "Uploading image: 10%."
- When a media package is being downloaded: "Downloading assets: 3 of 5."
- When a form submission is being processed: "Processing your order: verifying payment method."

Notice that the label doesn't always need to have a numeric value to represent the current progress.

Different browsers and screen reader combinations are inconsistent in how they announce updates via a progress indicator. When the progress indicator has focus, some screen readers will only play a "tick" sound for each progress update; others will speak only the new value, or will speak the label text and the value.

### Avoid information overload

Suppose the length of a process depends on hard-to-predict circumstances like connectivity, network latency, or server load. In that case, it can be hard to predict if the user will benefit from being shown a progress indicator. If the process completes very quickly, in under a second for example, is there any benefit to briefly flashing a progress bar on the screen? It may be more usable to wait a second or two before revealing the progress indicator in case it is unnecessary.

Once a progress indicator is shown, consider how frequently you should update its status. Users who listen to those status changes using a screen reader probably won't appreciate an overly verbose interface. Announcing the percentage value every second for more than a few seconds will quickly become annoying rather than helpful.

We don't use the `role="status"` attribute on the label in our demo [shown below], which would tell a screen reader to announce changes to our progress indicator even when it doesn't have keyboard focus. Doing so would make it hard for the user to avoid those announcements. However, suppose the web page's purpose was _primarily_ to run a background process, for example, a page where the only activity was to upload an image. In that case including a `role="status"` attribute in the progress indicator's label might make sense.

For processes that run a long time and update frequently, you should provide a way for screen reader users to avoid or mute update announcements if they choose. Providing status updates might be more appropriate using a toast-style popup message instead.

:icon[flag] Learn more about Status Updates in our [Dynamic Content](/pro/guides/practices/dynamic-content#status-messages) Guide.

### Success and error messages

Upon completion or failure of a long-running process, provide a clear message indicating so:

- **Success:** "Update successful! Your changes have been saved."
- **Error:** "Server busy. Your request could not complete. Please wait a few minutes and try again."

Use plain language and be specific in error messages. Describe how the user could deal with the error.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for progress indicators has defined:

- How shall the progress indicator be labeled? A text equivalent should be provided to screen reader users, but _may_ be visually hidden.
- What scale shall be used to indicate progress steps? This can be a percentage or text, for example.
- How often will the progress indication text be updated for screen reader users?
- What non-animated alternative interface should be presented for users who have indicated they prefer reduced motion?
- In cases where the background process errors, how should this information be presented to users, including those who rely on assistive technology?


## Developer notes

### HTML

### An accessible progress bar

Our demo progress bar is created using a generic `<div>` HTML element but given a semantic role using the `role="progressbar"` attribute. Although the `<progress>` element is well supported by modern browsers, styling its browser-specific pseudo-elements can be tricky since it requires non-standard CSS extensions and vendor prefixes.

> [!NOTE]
> We opted for more CSS-styling flexibility by using a generic `<div>` element for our progress bar, but the demo can be easily adapted to use a native `<progress>` element. _Functionally_ the demo will work using either element.

Since we intend to present progress as a percentage, we give our progress bar a maximum value of 100 using the attribute `max="100"` and an initial value of `0`. Zero (implying an empty bar) is the lowest value a progress bar can display.

We add several ARIA attributes that might be useful to assistive technology:
 
 - `aria-valuemin` and `aria-valuemax` are used to tell a screen reader the full range of the progress bar. When these are not set, the default values are used; `0` and `100` respectively.
 - `aria-valuenow` is used to tell a screen reader the current progress value.
 
 The remaining attributes are:
 
 - `value`: In a native `<progress>` element, setting this attribute will automatically update the browser's visual presentation of the bar. We use JavaScript to update the `value` percentage as it changes.
 - `tabindex`: is set to `0` to make the progress bar keyboard focusable. This will allow keyboard navigators to use the <kbd>tab</kbd> key to move focus to it and hear its current value.
 
> [!CAUTION]
> Another consideration to remember when using the native `<progress>` element is that browsers will not render any content you place inside that tag. It won't be visible and will not be accessible to any assistive technology.

The `aria-labelledby` attribute refers to the ID an element that will give our progress bar an accessible label. This label will be read aloud by screen readers when the progress bar gets keyboard focus.

```html (_pages/pro/demos/progress-bar/progress-bar.html#8-19)
```

### The label

By including a visible label describing the process and the current progress, we treat the graphical part of the progress bar as an enhancement. If the user can't see the bar or the browser can't display it for some reason, all the information necessary to understand the progress will still be available as text. 

{{# To provide a running update to screen reader users of the current progress, we add a `role="status"` attribute to an empty element that we will update with JavaScript as the task proceeds. Elements with a `status` role will be read out by screen readers when their content changes, as long as no other more important information is being announced; it is equivalent to an `aria-live="polite"` attribute. #}}

```html (_pages/pro/demos/progress-bar/progress-bar.html#4-7)
```

### Text-based steps

For some use cases, expressing progress in words rather than as a number makes more sense. Use the `aria-valuetext` attribute to add text to the current step.

1. `aria-valuenow="0" aria-valuetext="requesting new update"`
1. `aria-valuenow="25" aria-valuetext="downloading latest headlines"` 
1. `aria-valuenow="50" aria-valuetext="organizing new stories"`
1. `aria-valuenow="75" aria-valuetext="updating your feed"`
1. `aria-valuenow="100" aria-valuetext="updated: just now"` 

In this case, a screen reader should read the text and the current value when the progress bar gets keyboard focus.

### Loading content into another part of the page

A common pattern is a "load more" or "update content" button that initiates a request for content that will appear in the main section of the page. In this case, you should use the `aria-describedby` attribute to connect the two elements: the progress indicator describes the state of the element that will show the new content.

If the part of the page that is being updated is in an intermediate state, adding an `aria-busy` attribute to the element that will contain the updates will tell screen reader users that the content is being worked on and they should wait a moment for it to complete.

### CSS

The styling is relatively straightforward because we use a simple `<div>` element as the basis of our progress bar. The display bar is implemented as an `:after` pseudo-element, although you could adapt the example to use a second `<div>` as the bar if preferred. We control the width of the display bar with JavaScript by updating a CSS variable named `--progress-width`. (It's not possible to modify the width of a pseudo-element with JavaScript directly.)

```css (_pages/pro/demos/progress-bar/progress-bar.css)
```

> [!NOTE]
> When using a native `<progress>` element, you will need to experiment with CSS pseudo-elements like [`::-moz-progress-bar`](https://developer.mozilla.org/en-US/docs/Web/CSS/::-moz-progress-bar) and [`::-webkit-progress-value`](https://developer.mozilla.org/en-US/docs/Web/CSS/::-webkit-progress-value) if you want to customize the component's appearance.

#### Supporting high contrast mode

High contrast mode (or "forced color mode") is enabled by users who prefer or need to override the CSS-specified colors across the entire page to enforce a specific color scheme, often using a high contrast combination of colors. An important effect of this is that background colors are removed, so an accessible progress bar cannot rely only on a background color in order to be visible. For this reason we add a border to our progress bar, which is effectively hidden since it is the same color as the background. When high contrast mode is enabled all borders take on a high contrast color, and therefore the end of our progress bar becomes visible at the same time its background gets removed.

:::figure
<picture style="padding:0.4rem">
  <source srcset="/static/img/guides/progress-indicator/forced-color-mode.webp" type="image/webp"> 
  <img src="/static/img/guides/progress-indicator/forced-color-mode.jpg" style="width:100%; max-width:20rem" alt="A button and progress indicator bar shown in black and white outlines." class="invert-when-dark">
</picture>

-- A screen capture of our progress bar shown under high contrast mode. While the background colors are removed, borders become visible that allow the user to see the current size of the bar.
:::

### JavaScript

Even if you use the native `<progress>` element, JavaScript will be necessary to update the `value` attribute. In our case, we use a generic `<div>` element, so we also use JavaScript to modify the progress bar's appearance, incrementing its width each time the `value` changes.

JavaScript is used to update the displayed progress percentage as a status update. This is useful for users who need or prefer that information as plain text.

We are careful to control the rate of these updates. An overly verbose progress indicator can easily become more annoying than useful, so we do not update the progress bar more frequently than once per second. For processes that run a long time and update frequently, you may want to update the status less often than that or provide a way for the user to mute these announcements.

```js (_pages/pro/demos/progress-bar/progress-bar.js)
```

### A working example

:::div{.demo .needs-js}
{{ include "_pages/pro/demos/progress-bar/progress-bar.html" }}
<footer><a class="demo-link" href="/pro/demos/progress-bar">Open demo page with source code</a></footer>
:::

## Testing notes

### Test summary

When evaluating a progress indicator for accessibility, add these checks to your usual testing process:

- Ensure that the purpose of the progress indicator is communicated, most likely through a visible label. 
- Using a screen reader, move focus to the progress indicator and check that:
  - The role, "progress indicator", is communicated
  - The purpose of the progress indicator (the running process it represents) is communicated
  - The value of the progress indicator is communicated
- Ensure the progress indicator can receive keyboard focus using the <kbd>tab</kbd> key.
- Enable any forced color modes available in the operating system, for example, Windows High Contrast Mode, to test that the progress indicator is still visible and understandable.
- With your browser or OS settings for `prefers-reduced-motion` set to true, check that spinning, pulsing, etc. motion (if any) is reduced.
