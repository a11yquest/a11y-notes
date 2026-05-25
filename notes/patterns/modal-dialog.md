---
title: Modal Dialog
description: Design and build inclusive, accessible modal dialogs that provide essential information without creating barriers for users.
section: patterns
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [jamie, ian]
  published: "2024-01-28"
  changes:
    "2024-02-22": Based on reviewer feedback, a caution was added regarding dialog positioning; a note was added regarding Safari support on Mac.
assets:
  css: [ "_pages/pro/demos/modal-dialogs/native-dialogs.css" ]
  js: [ "_pages/pro/demos/modal-dialogs/native-dialogs.js" ]
related:
  "Test Criteria": /pro/tests/modal-dialog
---

## Introduction

The modal dialog pattern presents content that requires a user's full and immediate attention. The _modal_ characteristic means the user is temporarily blocked from reading or interacting with the underlying web page until the dialog is closed. The dialog content is presented as an overlay in front of the web page. 

> [!CAUTION]
> Using a modal dialog to improve clickthrough rates for an advertisement, or to increase engagement with a non-essential promotion or upgrade opportunity, should be considered an anti-pattern. Overuse of modal interactions will seriously degrade the accessibility of a website for users with attention-deficit issues or for whom complex navigation is more difficult.

## Designer notes

A modal dialog comprises two presentational features: the dialog **content** and the dialog **backdrop**.

<figure>
  <img src="/static/img/guides/modal-dialog/modal-backdrop.svg"
       alt="" style="max-width:28rem;padding:1rem;background-color:white;">
  <figcaption>Our example implementation presents the modal dialog <b>content</b> as a card centered within a semi-transparent backdrop layer. The <b>backdrop</b> sits above and covers the underlying web page.</figcaption>
</figure>

### The modal dialog content

For our example implementation, we want the dialog content to appear as a card centered in the middle of the browser window. This is a good approach when you need to ensure that the user will notice the dialog. You could adapt this on small screens to show it full-width across the top of the display.

#### Responsive content

Consider what will happen to the dialog content on smaller screens where it will longer fit within its containing element. This could happen on a mobile phone, oriented vertically or horizontally. No part of the content should become inaccessible because of the size or orientation of the display. This is especially important for users who may override the browser's default font size on their operating system or web browser settings.

> [!CAUTION]
> Be careful when planning the layout of modal content on the screen. Merely centering a dialog may not work on small displays (either very short or narrow) or with user-enlarged text sizes (up to 200% of the default size), where the sides of the dialog can get pushed beyond the edges of the viewport. Make provision for this by designing the content or the window to have scroll bars if needed, giving the user access to the entire content.


#### The dialog label

Users of assistive technology, for example a screen reader, require interactive components to have an accessible label. This can be any text within the dialog content, for example, a heading element at the top of the dialog content area.

Assistive technology, like a screen reader, will read the label when the dialog opens. The label should be visible text rather than screen reader only.

#### Accessible controls

All modal dialogs must have a visible, accessible control within the dialog content, allowing the user to close the dialog; for example, a button labeled "Close" or a submit button for a dialog with a form. Do not assume that the user can press an <kbd>escape</kbd> key or click outside the content area, for example.

### The modal dialog backdrop

The modal nature of this pattern means that while the dialog is open, the underlying web page is blocked from any user interaction. A visible dialog backdrop is crucial to indicate this state change to sighted users.

Consider, for example, people using screen magnification who may only see a portion of your web page at any time. If the part of the page they can see suddenly becomes non-interactive when a modal dialog opens, and there is no accompanying visual indication, this will be confusing. Designing the backdrop to be semi-transparent and darkened will visually communicate that while the underlying web page is still there, it is temporarily blocked.

#### Pause media when a modal dialog opens?

The modal dialog's backdrop ensures that the user can not view or interact with the underlying page while it is open. What should happen if there's a process running on the page, like a video or music player? Should that process pause while the modal dialog is open? This is a question worth considering, especially since it can greatly impact the experience of screen reader users. 

It might make sense to pause some media while others are left to continue running. Consider the total user experience, and make a note of which processes you expect to pause and which you don't.

### Assistive technology experience

People who navigate web pages using keyboard controls rely upon a virtual cursor or a keyboard focus point instead of a mouse cursor. When a modal dialog opens, that keyboard focus must move into the dialog content so these users can interact with it.

You should decide which element within the dialog content is most appropriate for the initial keyboard focus point. For a simple alert message, you could use the dialog heading as the label and the dialog "OK" button as the initial focus point. In that case, the screen reader will announce that it is a dialog, read the dialog label, and then read the label of the "OK" button.

You would likely use a different initial keyboard focus point for a longer or more complex dialog. For example, setting the focus point on a "OK" button at the end of a lengthy dialog will mean users who rely on a screen reader or screen magnification must then move backwards to read the preceding content and are more likely to miss it.

> [!TIP]
> If the modal dialog contains an `<iframe>` element displaying content from another website, browser security policies will prevent keyboard focus from automatically moving to the other website's content. Instead, you should include a focusable element before the `<iframe>` element to act as an initial focus point.

When the dialog is closed, assuming the user's action within the dialog did not trigger a page load (or reload), the keyboard focus should be moved back to a logical place in the document. This could be the opening control for example, but for dialogs opened automatically by the application or when the opening control no longer exists, this should be where the user is most likely to want to continue interacting from.
 
## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for a modal dialog has defined:

