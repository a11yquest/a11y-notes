---
title: Checkboxes and Radio Buttons
description: Create custom-styled checkbox or radio button controls that are accessible to assistive technology.
section: patterns
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
  published: "2023-11-25"
  changes:
    "2025-01-11": Added link to ACT (testing rules) page for this topic.
    "2024-02-23": Added example and WCAG reference to section on using good labels.
assets:
  css: [_pages/pro/demos/checkbox/custom-checkbox.css, _pages/pro/demos/checkbox/card-checkbox.css]
  js: [_pages/pro/demos/checkbox/custom-checkbox.js]
related:
  "Test Criteria": /pro/tests/checkbox-radiobutton
---

## Introduction

By default, form input controls, like the HTML `<input>` element, are designed to use the same user interface as the underlying operating system. This is a good thing because it means that interactive elements like checkboxes and radio buttons follow the same UI rules as other applications on the computer. However, there are reasons why you might want more control over the visual appearance of input controls.

- **Visual consistency:** Create a more consistent visual interface for your form input controls across your website and platforms.
- **Accessibility:** Improve form input controls' contrast, target size, and visibility.
- **New input interfaces:** Upgrade native form input controls to present bespoke visual interfaces not defined in standard HTML, such as a push-button or a toggle control.

In modern design systems, it is commonplace for websites to override the visual interface of form input controls. [^1] The result is often an improved accessibility experience, with controls visually easier to see and interact with. 

## Designer notes

### Know when not to be creative

Forms have been around since the early days of the Web, [^2] longer than a few web designers have been alive. Except for rendering text, forms are one of the most basic features of the Web. We interact with forms to purchase online goods, query government services, and book medical appointments.

Users coping with neurological, emotional, or cognitive challenges must easily discern which elements are form controls and what each will do. Following conventions throughout your website, [^3] and in keeping with the general practice of all websites, can make your interface more predictable and accessible. 

- **Shape:** Checkboxes are typically presented as square boxes, possibly with rounded corners, and either empty or with a checkmark inside. Radio buttons are typically presented as circles, either empty or with a filled-in circle inside.
- **State:** Checkboxes can be checked or unchecked. When checked, the checkmark is visible inside the border. When unchecked, the checkbox is empty. Radio buttons can also be checked or unchecked. When checked, the button has a filled-in circle inside the border. When unchecked, the radio button is empty.
- **Styling:** Checkboxes can be styled with a border and a fill color. When checked, the checkmark is given a contrasting color against the fill color.

These conventions all act as perceived affordances that communicate not only what the control is but also how the user should interact with it. Creating a mismatch here is especially problematic for disabled users who might rely on specific keyboard or voice control interactions to operate that control. [^7]

### Use the right control for the job

Checkboxes and radio buttons can both have a checked or unchecked state. They have different use cases, however.

- **Checkbox:** Offers an "on or off" input applied to a single option.
- **Radio button:** Offers a "which option" input from several options.

Checkboxes make sense when the user may select _multiple_ items from a list or when the user needs to switch a single option on or off. Radio buttons make sense when the user may only pick one item from a list of related options.

If unsure which control type is best, user testing is recommended, particularly with users with reading, neurological, or cognitive difficulties.

### States of check

Visually, checkbox and radio button controls can be presented in any of _five_ possible states by your browser: not checked, checked, indeterminate (and checked or unchecked), disabled and not checked, and disabled and checked. 

