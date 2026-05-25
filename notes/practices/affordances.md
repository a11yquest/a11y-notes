---
title: Affordances, Semantics, and Accessibility
description: Robust experiences work regardless of the user's device or technology. Learn how to apply the concepts of affordances and semantics to improve accessibility.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
  published: "2024-05-06"
---

## Introduction

By understanding and aligning design with functionality and HTML semantics, we can create an inclusive user experience that works for screen readers and users with cognitive impairments.

## Designer notes

### Affordances and accessibility

User Experience and Design (UX&D) practitioners work hard to create a successful relationship between an interactive element and the user. For example, we consider how to best present interactive elements, such as web links with visual cues that suggest their purpose (to click and navigate). A user who can perceive these cues to find the link and who can click is then afforded the ability to follow those web links.

:icon[flag] We use the term affordance [^1] to mean the perceived and actual properties [^4] of an interactive element and the abilities of the user.

This is an important concept in design generally, but it becomes critical when designing accessible interfaces.

#### Cognitive considerations

Anything that requires a user to interpret, remember, or make a decision contributes to cognitive load. When interactive elements look like what they do, it reduces this burden.

As Steve Krug points out, "As a user, I should never have to devote a millisecond of thought to whether things are clickable or not." [^2]

Some common ways we fail to deliver on this principle include:

- **False affordances:** When an interaction and function is implied but not delivered, such as a text element styled to look like a button that does nothing when clicked.
- **Hidden or missing affordances:** When a design makes it difficult or impossible for users to discover the functionality of interactive elements, such as removing the styling of links in a body of text to make them indistinguishable from regular text.
- **Inconsistent affordances:** When the specific representation of interactive elements changes throughout a website. This makes it hard for users to learn and apply the visual cues that communicate what a type of component is and does.
- **Hard to interpret affordances:** When the design of interactive elements is too unconventional or complex. This obscures the intended functionality and creates an added cognitive load.

#### Being obvious

Don't assume you can solve a confusing design by adding instructions. If you feel the need to add text like "click to open" to an element that should be self-explanatory, then you are probably doing something wrong. Many users will initially pay little attention to instructions. [^3] When you only have a few seconds to start delivering on why they came to your website, wasting any of those seconds on explaining your interface is an extravagantly unnecessary barrier.

> "When affordances are taken advantage of, the user knows what to do just by looking: no picture, label, or instruction needed."
>
> -- Don Norman, author of _The Design of Everyday Things_

### Screen readers and semantic HTML

While designers spend a lot of time thinking about the visual properties of elements, the experience of many users who rely on assistive technology can be distinctly non-visual. This requires deeper thinking. For example, if your design indicates that the text is a link using a different color, how would this be communicated to users who can't see the screen?

This might seem like a problem outside the realm of design, and to a large extent, that is so. Assistive technology, such as screen readers, relies heavily on HTML semantics to communicate how an element can be used. For example, an element may be described by a screen reader in terms of its role and its name: "Button, Show More," for example. These semantics are written into the web page's source code, so they are not generally under the control of UX&D hands, but there are many ways that design can encourage (or hinder) good semantics.

- **Avoid mismatches:** Understanding and following the conventions of web page interactions is essential. You would do well to ask yourself, "What would a user _expect_ to happen when they…?" Including an element that is a link, for example, but which doesn't navigate to new content when clicked creates a built-in semantic contradiction.
- **Know your roles:** HTML semantics relies on elements having roles. You already know several: a button, a link, a list, a listitem, and a textbox. There are [many others](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles), though. Learning and designing with the full range of semantic roles will help you better communicate an interface.

## Developer notes

### What's your name? What do you do?

When a screen reader user encounters an HTML element, they will hear at least two important pieces of information: the element's accessible name and role.

For example, a screen reader will describe the following HTML element as "link, Nice to meet you." 

```html
<a href="#">Nice to meet you.</a>
```

You don't need to do anything to get the screen reader to understand that the `<a>` element has a "link" role; like most semantic HTML elements, the role is already built-in, and the browser and screen reader will automatically recognize this.

### Creating expectations

Generally, you don't need to worry about things like the accessible name and role. However, you should be aware of the user's experience when hearing this information and what expectations are created.

- **Button:** Users expect that this element can be clicked or tapped to trigger an action on the page, such as submitting a form or opening a modal dialog.
- **Link:** Users expect that this element can be clicked or tapped to navigate to different content on another page or section of the current page.
- **Checkbox:** Users expect that this element can be checked or unchecked to input a choice or preference as part of a form.

Expectations influence users' behavior. A user may be hesitant to click a link in a form if they expect the result will be that it will navigate to a new page, likely losing any data they've already entered into the form. So, if you've coded your pop-up help widget using a link, you've created a micro-conflict for users.