- The backdrop's style (color, opacity, blur levels, and so on).
- The element to use as the accessible label for the modal dialog.
- The element which should receive the initial keyboard focus when the modal dialog opens.
- Whether or not an <kbd>escape</kbd> keypress or clicking outside the dialog content should close the modal dialog.
- Whether media players on the underlying page should automatically pause when the modal dialog opens.


## Developer notes

### HTML structure

We use a native `<dialog>` element as the basis for our example implementation. This is a relatively new element but is well-supported in modern browsers.[^1] If you need to support Internet Explorer, [Polyfills for the `<dialog>` element](https://github.com/GoogleChrome/dialog-polyfill) are available.

Dialogs require an accessible label, so we add the `aria-labelledby` attribute to the `<dialog>` element to refer to an element (by its ID) that will act as the label.

When opened, the dialog automatically moves the keyboard focus to the _first focusable element_ in the contents. If you require some other focusable element to get that initial focus, use the `autofocus` attribute on that element.

```html (_pages/pro/demos/modal-dialogs/native-dialogs.html#13-20)
```

### Style

The CSS used to create the semi-transparent backdrop effect uses the `::backdrop` pseudo-element.

```css (_pages/pro/demos/modal-dialogs/native-dialogs.css#12-15)
```

### Function and behavior

#### Opening and closing

Modal dialogs can be opened by calling their `showModal()` method. (This may throw an `InvalidStateError` error if the dialog is already open.) They can be closed by calling their `close()` method.

Web browsers will automatically block the underlying web page from user interactions whenever a native modal dialog is open but it won't prevent scrolling. This may be disorientating if the user unintentionally scrolls the web page whilst a dialog is open, then finds they are looking at a part of the page they don't recognize when the dialog eventually closes.

There are a many possible approaches to preventing a web page (specifically the `<body>` or `<html>` element) from scrolling. Unfortunately there is no single solution that works reliably on all devices and browsers. We've chosen to use a combination of `overflow: hidden` on the body element, and `overscroll-behavior: contain` on the dialog element, which gives good results in most scenarios.

By default, modal dialogs can be dismissed when the user presses the <kbd>escape</kbd> key (resulting in a `cancel` rather than a `close` event). There may be cases where you want to avoid this. For example, if you require the user to give some consent before proceeding, you may want to enforce a more explicit response. To allow this, we've added support for a custom `data-no-dismiss` attribute to our example implementation.

It's customary that modal dialogs can be dismissed by clicking their backdrop, although this is not built into the native modal dialog. We use JavaScript to add this feature, which can be turned off by the same `data-no-dismiss` attribute mentioned above.

Modal dialogs will also close when any form they contain is successfully submitted. You can manage this by giving the form an attribute of `method="dialog"` and then handling the form submission in the form's `submit` handler. We demonstrate this in our example implementation, shown below.

#### Multiple modal dialogs

When opening multiple modal dialogs, the native implementation will stack them, creating a multi-layered effect. This may be distracting for some users if parts of other dialogs a visible under the open dialog. We prefer a chained approach, where each dialog is opened individually but in series. We've added a global helper function, `showModals()`, to our example implementation that handles this feature.

### Demonstration

:::div{.demo .needs-js}
  {{ include "_pages/pro/demos/modal-dialogs/native-dialogs.html" }}
  <footer><a class="demo-link" href="/pro/demos/modal-dialogs/native-dialogs">Open demo page with source code</a></footer>
:::

## Testing notes

### Test summary

When evaluating a modal dialog for accessibility, add these checks to your usual testing process:

- Before the modal dialog opens, the dialog must be hidden from users, including users of assistive technology, for example a screen reader.
- When the modal dialog opens:
  - The underlying web page must become non-interactive to the user, including users of assistive technology, for example a screen reader.
  - The visual presentation of the underlying web page must indicate that it is not currently interactive, for example, by becoming obscured, darkened, or grayed-out.
  - Keyboard focus must move to an appropriate focusable element in the modal dialog.
  - Screen readers must announce the role, "dialog," and read the modal dialog label configured in the HTML.
- While the modal dialog is open:
  - The underlying web page must become non-interactive to users, including users of assistive technology, for example a screen reader.
  - The underlying web page should have scrolling disabled.
  - All content within the modal dialog must be accessible to users of assistive technology, for example a screen reader (following the usual testing process).
  - All content within the modal dialog must be readable and usable on narrow screens down to a width of 360px with the browser setting for the **minimum font size** set to 24pt and the **default font size** set to 32pt.
  - The modal dialog must have at least one focusable element that will close the modal dialog, possibly after providing some required input (regardless of the effect of ressing the <kbd>escape</kbd> key, or clicking on the backdrop).
  - It is customary but not required that pressing the <kbd>escape</kbd> key will close an open modal dialog.
  - It is customary but not required that clicking on the backdrop will close an open modal dialog.
  - Do not automatically cloase the modal dialog after a fixed length of time. Users must be able to control the time taken to process and interact with the dialog content according to their needs.
- When the modal dialog closes
  - The modal dialog must become hidden from users, including users of assistive technology, for example a screen reader.
  - The underlying web page must return to being unobscured, interactive, and scrollable.
  - Keyboard focus must return to whatever element had focus before the modal dialog opened, if possible.
- When showing multiple modal dialogs
  - Keyboard focus must follow all the rules outlined above, with the focus moving from the closed modal dialog to the next opened modal dialog or back to the underlying web page if there are no more open modal dialogs.

[^1]: At the time this guide was written, the [Can I Use website](https://caniuse.com/?search=dialog) reported that the `<dialog>` element was available to over **96% of global users**. Be aware that, because the Safari browser is tied to the version of MacOS your users are running, it can also have support implications for older Macs.
