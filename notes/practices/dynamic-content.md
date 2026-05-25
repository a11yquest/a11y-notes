---
title: Dynamic Content
description: Update web page elements on the fly without leaving anyone behind. Here's how.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [ian]
  published: "2023-07-18"
  changes:
    "2024-02-23": Based on reviewer notes, added link to keyboard navigation guide, modified advice for returning focus to include case where original element has been removed, added section on magnification and zoom users, added case of content at the user's request to handover notes.
assets:
  css: [_pages/pro/demos/dynamic-content/status-alert.css, _pages/pro/demos/dynamic-content/more-panel.css, _pages/pro/demos/dynamic-content/toggle-panel.css]
  js: [_pages/pro/demos/dynamic-content/status-alert.js, _pages/pro/demos/dynamic-content/more-panel.js, _pages/pro/demos/dynamic-content/toggle-panel.js]
---

## Introduction

Dynamic content appears or is updated due to user interaction, timing, or in response to other parameters. Here are some examples of dynamic content:

- An error message is added to a web form when the user tries to submit the form with invalid input
- A counter increments in a sidebar as an indication that a new message was received
- A progress bar shows that a process is ongoing when a user submits a request

Dynamic content must be able to be perceived and operated upon by all users, including those who rely on assistive technologies.

## Designer notes

### Changing context (versus changing content)

Considering the type of change is important when deciding how to present that change to the user. While a short status message appearing in a web component may be considered a change to the _content_ of the page, more disruptive kinds of changes are considered a change in _context_.

If the user could consider themselves somewhere new, that would be perceived as a change in context; if they could consider that something was added to where they already were, that would be perceived as a change in content.

Examples of a change of context include:

- Opening a new window or navigating to a new page
- Opening a dialog that can receive user input
- Programmatically moving focus to a different part of the page
- Changing the current page to appear as if the user had navigated to a new page
- Making changes to the layout and content of a page that could cause a user to become lost

Changes in context necessitate moving focus away from the user's work. When changing content, you should ensure that focus does not shift. Ensure that the newly added content can be found by employing screen reader announcements or by inserting the content so that it will be encountered in the natural reading order of the page.

:icon[flag] Learn more about keyboard focus in our [Keyboard Navigation](/pro/guides/practices/keyboard-navigation) Guide.

### Keeping order

One way to help users of assistive technology keep oriented as content changes is to be mindful of the reading order of that content.

For assistive technology such as screen readers, the reading order of content is based on its order in the web page source HTML. This is also true for the tab order, [^1] (although this can be manipulated by using the `tabindex` attribute). Maintaining this order will help users understand where they are in the context of the rest of the page, web form, or content section. [^4]

For example, an error message added at the top of a web form may not be noticed by a user trying to fix input at the bottom. Adding new content near to and after the point of focus the user is at will make it easier for assistive technology users to find it.

### Managing focus

Changes in context, except when reloading the page, require that focus be moved to a new appropriate element in that context. The focus should not become hidden, trapped, or reset at the web page's beginning. It should be possible for a screen reader to detect and announce the title, heading, or an accessible label to explain that new context.

If focus is moved to a notification dialog, ensure it returns to the same element that had focus once that dialog is closed or to a logical place in the document if the element has been removed.

Changes in context that require moving focus should not be initiated as a user interacts with a form (unless they have submitted that form). For example, changing the page or opening a new window in response to a user changing a checkbox could confuse or disorient the user unless the user is informed of that change in advance. [^3]

### Notifications

Notifications are short, time-sensitive, or event-based messages that appear on the web page to inform the user about some event or process or collect user input or confirmation. From a UX perspective, notifications can be broadly categorized based on user interaction:

- **Status Message:** A notification that does not include user interaction. For example, a "could not connect" or a "feedback sent" message.
- **Dialog:** A notification that includes user interaction. For example message with a button to confirm or dismiss, a message with a link to get more information, or a form with a field to enter a username.

### Status messages

Toasts, status updates, and loading indicators are examples of status messages. [^2] They visually pop up on the screen in an unobtrusive way so as not to interrupt the user and must be announced by assistive technologies such as screen readers (either as voice or Braille).

This notification style should be limited to "for your information" updates. Failing to notice a toast message shouldn't negatively affect your work or the subject of the message.

For example, if a user has earned a reward by interacting with a game on the website, a status message will notify the user of a change in status for the user's account, such as "You've got a new reward! Check your account page to learn more."

Status messages shouldn't include user-interactive elements; keyboard focus does not jump to a status message when it appears (otherwise, it would quickly become too disruptive for the user), and therefore keyboard-only users cannot easily interact with them.

If the content of the status message is redundant, for example, if it is to inform the user that a file was uploaded, but elsewhere on the web page, the same information can also be found, then the status message can be temporary. Toasts, for example, are ephemeral, meaning they visually appear and may be read out by a screen reader. However, they will automatically disappear from view after a reasonably short period [^6] to avoid clutter or obscure the screen.

> [!NOTE]
> People with vision-related disabilities or neurological/cognitive limitations are more likely to require more time to read status messages. Keep messages simple, clear, and concise. Give status messages that automatically disappear adequate time outs. A good rule of thumb is at least two seconds plus an additional second for every four words in the message (the average reading speed for adults in English). 

