---
title: Form Label
description: Good form labels are crucial for accessible forms. Here's how to get them right.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
  published: "2023-12-19"
assets:
  css: []
  js: []
---

## Introduction

Every form input must have a clear and concise label. These are useful for all users but are especially important for users of assistive technology. Screen readers will announce the associated label whenever the form input gets focused, and voice control users can interact with input fields by saying the label text.

In addition, labels enlarge the clickable area for focusing or activating their associated fields, making it easier for users with dexterity difficulties to interact with them, especially on touch-screen devices.

## Designer notes

Perceivable, clear, and understandable labels are a requirement for users regardless of their ability or use of assistive technology.

### Good label text

Use short, simple, familiar words or phrases that match the user's mental model; this will improve the usability of your forms, especially for users with cognitive, neurological, or reading disabilities.

When using initialisms, acronyms, or abbreviations, don't assume users automatically know what they stand for. If you do use shortened text like "DOB," "SSN," and "UID," make the full expansion text available as well the first time you include it, either immediately before or after the shortened form, like "DOB (date of birth)," "social security number (SSN)," or "user identity (UID)." [^3]

You should capitalize the first letter of a label, but there's no need to add punctuation at the end. For example, "Password" or "Display name". This will allow screen readers to read them using a natural intonation without making them look like one or two-word micro-sentences.

### Associating labels with input

To reduce cognitive barriers, you should follow the expected visual hierarchy by placing labels in reading order, directly above or to the left of their input elements (assuming your content is in a left-to-right language).

Checkboxes and radio buttons are an exception, where it is usually expected to find the label to the right of the input element, as you would write a checklist.

Users who prefer or need to use screen magnification will only ever see a fraction of the screen at any given time. Keeping labels and related help text together and as close to their associated form inputs as possible makes these users less likely to miss the information or have to scroll around hunting for it.

### Offer help if needed

The purpose of a form input label is to describe and identify the associated input element. Screen readers will announce labels, and voice control users may speak them, so they should not be overly verbose. If you need to add a sentence of additional instruction or help text, keep this nearby but separate from the label.

> [!CAUTION]
> Placeholder text is not accessible, so it should not be used to provide instruction or help text that disabled users might need.

Adding the word "required" or an asterisk to the label of every required form input, for example, may mean that voice control users have to say "Name star" or "Name required" to interact with the "Name" input field. Even worse would be if they had to say, "Name star, Enter your full name as found on your application document." Keep the label succinct and separate from any additional help text.

```html
<label for="applicant-name" class="display-block fw-bold">
  Name
</label>
<input
  type="text" id="applicant-name" name="applicant-name" 
  aria-describedby="applicant-name-help"
>
<div id="applicant-name-help" class="fs-small">
  Required. Enter your full name as found on your application document.
</div>
```

:::div{.demo}
<label for="applicant-name" class="display-block fw-bold">
  Name
</label>
<input
  type="text" id="applicant-name" name="applicant-name" 
  aria-describedby="applicant-name-help"
>
<div id="applicant-name-help" class="fs-small">
  Required. Enter your full name as found on your application document.
</div>
:::

### Placeholder text is not a label

In web design, there is something very appealing about the idea of placeholder text: it _seems_ like a perfect way to combine a label and input element into one perfectly compact rectangle. But placeholder text is not accessible and cannot be used to replace a label.

- **Insufficient contrast:** Placeholder text is, by design, displayed using a low contrast color (otherwise, it would be mistaken for entered text). This makes it difficult or impossible for low-vision users to read.
- **Ephemeral:** Placeholder text for an input element disappears when the user starts typing, leaving those with cognitive, attention, or memory disabilities to try and recall the placeholder information. It remains hidden as they enter, edit, and try to correct their input.
- **Unavailable to assistive technology:** Screen readers and other assistive technology may ignore placeholder text, [^4] potentially leaving the form input unlabelled for users who rely on those technologies.

### Buttons as labels

When a form is very simple, consisting of only a single text input and a submit button, it is possible to visually hide the label and use the button to indicate the label text instead. This long-established pattern for "search" forms is well-understood by users but should be used sparingly, if at all, for other types of forms.