:::figure
<form style="padding: .5rem 1.6rem .5rem;">
<fieldset>
  <legend>
    <h4>Default checkbox renders</h4>
  </legend>
  <ul class="list-flat m-0 p-0">
    <li>
      <input type="checkbox" name="notchecked" id="default-checkbox-1">
      <label for="default-checkbox-1">Default checkbox not checked
      </label>
    </li>
    <li>
      <input type="checkbox" name="checked" id="default-checkbox-2" checked>
      <label for="default-checkbox-2">Default checkbox checked
      </label>
    </li>
    <li>
      <input type="checkbox" name="indeterminateunchecked" id="default-checkbox-3" data-indeterminate>
      <label for="default-checkbox-3">Default checkbox indeterminate
      </label>
    </li>
    <li>
      <input type="checkbox" name="disabled" id="default-checkbox-4" disabled>
      <label for="default-checkbox-4">Default checkbox disabled not checked
      </label>
    </li>
    <li>
      <input type="checkbox" name="disabledchecked" id="default-checkbox-5" disabled checked>
      <label for="default-checkbox-5">Default checkbox disabled checked
      </label>
    </li>
  </ul>
</fieldset>
<fieldset>
  <legend>
    <h4>Default radio button renders</h4>
  </legend>
  <ul class="list-flat m-0 p-0">
    <li>
      <input type="radio" name="demo-radio" id="default-radio-1">
      <label for="default-radio-1">
        Default radio not checked
      </label>
    </li>
    <li>
      <input type="radio" name="demo-radio" id="default-radio-2" checked>
      <label for="default-radio-2">Default radio checked
      </label>
    </li>
    <li>
      <input type="radio" name="demo-radio-disabled" id="default-radio-3" disabled>
      <label for="default-radio-3">Default radio disabled not checked
      </label>
    </li>
    <li>
      <input type="radio" name="demo-radio-disabled" id="default-radio-4" disabled checked>
      <label for="default-radio-4">Default radio disabled checked
      </label>
    </li>
  </ul>
</fieldset>
<div class="my-4">
  <button type="reset">Reset</button>
</div>
</form>

-- This demonstrates each of the possible visual states of a checkbox and radio button according to the default rendering of your browser. (Note that JavaScript is required to set or get the `indeterminate` property of an input element.)
:::

The VoiceOver screen reader will describe each of these checkbox states like so:

- **Not checked:** "unchecked, checkbox"
- **Checked:** "checked, checkbox"
- **Indeterminate not checked:** "mixed, checkbox"
- **Disabled not checked:** "dimmed unchecked, checkbox"
- **Disabled checked:** "dimmed checked, checkbox"

Note that depending on your localization settings, your operating system may describe the control as a "ticked" or "unticked tick box."

### Other states

When designing a checkbox or radio button, you should also consider other possible states and how these can be displayed in an accessible way.

1. **Hovered:** The input control is hovered with an on-screen cursor.
2. **Focused:** The input control has received keyboard focus and can be interacted with by the user.
3. **Errored:** The form is currently in an error state involving the input control. It should be accompanied by a clear, concise error message explaining how to proceed.

For each of these additional states, consider accessibility requirements like using sufficient contrast and indication-area when rendering different states. Remember that not all users can perceive color, so you should never rely on changes in color alone to communicate a state change.

:icon[flag] Learn more about using color accessibly in our [Color Contrast](/pro/guides/practices/color-contrast) and [Color and Meaning](/pro/guides/practices/color-and-meaning) Guides.

### Use a good label

All form controls, including checkboxes and radio buttons, require accessible labels that clearly explain their purpose. The label text should be concise but descriptive and easy to understand. If using icons or images as the label, these should ideally have visible text available unless the icon or image is very well understood and you have evidence to show that visible text would detract from understandability. In such cases, add alternative text that can be accessed by screen reader users who may not be able to see the icon or image.

:icon[flag] Learn more about adding alternative text to icons, images, and graphics in our [Alternative Text](/guides/practices/alternative-text) Guide.

Ensure that it is unambiguous which input control is associated with which label; use caution, for example, when displaying input controls in multiple columns. It is usual practice to place the label _after_ a checkbox or radio button (meaning to the right, in a left-to-right language). [^4] This allows the user to easily scan down a single column of checkboxes or radio buttons and quickly see which are currently checked. If right-aligning multiple checkboxes or radio buttons, ensure they are aligned in a single column on the right.