#### Consider magnification and zoom users

Using screen magnifiers or browser zoom makes toast style notifications easier to miss or for them to be an annoyance. Either they will be outside of the currently visible area of the content or, if they overlay content in a fixed position within the viewport, they will obscure a larger proportion (perhaps all) of the page content. For these reasons, they should be used sparingly and, as noted, only for information that is not critical. Test them with multiple viewport sizes and browser zoom levels to assess the impact they may have on the usability of the page or screen.

## The handover

As part of the requirement for a designed, accessible experience, you should confirm the design documentation for a dynamic content has defined:

- How changes to content will be presented visually (including to users of screen magnifiers).
- How assistive technology will perceive the changes to content.
- If the new content includes elements that the user may interact with, how will keyboard-only users access the content, and how will they ignore or return to their original focus after accessing it?
- If the change in content is at the user's request or when it is critical to alert the user to a change, determine if focus should be moved to the updated content or another logical place in the content.


## Developer notes

### Announcing status updates

Content that is presented to users visually must also be available to assistive technologies. The following example uses the `role="status"` attribute to create a "live region", [^8] which allows screen readers to announce changes to the content of the element.

```html
<div role="status">
  Your document was saved.
</div>
```

```html
<div role="alert">
  Your document could not be saved.
</div>
```

```html
<div aria-live="polite">
  A document was shared with you.
</div>
```

The `status` role is appropriate for messages that present informative updates, but you can also use the `alert` role. The `alert` role is more assertive, meaning it will interrupt any other announcements that a screen reader might make. You should decide which role is more appropriate for your content. Avoid spamming the user with too many assertive announcements.

> [!NOTE]
> Our demo uses random strings in its status messages to help ensure that each message is different. A screen reader may ignore a status message unless it differs from the previous message.


:::div{.demo}
  {{ include "_pages/pro/demos/dynamic-content/status-alert.html" }}
  <footer><a class="demo-link" href="/pro/demos/dynamic-content/status-alert">Open demo page with source code</a></footer>
:::

## Testing notes

### Test summary

When evaluating a modal dialog for accessibility, add these checks to your usual testing process:

- **State changes:** Check that state changes are properly communicated to users, and that users can still access the content even if they cannot see the changes. The component that displays the state change should not include interactive elements and focus should not move to the component.
- **Dialogs:** Check that state changes are properly communicated to users, and that users can still access the content even if they cannot see the changes. Dialogs are designed to include interactive elements, so check that focus moves to the component, that keyboard-only users can interact successfully with the dialog, and that when the dialog is closes focus moves back to the same element that had focus before the dialog opened (if any).
- **Animations and transitions:** Check that animations and transitions are not too fast, cover too large an area, or contains flashing effects, and that users can still successfully use the content even if they have animations or transitions disabled.
- **WAI-ARIA:** Software testers may use an automated testing tool to check that dynamic content is properly marked up with WAI-ARIA, so that users with disabilities can use assistive technologies to access the content.

### Keyboard navigation

Navigation can be problematic when keyboard-only users encounter dynamically changing content on a web page. Below is a table of general key-combinations to try when testing a dialog, for example, for keyboard accessibility.

- <kbd>tab</kbd> 
  - Moves focus to next focusable element inside the dialog.
  - When focus is on the last focusable element in the dialog, it must not move onto any element in the underlying web page.
- <kbd>shift</kbd> <kbd>tab</kbd>
  - Moves focus to previous focusable element inside the dialog.
  - When focus is on the first focusable element in the dialog, it must not move onto any element in the underlying web page.
- <kbd>escape</kbd>
  - Closes the dialog.
  - Returns focus to the previously focused element in the underlying web page (if any).

[^1]: [WCAG 2.1 SC 2.4.3: Focus Order (Level A)](https://www.w3.org/WAI/WCAG21/Understanding/focus-order)
[^2]: [WCAG 2.1 SC 4.1.3: Status Messages (Level AA)](https://www.w3.org/WAI/WCAG21/Understanding/status-messages.html)
[^3]: [WCAG 2.1 SC 3.2.2: On Input (Level A)](https://www.w3.org/WAI/WCAG21/Understanding/on-input)
[^4]: [WCAG 2.1 SC 1.3.2: Meaningful Sequence (Level A)](https://www.w3.org/WAI/WCAG21/Understanding/meaningful-sequence.html)
[^5]: [WCAG 2.1 SC 2.2.1: Timing Adjustable (Level A)](https://www.w3.org/WAI/WCAG21/Understanding/timing-adjustable.html)
[^6]: [How many words do we read per minute? A review and meta-analysis of reading rate by Marc Brysbaert](https://doi.org/10.1016/j.jml.2019.104047), Journal of Memory and Language, Volume 109, December 2019, 104047.
[^7]: Example derived from [WCAG 2.2 Technique H65: Using the title attribute to identify form controls when the label element cannot be used](https://www.w3.org/WAI/WCAG22/Techniques/html/H65)
[^8]: Elements with the `role="status"` attribute and value have an implicit `aria-live="polite"` attribute and value and an implicit `aria-atomic` value of `true`.