:::figure
<picture>
  <source srcset="/static/img/guides/form-label/yahoo-example.webp" type="image/webp">
  <img src="/static/img/guides/form-label/yahoo-example.jpg" alt="A screenshot of the Yahoo search engine homepage from 1996, showing a simple text input and search button.">
</picture>

-- An example from October 1996 shows this pattern in use on one of the most popular web pages from that era. Its use has become ubiquitous since then.
:::

The HTML code for this (described in the next section) must be constructed carefully to ensure it is accessible for screen readers and voice control users.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for form labels has defined:

- How each input field will provide a visually discernable label (even, or especially, while the input field is being edited).
- What the screen reader experience for grouped input fields shall be. For example what is the legend for the group?
- What shall the voice control experience for the form be? What should a voice control user say to activate a given form input, for example?
- How shall required form input elements be marked?


## Developer notes

### Explicit labels

Form input elements should be labeled using the HTML `<label>` element. Each label must be programmatically associated with its form input element, and this can be either explicitly, using the `for` attribute, or implicitly, by wrapping the input element. Of the two approaches, explicit labels have better support in a wider range of browsers, form elements, and assistive technology.

```html
<!-- do this -->
<label for="contact">Email:</label>
<input type="text" id="contact" name="contact">

<!-- don't do this -->
<label>
  Email: <input type="contact" name="contact">
</label>
```

> [!NOTE]
> Buttons, meaning `<input type="button">`, `<input type="submit">` or `<button>`, are labelled by the text they contain, so don't require, nor should they have, an associated `<label>` element.

### The problem with labels that aren't visible

People who rely on voice control software (such as Dragon Naturally Speaking or MacOS Voice Control) to interact with form elements use the accessible name to tell the software which element they mean. [^1] For example, to click a button labeled "Open," they would say "Click open." 

It is possible to override the visible label text to create Frankenstein labels made up of non-visible attributes, hidden, or partially-hidden text. The result can create barriers for voice control software users who cannot perceive the accessible names of control elements by looking at them. [^2]

An exception to this rule is the case where a form is only a single input element and a submit button, such as a search form. This pattern is common and well-understood but must be coded carefully to be accessible to screen readers and other assistive technology.

```html
<!-- Rarely do this. -->
<form>
    <label for="search" class="visually-hidden">
      Search
    </label>
    <input type="text" name="search" id="search">
    <button type="button">Search</button>
</form>
```

By using a `<label>` element that is visually hidden but matches the visible text in the submit button, screen reader users and sighted users are provided with a usable label for the text input.

#### Accessible name and label mismatches

Overuse of `aria` attributes can lead to _less_ accessible interfaces, as is illustrated by the following code sample where the `aria-label` attribute overrides the visible label to create an invisible accessible name.

```html
<!-- do this -->
<button>
  Favorite this recipe
</button>

<!-- don't do this -->
<button aria-label="Favorite this recipe">
  Favorite
</button>

<!-- don't do this -->
<button>
  Favorite <span visually-hidden>this recipe</span>
</button>
```

In the example above, the hidden text and `aria-label` attribute aren't needed and create barriers for voice control users, so they should be removed.

Icon-only labels can be tricky. There are few cases where we can reasonably expect a voice control user to guess what an icon's text equivalent is without a screen reader (the "search" icon is one such exception). When adding images to labels, it is generally more accessible to set the `alt` attribute to an empty string and include visible label text that voice control users can read.

In the next code sample, the icon's `alt` text becomes the label and accessible name of the button, but it might be hard to guess the `alt` text just by looking at the image. Unless the alt text is _obvious_ from looking at the icon, it is better to use visible text as the label.

```html
<!-- do this -->
<button>
  <img src="/icons/x-mark.svg" alt=""> Delete
</button>

<!-- don't do this -->
<button>
  <img src="/icons/x-mark.svg" alt="Take item out of my cart.">
</button>
```

### Labels for groups of input fields

Some input field elements naturally travel in groups. A good example is the `type="radio"` input, where it would be nonsensical to have only one. But how do you label the whole group (and why would you want to)?

Individual radio buttons are hard to work with when you are trying to mark the whole group as invalid, or need to give a title to the group. For this group-level of organization, HTML provides the `<fieldset>` element. It can be used with related groups of input elements wherever it makes sense, not only for inputs with `type="radio"`. 