Choosing the most appropriate semantic element is usually the solution. For example, if your pop-up help widget triggers an action on the page, a button will make more sense to users.

### Adding or overriding semantics

Choosing an appropriate built-in HTML element is not always obvious, particularly when building complex interactions. For example, there is no "tab list" or "menu item" element, but you may want to convey to screen reader users that they are interacting with those types of interfaces. This will hopefully create useful expectations, for example, that the tab list can be navigated using the arrow keys and that the currently focused menu item can be activated using the space key (both widely understood conventions).

In such cases, you must add semantics using the Accessible Rich Internet Applications (ARIA) `role` attribute.

```html
<button role="menuitem" onclick="select('all')">
  Select All
</button>
```

In the example above, we gave an HTML `<button>` element a `role` of `menuitem`. Assuming this is part of an actual in-page menu we are building, this will help the user know what to expect. For example, when using the VoiceOver screen reader, the user may hear "Select All, menuitem," and "To choose this menu item, press Control-Option-Space."

:::figure
<picture>
   <source type="image/webp" srcset="/static/img/guides/affordances/menu-item-voiceover.webp">
   <img src="/static/img/guides/affordances/menu-item-voiceover.jpg"  alt="Voiceover dialog window, showing text: You are currently on a menu item. To choose this menu item, press Control-Option-Space. To close this menu, press Escape.">
 </picture>

-- Based on the `role`, a screen reader informs the user they have encountered a menu item and that they can use specific key combinations to interact with it.
:::

You may have noticed that we added the `role` to an HTML `<button>` element, but the screen reader described it not as a "button," only as a "menu item." That's because the `role` attribute overrides the built-in semantics in determining how a screen reader will describe an element.

### Adding a role does not add features

We added a `menuitem` role to a button in the previous section. The result was that our screen reader described the element only as a "menu item." It's essential to remember that this did not change any actual feature of the underlying `<button>` element. It would not, for example, make the key-combination "Control-Option-Space" actually do anything. If we had set a `menuitem` role on an HTML link or even a `<div>` instead, it would still look and behave exactly like a link or `<div>`.

That's because ARIA roles are only about controlling how screen readers _describe_ an element. If you want to change an element's appearance or behavior, you must add the necessary JavaScript and CSS to do that yourself.

So, we have a triad of concerns to balance:

- **Perception:** The ARIA `role` attribute changes how a screen reader describes an element. This overrides any native semantics, so it could obscure information about what the underlying HTML element actually is.
- **User expectation:** The screen reader's description sets up the user's expectations about how they can interact with the element. Menu items, for example, would be expected to activate when the user presses the <kbd>space</kbd> key (an affordance).
- **Reality:** The underlying HTML element still looks and behaves as it always did unless you modify it to match user expectations. For example, a link with a `menuitem` role is still a link and must have JavaScript and CSS added to make it look and behave as a menu item should.

This becomes further complicated when you factor in progressive enhancement concerns. You may want an element to start out as an ordinary link in the absence of JavaScript but then upgrade to a menu item when JavaScript is available. In such a case, manipulating roles and features is a likely requirement.

:icon[flag] Only use ARIA when it improves clarity and usability for screen reader users. Overuse of ARIA can introduce confusion, verbosity, and frustration, _creating_ rather than removing barriers. [^5]

[^1]: The use of the noun "affordance" was originated by psychologist [James Jerome Gibson](https://en.wikipedia.org/wiki/James_J._Gibson), who worked in the area of visual perception, in 1977, as a way to describe the possible interactions with a given object or environment, based on its properties and a being's capabilities.
[^2]: See _Don't Make Me Think, Revisited, A Common Sense Approach to Web Usability_, by Steve Krug.
[^3]: Research into techniques for measuring attentiveness of computer users, such as [_Using Instructed Response Items as Attention Checks in Web Surveys: Properties and Implementation_](https://journals.sagepub.com/doi/full/10.1177/0049124118769083), Gummer, T., Roßmann, J., & Silber, H. (2021), Sociological Methods & Research, 50(1), 238-264, suggest that between about a third and a half of users fail to read or follow onscreen instructions in questionnaires, even when directed to do so.
[^4]: We paraphrase Donald Norman, from the book [_The Design of Everyday Things_](https://en.wikipedia.org/wiki/The_Design_of_Everyday_Things), who wrote that "the term affordance refers to the perceived and actual properties of the thing, primarily those fundamental properties that determine just how the thing could possibly be used."
[^5]: We could go on, but fortunately, many great articles are already available about the perils of overusing ARIA. Read [_To ARIA! The Cause of, and Solution to, All Our Accessibility Problems_](https://webaim.org/blog/aria-cause-solution/) by Jon Whiting on the WebAIM Blog, for example.