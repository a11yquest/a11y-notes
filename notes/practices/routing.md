---
title: Routing
description: Make single-page applications accessible with these inclusive routing techniques.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
  published: "2023-08-31"
assets:
  css: []
  js: []
---

## Introduction

A single-page application (SPA) is a website that updates only the main part of the page when a user navigates, instead of reloading a whole new page. This makes the website feel more responsive, similar to a mobile or desktop app.

To make sure that users of assistive technology understand the changes to a SPA web page, it's important to follow certain conventions that mimic a true page refresh. For example:

- **Page title:** Update the page with a new title.
- **Announce:** Announce the content change to screen readers.
- **Focus:** Reset the keyboard focus point.

## Designer notes

### A good web page title

Users rely on the web page title to know where they are as they navigate between pages. The title is especially important for those who use screen readers, as it is the first information they receive whenever a new page loads. [^3]

Consider the following qualities for your web page title:

- **Concise and descriptive:** The title should accurately but briefly describe the page's main topic.
- **Distinctive:** Each page should have a descriptive title that distinguishes it from all other pages on your site.
- **Not too long:** A rambling title is more likely to be truncated by assistive technology tools and in search engine listings; aim for no more than about 60 characters.

It's common practice to include the name of the website in each web page's title. This is useful when users create a bookmark. When bookmarks are displayed in a list, having the website's name included gives each bookmark needed context.

In the case of a website homepage, it makes sense to put the website's name first, like "BBC - Home Page." For subpages, use the title of the content on the page as the first part of the title since that is the most useful information, like "James Webb telescope focuses on dying star - BBC News." The two parts can be separated by either a colon, a dash, or a vertical bar.

### Animated page transitions

Native apps frequently use animated transitions between screens, sliding or fading smoothly from one to the next, to enhance the user experience. Many SPA websites emulate these effects using CSS and JavaScript. For most users, especially those with cognitive disabilities, these visual effects help to communicate how the page's state is changing. But for some users, even small motion effects can make them feel sick with vertigo-like symptoms or migraines. [^7]

Web browsers and operating systems have a way for users to turn on a "Reduced Motion" preference. Websites should accommodate that preference when this setting is on by minimizing as much animation as possible. 

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for routing has defined:

- **Title:** What text shall be used for each screen or page loaded in a SPA?
- **Navigation:** To indicate the new page, which navigational elements, such as header links, should be updated on page change?
- **Transitions:** Will any page transition effects be used between screens and what reduced-motion alternatives should be used?


## Developer notes

### Update page title

Screen reader software will announce the page title whenever a new page is first loaded in the web browsers.

Whenever a web page's main content, purpose, or meaning changes, then the title of the web page should be updated to match as well.

You can update the title of a web page programmatically, using JavaScript, by setting the `document.title` property to the new title, as shown below.

```js
document.title = 'My New Page Title';
```

In cases where there is a possibility of a delay as the new page content is downloaded and rendered, it's a good idea to keep the user informed. For example, the page title could be updated with text like "Loading New Page..." before setting the title to its fully loaded value when it is displayed.

### Announcing the changed title

Changing the `document.title` does not automatically trigger a screen reader to announce that newly changed title. To accomplish this you can use an Accessible Rich Internet Applications (ARIA) `live-region`.

The following example shows one way to update a web page title and cause it to be announced to screen readers using a `live-region`. [^4]

```js
(function () {
  const liveRegionId = 'live-region';
  const liveRegionHtml = `<div class="visually-hidden" aria-live="polite" aria-atomic="true" id="${liveRegionId}"></div>`;
  document.body.insertAdjacentHTML('beforeend', liveRegionHtml);
  const liveRegion = document.getElementById(liveRegionId);
  window.announce = (text) => liveRegion.innerText = text;
})();
```

After running the above code, you can change the page title and announce it to screen readers like so:

```js
window.announce(document.title = 'My New Page Title');
```