The `<fieldset>` element automatically implies an ARIA `role=group` attribute since its only purpose is to group related input elements together. Provide a `<legend>` element to give a caption to the content of the `<fieldset>`. Be aware that screen readers may not associate a `<legend>` with its `<fieldset>` unless the `<legend>` is an immediate child of its `<fieldset>` (as shown below).

```html
<!-- don't do this -->
<fieldset>
  <div>
    <legend>What is your opinion?</legend>
  </div>
  …
</fieldset>

<!-- Do this.. -->
<fieldset>
    <legend>What is your opinion?</legend>
    …
</fieldset>
```

If you require a more complex (or just different) HTML structure than the `<fieldset>` and `<legend>` elements allow, you could apply ARIA `role="group"`, `aria-labelledby`, and `aria-describedby` attributes on other elements to create a similar experience for screen readers.

```html
<div aria-labelledby="your-opinion-heading" role="group">
  <h3 id="your-opinion-heading" aria-hidden="true">
    What is your opinion?
  </h3>
  <div>
    <input
      type="radio"
      name="your-opinion-agree"
      id="your-opinion-agree"
      value="agree"
      aria-describedby="your-opinion-heading"
    >
    <label for="your-opinion-agree">I agree</label>
  </div>
  <div>
    <input
      type="radio"
      name="your-opinion-disagree"
      id="your-opinion-disagree"
      value="disagree"
      aria-describedby="your-opinion-heading"
    >
    <label for="your-opinion-disagree">I disagree</label>
  </div>
</div>
```

> [!NOTE]
> Keep your `<legend>` content concise. Some screen readers append the legend when reading the label of each input in a group. Hearing a verbose legend repeated over and over can get annoying.

## Testing notes

### Test summary

When evaluating a web page for form label accessibility, add these checks to your usual testing process:

1. Check that each input field has a visible label and that these labels are associated with their corresponding input elements using the `for` attribute in the label tag and the `id` attribute in the input field. Clicking on a label should move focus to the associated input field if this has been implemented correctly.
2. Check that labels can be selected using voice control by speaking the accessible name of the label. This implies that the accessible name of the label should be discernable by looking at it.
3. Check that the label is visually adjacent and near to its associated input element. This will make it easier for users of screen magnification to find the input label and its label.
4. Navigate the form using your supported screen readers, such as JAWS, NVDA, and VoiceOver, to check that the labels are being read out as intended and are associated with the correct input fields
5. Check the form using only keyboard navigation. Ensure that you can move through the entire form in the correct order using the <kbd>tab</kbd> key and <kbd>shift</kbd> <kbd>tab</kbd> keys. It should be obvious which element has keyboard focus at any given time. Form input elements like checkboxes, radio buttons, and select elements should operable using the <kbd>enter</kbd>, <kbd>space</kbd>, or arrow keys (depending on the element)
6. Check that the labels for input fields remain readable while the field is being edited (input fields that use placeholder text instead of a label should be marked as failing).
7. Disabled fields may be ignored by screen readers. If it would be confusing for a screen reader user to have a disabled field hidden in this way, ensure that an alternative way of giving the same information is provided.

[^1]: It is possible to use alternative voice control commands to interact with web page elements other than by saying the accessible name. For example, voice control users could switch into a number or grid mode. However, it should be up to the user to choose whether to use the name, number, or grid coordinates to interact with their web browser based on their preferences and needs. Forcing users to switch to an unfamiliar or more arduous input mode creates barriers and can usually be avoided with thoughtful design and coding.
[^2]: WCAG [Success Criteria 2.5.3 Label in Name](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name) advises that "the simplest way to enable speech input users and meet 2.5.3 Label in Name is to ensure that the accessible name matches the visible text label."
[^3]: This rule is critical for forms involving medical information where abbreviations may be based on Latin phrases, adding even further ambiguity. BIW or TIW? Include the expanded text: "twice a week" or "three times a week."
[^4]: For example, some screen readers will ignore placeholder text unless the associated field is empty. Some voice control software will ignore placeholder text for purposes of creating an accessible label, so some other means of labelling the field must be provided instead or in addition.