Complex or context-switching questions can exclude users who struggle with language. Using a label like "By not checking the box, I agree to be opted in by default" is likely to create accessibility barriers for people with language, reading, or reasoning difficulties. [^9]

Be clear and consistent. [^10] Don't mix questions that use a negative context, where a checkmark means an opt-in, with questions that use a positive context, where a checkmark means an opt-out. This can slow down and confuse users with reading, neurological, or cognitive difficulties.

### Keyboard Accessibility

- **Tab-key navigation:** Users should be able to move keyboard focus to checkboxes or radio buttons not in a `disabled` state using the <kbd>tab</kbd> key.
- **Focus indication:** When a checkbox or radio button has keyboard focus, it should be visually highlighted to indicate it is currently selected.
- **Keyboard activation:** When a checkbox or radio button has keyboard focus, users should be able to toggle its checked state by pressing the <kbd>space</kbd> key.
- **Arrow-key navigation:** When a radio button in a group of associated radio buttons has keyboard focus, the user should be able to press the <kbd>up</kbd> arrow or <kbd>down</kbd> arrow key to move keyboard focus to the other radio buttons in the group. (This is not so for checkboxes.)

### Pre-selecting options

The usual expectation is that the initial state of a checkbox is unchecked and means "no," while a checked checkbox means "yes." In cases where it is advantageous for a website to have one particular option checked, you may be pressured or inclined to pre-select that option for the user. While it might seem, or be _presented_ as, an accessibility feature, since the user doesn't have to click or tap the checkbox actively, this could leave your organization in legal non-compliance.