:icon[flag] Learn more about the `visually-hidden` CSS class in our [Hiding Things](/pro/guides/practices/hiding-things#the-visually-hidden-css-rule) Guide.

### Reset keyboard focus

In a non-SPA website, when clicking a navigational link, the new page is loaded and the keyboard focus is automatically moved to the top of the page. Keyboard users can then move down the page, for example, by pressing the <kbd>tab</kbd> key.

When a SPA website displays new web page content, most, if not all, of the previous content will disappear, and be replaced by new content. However, the keyboard focus does not automatically reset since since the web browser is not refreshed.

If the keyboard focus point happened to be outside of the updated content, it will remain there. If it was on an element that was removed, it will be left in limbo. To avoid this possible confusion, the keyboard focus should be moved programmatically to the top of the document (the HTML `<body>` element) or the first element with an `autofocus` attribute set. [^8]

```js
function focusReset() {
  const autofocusElement = document.querySelector('[autofocus]');
  if (autofocusElement) {
    autofocusElement.focus();
  }
  else {
    document.body.focus();
  }
}
```

### Handling page transitions

The `prefers-reduced-motion` setting is an accessibility feature that allows users to specify if they want applications and websites to minimize motion effects like animations. Some users experience motion sickness or dizziness from animation effects in user interfaces.

When implementing page transitions, [^5] provide a non-animated alternative for users who have set their `prefers-reduced-motion` preference to `reduce`.

The following is an example of conditionally using a transition in JavaScript.

```js
// Check if reduced motion is enabled
const reducedMotion = window.matchMedia(
  'screen and (prefers-reduced-motion: reduce)',
).matches;

// Select an appropriate transition
const pageTransition = reducedMotion ?
  ReducedMotionTransition : AnimatedTransition;
```

### Meaningful URLs and history

In a traditional website, each page will have a unique and ideally meaningful [^6] URL displayed in the web browser address bar. This allows the user to bookmark or link back to that specific content. Ensuring these features are available in a SPA will improve user usability.

web pages that break the "Back" button by failing to store each of the website's state changes in the browser history can create barriers for users who depend on these conventions to navigate efficiently. This includes people with mental, cognitive, and memory disabilities.

The [WCAG 2 Supplemental Guidance](https://www.w3.org/WAI/WCAG2/supplemental/patterns/o4p02-back-undo/) lists the following goals for web applications that follow their Cognitive Accessibility Design Pattern: 

- Always let the user return to a previous point.
- The standard back button is the best way to do this as it is familiar to the user. Many users will try the back button first.
- The user should never lose their work if they press back.

Managing browser history in a SPA is complex; different router frameworks and libraries will each have their own way of handling it. The Web standard technique uses the [History API](https://developer.mozilla.org/en/docs/Web/API/History_API). This allows you to store the different states of the application and return to them using the browser's back and forward buttons.

## Testing notes

### Test summary

When evaluating a web page for accessibility of routing in an SPA website, add these checks to your usual testing process:

When a new page is displayed:

- Check that the title of the web page updates as expected.
- Check that the keyboard focus moves to the beginning or top of the web page, or to the first element with an `autofocus` attribute, if there is one.
- Check that any navigational elements update as expected to indicate the new current page.
- Check that animated page transitions are disabled when the `prefers-reduced-motion` setting is on.
- Check that there is a way for users to navigate back and forward in the application and that doing so does not result in a user's work being lost; for example, a form should not reset all its fields after the users goes back and forward again.

[^3]: Users of the JAWS screen reader software can hear the title of a web page by pressing the <kbd>INS</kbd> <kbd>t</kbd> shortcut keys.
[^4]: This is a common technique, and there are several more complete solutions for you to choose from. Examples (without endorsement) include the NPM module [LiveRegion](https://www.npmjs.com/package/live-region), the React-friendly module [useLiveRegion](https://www.npmjs.com/package/@chakra-ui/live-region), and Heydon Pickering's [on-demand-live-region](https://www.npmjs.com/package/on-demand-live-region).
[^5]: Page transitions are provided by many popular frameworks and libraries, for example, the [Vue Router](https://router.vuejs.org/guide/advanced/transitions.html), and [React Router's useNavigate hook](https://reactrouter.com/en/main/hooks/use-navigate#usenavigate).
[^6]: For example, the Wikipedia URL `https://en.wikipedia.org/wiki/Bread` is relatively understandable, and English speakers can easily predict what the page is about.
[^7]: Conditions that can lead to animation-induced sickness include vestibular disorders that affect the inner ear and balance systems, migraines which may be triggered by high-contrast moving patterns, and visual processing disorders present in some people with neurodiverse conditions like autism, dyslexia, or Irlen syndrome.
[^8]: This algorithm follows the default behavior of the (not yet fully supported) [Navigation API's NavigationEvent](https://developer.mozilla.org/en-US/docs/Web/API/NavigateEvent/intercept#after-transition).