For example, in European Union law, the [General Data Protection Regulation](https://gdpr.eu/Recital-32-Conditions-for-consent/) (GDPR) asserts that "consent should be given by a clear affirmative act establishing a freely given, specific, informed and unambiguous indication…. Silence, <em>pre-ticked boxes</em> or inactivity should not therefore constitute consent." [emphasis added]

Using confusing reverse logic, ambiguous wording, or pre-applying checked states is likely to be both inaccessible to many users and legally out of compliance.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for checkboxes and radio buttons has defined:

- What visual designs are needed for each of the possible states of the checkbox or radio button, including
  - disabled
  - focus
  - error
- Are there dark and light themes?
- Are there any animation effects? What shall the reduced motion version be?


## Developer notes

### Working example

This demo overrides the visual aspects of the native checkbox or radio button control. This allows us to customize shapes and colors to match a brand.

:::div{.demo}
{{ include "_pages/pro/demos/checkbox/custom-checkbox.html" }}
<footer><a class="demo-link" href="/pro/demos/checkbox/custom-checkbox">Open demo page with source code</a></footer>
:::

### HTML structure

You should default to using the correct semantic HTML elements as the basis of any component you author. This will always result in a more correct experience for users, particularly those who use assistive technology. In this case, the correct semantic element is `<input type="checkbox" …>` or `<input type="radio" …>`. Use a `<label>` element to provide a visible and accessible label.

The label can be associated with the checkbox or radio button by wrapping the `<input>` or giving the label a `for` attribute that refers to the `id` of the input control.

There may be cases where you have additional "help text" or instructions you want to associate with the input control. Visually, this can be placed near the label or input control. For screen readers, this association can be made with an `aria-describedby` attribute on the `<input>` with a value that refers to the `id` of the element containing the help text.

```html
<div>
  <input type="checkbox" name="agree" id="agree" aria-describedby="agree-help">
  <label for="agree">
    I agree
  </label>
</div>
<div id="agree-help">
  By clicking the "I agree" checkbox, you acknowledge this is a fake agreement.
</div>
```

A screen reader will read the label followed by the help text when the focus is moved to the checkbox.

### Style

Form input elements can be notoriously hard to style. Even a simple checkbox or radio button has one or more shadow elements owned by the browser, which might resist any user-authored CSS. Different browsers and operating systems make the styling of different form controls more or less possible to override.

Different techniques have become common to try to overcome this.

- **Hide the input:** This technique uses a `visually-hidden` (sometimes called `sr-only`) class to hide the checkbox entirely, with the plan to substitute different, more easily styled elements. This approach will likely exclude users who navigate by touch since it makes it impossible to find the real checkbox by moving their finger over it. [^5]
- **Make the input transparent:** By setting the CSS property `opacity` to `0`, the checkbox can sit transparently in a layer above some other elements that act as a visual substitute. This is better than hiding the checkbox but may cause issues with various high-contrast or forced-color modes. These sometimes disable opacity effects, so testing on different browsers and devices with such display modes is necessary.
- **Remove the browser styles:** This final technique is what we want: to remove any browser styles from the checkbox so we can replace them with our own. The `appearance` CSS property, set to `none`, is intended to do just this. [^6]

:icon[flag] Learn more about the `visually-hidden` class in our [Hiding Things](/pro/guides/practices/hiding-things#the-visually-hidden-css-class) Guide.

Below is an example of how you could remove the browser styles for checkboxes.

```css
@supports (appearance: none) or (-webkit-appearance: none) or (-moz-appearance: none) {
  input[type='checkbox'] {
    -webkit-appearance: none;
    -moz-appearance: none;
    appearance: none;
  }
  /* add all your custom styles for checkboxes here  */
}
```

Notice that we consider our custom visual styles to be a progressive enhancement. We've confirmed that the base functionality of our checkbox or radio button is still fully usable in uncommon browsers, which may not support our enhancement. (For example, in Internet Explorer, the default checkbox is rendered instead and works as expected.) Using the `@supports` query to wrap our style changes, we ensure that only browsers that understand `appearance: none` will attempt to render our custom styles.

> [!WARNING]
> While the `appearance` CSS property is defined in the CSS Module Level 4 specification, it has uneven browser implementation with values other than `none`. It may have inconsistent effects on different form input elements. You should test any elements styled using `appearance` on all the browsers you intend to support and to provide fallback styles where they aren't supported.

### Don't use background colors to indicate state

When customizing an input control, be careful not to rely on background colors to indicate state. Users who activate their operating system's high contrast mode or other forced-color mode may see a version of your page where elements have no background colors (or background colors you didn't expect) and, therefore, will have no way to see or understand what state the input control is in. [^8]

We create a custom checkmark in the demo using an empty element with a `border` property set on two sides. Unlike the CSS `background-color` property, the `border` of an element will remain visible in high contrast mode. For example, in Windows High Contrast Mode, borders are forced to have an `opacity` of `1` and a color such as black or white to contrast with the underlying page color.

> [!WARNING]
> This also means you can't rely on `opacity` or use a `transparent` color to hide a checkmark since they will _always_ become visible in high contrast mode.

:icon[flag] Learn more about working with display modes in our [Display Modes and Preferences](/pro/guides/practices/display-modes) Guide.

### The indeterminate state

Any custom styles you use to override the appearance of a native checkbox or radio button must consider all its possible visual states. The two _logical_ states of any checkbox or radio button are:

- **Checked:** When checked, that input control's value will be included when you submit the form. 
- **Unchecked:** When unchecked, that input control's value will not be submitted.

In addition, there is a `disabled` state that may appear checked or unchecked, although disabled checkboxes or radio buttons are never included when you submit their form.

And there is another "in-between" state that is purely visual: an **indeterminate state**. It is meant to represent a state that is neither checked nor unchecked visually. A use case for such a state is if a checkbox indicates an "all" or "none" state from another group of child options. When only _some_ of those child options are checked, it makes sense that the checkbox representing that group would be neither all nor none.

> [!WARNING]
> Be careful of indeterminate checkboxes or radio buttons that are also checked. For example, this can happen if they have a `checked` attribute. Since they are in a logically checked state, they will be submitted according to the usual rules. However, checked or unchecked, they will always _look_ like an indeterminate checkbox, and a screen reader will describe them simply as "mixed."

## Testing notes

### Test summary

When evaluating a web page for an accessible checkbox or radio button, add these checks to your usual testing process:

- When the checkbox or radio button receives keyboard focus, this should be visually indicated by a change with sufficient contrast and indication area.
- When using a keyboard to navigate, the checkbox or radio button group should be reachable with the <kbd>tab</kbd> key. You should be able to fully operate any non-disabled input control with the keyboard only, for example, to check or uncheck it using the <kbd>space</kbd> key.
- When using a keyboard to navigate a group of associated radio buttons, it should be possible to press the <kbd>up</kbd> arrow or <kbd>down</kbd> arrow key to move keyboard focus to the other radio buttons in the group.
- The checkbox or radio button should be announced with the correct control name, label, and state when using a screen reader.
- When a user overrides the web page's `font-size` or `line-height` to improve readability (up to 200%), the checkbox or radio button should adjust as needed to remain visually connected with the text that labels it.
- When viewing the checkbox or radio button in a high contrast mode or other forced-color mode, all the possible states of the checkbox should be perceivable.

[^1]: Examples of websites that have created their own bespoke, accessible interfaces for form input elements include [Gov.UK](https://design-system.service.gov.uk/components/checkboxes/), [MailChimp](https://ux.mailchimp.com/patterns/forms), the [Government of Canada](https://design.gccollab.ca/component/button-inputs), and [Deque](https://cauldron.dequelabs.com/components/Checkbox).
[^2]: In April of 1993, the Mosaic browser was released. It introduced features such as images in the web page's content and so-called "fill-in forms."
[^3]: This concept is discussed in the Web Content Accessibility Guidelines (WCAG) 2.1 _Understanding Docs_ [Success Criteria 3.2: Predictable](https://www.w3.org/WAI/WCAG21/Understanding/predictable).
[^4]: "Labels for radio buttons and checkboxes are positioned after the field. These positions are defined because that is the usual (and therefore most predictable) position…." [Techniques for WCAG 2.0, Positioning labels to maximize predictability of relationships](https://www.w3.org/TR/WCAG20-TECHS/G162.html)
[^5]: Navigating by touch allows the user to drag their finger across a touchscreen while the device reads out and describes whatever is under the user's fingertip. For a demonstration of what navigating by touch is like, watch this [video by Tommy Edison](https://youtu.be/P1e7ZCKQfMA?si=OD64sQSBWqOuW5y4&t=21).
[^6]: The `appearance: none` style (without any prefix) is well supported by modern browsers. We add browser prefixes to include support for older versions of these browsers.
[^7]: In most web browsers, pressing the <kbd>tab</kbd> key will move keyboard focus to the first radio button in a group, but pressing <kbd>tab</kbd> again will skip over the rest of the radio buttons and move to the next focusable element on the page. This is not true for checkboxes in a group. Having a group of controls that look ambiguous can make it impossible to guess which keyboard interactions to use.
[^8]: When [Windows High Contrast Mode](https://support.microsoft.com/en-us/windows/use-high-contrast-mode-in-windows-10-fedc744c-90ac-69df-aed5-c8a90125e696), is activated for example, the following CSS styles may be overwritten by the system theme: `background-color`, `border-color`, `outline-color` and the following CSS properties may be overwritten to have a value of `none`: `box-shadow`, `text-shadow`, `background-image`.
[^9]: The example is from an actual label used on a popular website, spotted by Gerard van Enk and shared on social media on February 21, 2024.
[^10]: "…present instructions or labels that identify the controls in a form so that users know what input data is expected. In the case of radio buttons, checkboxes, comboboxes, or similar controls that provide users with options, each option must have an appropriate label so that users know what they are actually selecting." WCAG, Understanding Success Criteria 3.3.2 (Level A): [Labels or Instructions (Level A)](https://www.w3.org/WAI/WCAG21/Understanding/labels-or-instructions.html).