---
title: Form Validation
description: Improve form usability and reduce errors with these accessibility best practices for validation and error messages.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [ian]
  published: "2023-09-03"
  changes:
    "2024-06-25": Reviewed and updated with recent information on <code>aria-errormessage</code> and HTML5 `required` validation. Refreshed some of the writing.
assets:
  css: [_pages/pro/demos/form-validation/radio.css, _pages/pro/demos/form-validation/checkbox.css]
  js: []
---

## Introduction

Web forms are the unsung worker-heroes of the Web. They are the starting point for every content and product search. We rely on them for ordering, purchasing, and payment processing, making e-commerce possible. Core services like sign-up, login, and password recovery couldn't work without them. Basic legal compliance, such as consent for data collection, age verification, and agreement to terms of service, depends on them.

When form interactions go wrong, users can be excluded from all of these essentials. Good form validation and error recovery may be the most important ways to ensure an inclusive user experience, especially for those relying on assistive technology.

## Designer notes

Designing for form validation and error recovery requires us to embrace the sad path; its the plan for when nothing goes to plan. Use these principles to guide users back to the happy path.

### When to display validation errors

Inline validation, where errors are presented to the user as they complete each input field, has generally been shown to improve both success and satisfaction rates. [^5] However, for users of assistive technology, frequent interruptions while the user is working can be annoying, distracting, and create a barrier. Use a light touch when implementing inline validation for assistive technology. Don't create a noisy stream alerts, for example, that make it hard for screen reader users to hear what they are doing.

It's premature to invalidate form input before the user enters any input or while they are typing. [^6] Screen reader users who may not be able to see the entire form when they first encounter it are known to step through all of the form input elements to get an overview of what information they are expected to have on hand before entering any input. Setting every required input element to an errored state due to this exploration is unhelpful and confusing.

Input for which the validation limits are hard for the user to detect is an exception to this rule. For example, a field with a character limit of 500 should not silently allow the user to continue typing very long beyond that. This is a case where the computer is much better at immediately _detecting_ the input error (by counting characters in text) than the human is.

User testing with users of assistive technology is recommended. We expect that you will find a light-handed and flexible inline validation strategy that stays out of the user's way is best.

### Good error messages

A good error message is specific, descriptive, and actionable.

- **Be specific:** Tell the user which input field needs to be corrected. Use the input field's label in the error message and provide a link from the message to the invalid input field.
- **Be descriptive:** Vague messages like "your username is invalid" don't explain _why_ the value was rejected. If the user did not think there was a problem when they entered the value, a non-descriptive message does nothing to explain what is needed to fix it.
- **Use actionable text:** Always give the user positive suggestions they can follow to correct the problem. For example, "Check that the username contains no punctuation characters."

Position the error message adjacent to the invalid form input it describes. This will help users who rely on screen magnification find and associate the message with the input more easily. 

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for form validation has defined:

- What shall the error message text be for each form input field and each possible error state?
- When multiple errors are found in a single form input field, how shall these be displayed?
Will error messages appear as the user edits the form? What will the screen reader experience be like? What fallback should be provided for users without JavaScript enabled?
- What should the error summary look like at the top of the page or in the form?
- If text or color styles, icon changes, or other non-text indicators are used to communicate an error, how will this be experienced by users who cannot see the screen or who cannot see the styles (due to the use of a forced color mode, for example)? 


## Developer notes

To paraphrase Edward Murphy, if there's a way to submit invalid data, a user will do so. From a _security and data integrity_ perspective, you should have strong gates in place to prevent that invalid data from harming your application. But from a _usability and accessibility_ perspective, you should have smooth pathways in place to make it easy for users to provide valid data in the first place.

### Client-side, server-side

> [!WARNING]
> Never rely on any client-side technique as a security defense. Design your application as if it were trivial to circumvent all client-side security restrictions (because it is).

Let's assume the user has (intentionally or not) managed to disable or evade all client-side checks and submitted an invalid form. In that case, your server-side checks should reject the submission, but what would a usable and accessible application response be?

If the response involves a new page load, the errors should be summarized in the page's content near the web form that needs to be fixed. But will screen readers users understand what has happened? Unless they notice the error messages on the page, it might initially seem like they submitted a form and the page reloaded _for no reason_.

Here are a few strategies to consider that may help avoid this confusion.

- **Update the page title:** When a page loads, a screen reader will read out the page's title. Adding the word "error" to the front of the canonical page title will help communicate that this version of that page includes errors to fix.
- **Add a notice banner at the top of the page:** Make it easy for assistive technology users to jump to the error messages by adding a link near the very top of the page. You can use text like "The form you submitted needs your attention. Read the error summary below," with a link to that part of the page.
- **Move focus to the error summary element:** Taking the technique above one step further, you may consider immediately moving the page focus to the error summary when the page loads. This might be justified if you want to force the user's attention to the error summary, but use caution. Moving the keyboard focus on page load is unexpected and could be disorienting for people who navigate by keyboard and screen reader users.

### Required fields

One common reason for an invalid form is leaving a mandatory field empty. This might be because the user didn't see the field, forgot to fill it out, or chose not to answer. In any case, you must decide how to let users know that the field is required and remind them to fill it out if they don't.

Inputs that use native HTML form elements, like `<input>`, `<select>`, or `<textarea>`, and which are required, should use the `required` attribute. This attribute will prevent browsers from submitting the form until the user enters a value. Screen readers will announce the fact that an input is "required" when the `required` attribute is present.

:::figure
<picture>
  <source srcset="/static/img/guides/form-validation/required-message.webp" type="image/webp">
  <img src="/static/img/guides/form-validation/required-message.jpg" style="max-width:30rem; border-radius:3px;" alt="A plain form text box labeled 'Email' has a popup message saying 'Please fill in this form.' A screen reader dialog shows the same text.">
</picture>

-- The Chrome web browser shows a popup message when an input with the `required` attribute is submitted empty. The VoiceOver screen reader (shown in the gray dialog) automatically reads out the popup's text when it appears.
:::

The `required` attribute has no meaning or effect on custom input components, for example, those created with a generic `<div>` element and given a `role="textbox"`. As a rule, you should try to use native input elements, but in cases where you can't, it's up to you to communicate and enforce any validation rules your component needs. 

The `aria-required="true"` attribute can be used to tell screen reader users that a custom input component requires a value. For native input elements you can just use the `required` attribute instead (`aria-required` would be redundant in that case).

> [!NOTE]
> Adding an `aria-required="true"` attribute to a custom input component won't actually make it required. It only tells the screen reader to describe it as "required" to the user.

As a _visual_ signal to sighted users, you can follow the common convention of adding an asterisk to the required form fields' labels. This should be hidden from assistive technology by adding the `aria-hidden="true"` attribute. Otherwise, the asterisk will become part of the accessible name of that form field, being announced as "Username star" by screen readers, for example.

```html
<label for="username">
  Username <span aria-hidden="true">*</span>
</label>
<input
  type="text"
  id="username"
  name="username"
  required
>
```

If you have data to suggest that your users might be confused by seeing the asterisk, add help text near the top of the form. For example, "Fields marked with an asterisk (*) are required." Or "All fields are required unless marked as optional."

### Invalid states

Use the `aria-invalid` attribute to signal to assistive technology that a form input is in an error state. The HTML below illustrates this, representing the three possible states of a validation flow.

> [!NOTE]
> Assigning the attribute `role="alert"` to the error message will signal to screen readers that they should announce the message assertively and as soon as it is updated.

Initially, before any validity checks have run, the `aria-invalid` attribute should be absent and the error message empty. This is logical since the input has not yet been validated and is, therefore, neither valid nor invalid.

```html
<!-- initially -->
<label>
  Username
  <input
    type="text"
    name="username"
    aria-describedby="username-error"
  >
</label>
<div role="alert" id="username-error"></div>
```

Once the user has committed to their input, for example, by attempting to submit the form, and validity checks have failed, add the `aria-invalid` attribute set to `"true"` and provide an error message.

```html
<!-- invalid state -->
<label>
  Username
  <input
    type="text"
    name="username"
    aria-describedby="username-error"
    aria-invalid="true"
  >
</label>
<div role="alert" id="username-error">
  Error: That username is already registered.
</div>
```

Finally, after the input has been corrected, set the `aria-invalid` attribute to `"false"` and the error message to an empty value again.

```html
<!-- corrected state -->
<label>
  Username
  <input
    type="text"
    name="username"
    aria-describedby="username-error"
    aria-invalid="false"
  >
</label>
<div role="alert" id="username-error"></div>
```

### Error messages

Use the `aria-describedby` attribute to signal to screen readers that there is an error message associated with an invalid input. If the element with the message has any content, the screen reader may announce it, but only when the associated input receives keyboard focus. We add `role="alert"` to the error message so that screen readers will also read it out whenever the message is changed.

> [!NOTE]
> If it had better support, the `aria-errormessage` attribute would be the more natural choice for associating an error message to a form input for screen readers. However, at the time this guide was last updated, Narrator on Edge, TalkBack on Chrome, NVDA (although this seems [about to be fixed](https://github.com/nvaccess/nvda/pull/16411)), and VoiceOver on MacOS all ignore the `aria-errormessage` attribute.

{{# see https://adrianroselli.com/2023/04/exposing-field-errors.html #}}

```html
<label>
  Username
  <input
    type="text"
    name="username"
    aria-describedby="username-error"
    aria-invalid="true"
  >
</label>
<div role="alert" id="username-error">
  Error: That username is already registered.
</div>
```

### Error summary

When the user submits a form and there are any invalid inputs and the page does not reload, a general error message should be displayed directly above the submit button. This position will ensure that it is seen by users who rely on screen magnification.

```html
<!-- initially -->
<div role="alert" id="form-error"></div>
<button type="submit" aria-describedby="form-error">
  Register
</button>
```

```html
<!-- invalid state -->
<div role="alert" id="form-error">
  Error: There was a problem with the <a href="#username">username</a>.
</div>
<button type="submit" aria-describedby="form-error">
  Register
</button>
```

### Help text

Adding supplementary help text for potentially complex form input elements is a good idea. This should be kept short; adding paragraphs of instruction around a form input can confuse users with attention-deficit, cognitive, or language difficulties.

Screen readers users are likely to navigate within forms using _focus mode_, meaning they move from one interactive element to the next. In this mode, non-interactive elements like paragraphs of text may be missed. To avoid this, supplementary content must be associated with its relevant focusable form element.

Use the `aria-describedby` attribute to associate a form input with its help and error text.

```html
<label for="username">
  Preferred User Name:
</label>
<div class="username-help">
  Letters, numbers, and the dash character are permitted.
</div>
<input
  type="text"
  name="username"
  id="username"
  aria-describedby="username-help username-error"
  aria-invalid="true"
>
<div role="alert" id="username-error">
  Error: That username is already registered.
</div>
```

#### The problem with placeholder text

Placeholder is not accessible. Therefore, it must not be used as a substitute for an accessible input label or help text.

By design, placeholder text is displayed in lower contrast than body text; otherwise, it would appear as if the input had already been filled in. This makes it difficult for users with low vision to read.

Also, by design, placeholder text vanishes as soon as the user begins entering input. If the placeholder text explains required formats or requirements, that won't be visible when the user checks over their input before submitting the form or when trying to correct errors. Users with cognitive or memory difficulties will have to delete their input before being able to reread the placeholder text!

In addition, placeholder text has uneven support across assistive technologies; older browsers may not display it, and automatic translation services may not work with it.

```html
<!-- don't do this -->
<input
  type="text"
  name="start-date"
  placeholder="Start Date (mm/dd/yyyy)"
>
```

The placeholder is the wrong place to present an input's label or formatting hints. Use a `<label>` element and the `aria-describedby` attribute instead.

```html
<!-- do this -->
<label for="start-date">Start Date</label>
<span id="start-date-help">(mm/dd/yyyy)</span>
<input
  type="text"
  name="start-date"
  aria-describedby="start-date-help"
>
```

#### Use HTML5 validation with caution

Browser and assistive technology support for HTML5 validation attributes is generally good, but you shouldn't rely on it as the only way to communicate errors to the user. For example, some screen readers will announce, "Please fill in this field," when a required value is missing without mentioning the field's label. A screen reader user is left to figure out _what_ they need to fill in.

We recommend using HTML5 validation attributes as a fallback, but add your own validation checks using JavaScript when your testing shows it is needed. The goal is to support users without JavaScript but to enhance the experience with a more consistent and usable interface where we can.

To avoid doubling up on browser-native validation and scripted validation warnings, you can use JavaScript to add a `novalidate` attribute to the `<form>` element, thereby turning off the action of any validation attributes at the same time you add your checks. 


### Use the right keypad for the input

When accessed on a touchscreen device, web browsers can show an onscreen keypad in response to the user interacting with a text input field. If you know the type of data you expect falls into one of the categories listed below, you can add a hint to the browser to use a keypad optimized for entering that information.

:::figure
<picture>
  <source srcset="/static/img/guides/form-validation/numberpad.webp" type="image/webp">
  <img src="/static/img/guides/form-validation/numberpad.jpg" alt="An onscreen number pad having buttons numbered one through nine." style="max-width:20rem">
</picture>

-- On Apple iOS, the onscreen keypad for a field having `inputmode="numeric"` is optimized for entering the digits 0 to 9.
:::

- **Decimal:** The `inputmode="decimal"` attribute signals that the browser should display a keypad suited for decimal (0-9 and decimal point) input.
- **Email:** The `inputmode="email"` attribute signals that the browser should display a keypad suited for entering email addresses. This input mode is implied for input fields having a `type="email" attribute.
- **None:** The `inputmode="none"` attribute signals that the browser should _not display_ a keypad, which could be used in cases where some other way of entering input is provided within the web page content directly.
- **Numeric:** The `inputmode="numeric"` attribute signals that the browser should display a keypad suited for numeric (0-9) input.
- **Search:** The `inputmode="search"` attribute signals that the browser should display a keypad suited for search input. This input mode is implied for input fields having a `type="search"` attribute.
- **Telephone:** The `inputmode="tel"` attribute signals that the browser should display a keypad suited for telephone numbers. This input mode is implied for input fields having a `type="tel"` attribute.
- **Text:** The default input mode signals that the browser should display a keypad suited for generic text input. This input mode is implied for input fields having a `type="text"` attribute.
- **URL:** The `inputmode="url"` attribute signals that the browser should display a keypad suited for web addresses. This input mode is implied for input fields having a `type="url"` attribute.

Indicating the most appropriate input `inputmode` can help users understand what range of characters they are expected to enter since the onscreen keypad will likely display that range of options. However, it does not prevent someone from entering different characters using some means other than an onscreen keypad.

### Use input types with caution

Using a `type` attribute on an `<input>` element that matches the data you expect the user to enter might seem like a good way to prevent users from accidentally entering the wrong data. However, you should be aware of potential issues this can sometimes cause with assistive technology.

For example, using a `type="number"` attribute may not be appropriate in some scenarios where you require the user to enter numeric characters, like credit card numbers or US postal codes. [^1]

And support for the `number` input type is not perfect across older browsers and different assistive technologies. [^2] A good compromise in those cases is to use a generic `type="text"` attribute with an appropriate `inputmode` and possibly a `pattern` attribute.

```html
<label for="account-number">
  Your account number
</label>
<input
  id="account-number"
  name="account-number"
  type="text"
  inputmode="numeric"
  pattern="[0-9]{8}"
> 
```

:::div{.demo}
{{ include "_pages/pro/demos/form-validation/account.html" }}
:::

Other values for the `type` attribute may also be problematic when it comes to accessibility: `type="date"` and `type="search"` for example. [^3] As always, thorough testing with assistive technology users is recommended.

### Handling validation of multi-field inputs

A form may use a group of related form inputs to collect a single kind of data in response to a single question. A series of checkboxes or radio buttons is a common example. Multiple text input fields may also be used to break down parts of a phone number or credit card details.

When a validation rule applies to a related group of inputs, for example, if at least two boxes must be checked, you may wonder how to accessibly present the error and which element in the group is the invalid one.

Native HTML is not well-designed to address this scenario. For example, neither the `aria-required` nor `aria-invalid` attribute is allowed on a `<fieldset>` that does not have a `radiogroup` role. The `required` attribute is not allowed on an element with a `radiogroup` role. [^4]

:::div{.demo}
{{ include "_pages/pro/demos/form-validation/radio.html" }}
<footer><a class="demo-link" href="/pro/demos/form-validation/radio">Open demo page with source code</a></footer>
:::

Checkboxes and other grouped sets of input fields have more flexibility than a `radiogroup`. For example, you could consider a group of checkboxes invalid if less than three or some other number were checked. So, unlike the radio button example, when validating a group of checkboxes, you cannot set `aria-required` nor the `aria-invalid` attribute on the group's `<fieldset>`.

In these cases, a reasonable solution is to explain the requirement in the `<legend>` and to set an `aria-invalid` attribute on each of the grouped inputs.

:::div{.demo .needs-js}
{{ include "_pages/pro/demos/form-validation/checkbox.html" }}
<footer><a class="demo-link" href="/pro/demos/form-validation/checkbox">Open demo page with source code</a></footer>
:::

When creating a link from an error summary at the top of the form, which input field do you link to? Set focus to the first element in the group. Combined with help and error texts, this yields the best result and the most efficient keyboard navigation pattern.

### Don't disable the submit button

It might seem helpful to disable a form's submit button until all of the input has passed validation. However, this can lead to more confusion and barriers than allowing the user to press the submit button and either preventing form submission or redisplaying the form with the appropriate error message.

When any button is marked with the `disabled` attribute, it becomes hidden from assistive technology. It isn't possible to use the <kbd>tab</kbd> key to navigate to a disabled button. People with cognitive, reading, or learning impairments are more likely to encounter barriers where they cannot submit the form because the submit button is disabled, yet they do not understand why not.

Our recommended approach is never to disable a form's submit button to try to enforce form validation. Display relevant error messages and manage form submissions appropriately by showing an alert or error summary explaining why the submitted form was rejected.

## Testing notes

### Test summary

When evaluating a web page for accessible form validation, add these checks to your usual testing process:

- For form fields that are required, check that they each have an indication (or text description) visible that communicates this.
- Using only the keyboard, check that you can submit the form with intentional errors and then navigate any feedback messages efficiently without using a mouse. Ensure that no keyboard traps prevent you from using the keyboard to navigate away from validation feedback.
- Using a screen reader, check that you can submit the form with intentional errors and then perceive any feedback messages clearly. You should be able to discern which form inputs are invalid and what the problem is, and you should be able to easily navigate to the input element to correct it.
When navigating across the form input elements, the screen reader should indicate if an input field is invalid. When the input is corrected, it should no longer indicate that it is invalid.

[^1]: According to the [WHATWG specification](https://html.spec.whatwg.org/multipage/input.html#when-number-is-not-appropriate) `type="text"` is probably the right choice in cases where you are not referring to an incremental numeric value, like a count of items in an order.
[^2]: For example, see the [a11ysupport.io test results](https://a11ysupport.io/tests/tech__html__input__input-number) for input type `number` for screen readers and voice control.
[^3]: See [Number Inputs aren't inclusive](https://technology.blog.gov.uk/2020/02/24/why-the-gov-uk-design-system-team-changed-the-input-type-for-numbers/), [Date Inputs not ready for use](https://www.hassellinclusion.com/blog/input-type-date-ready-for-use/), and [Search Inputs aren't as useful as originally thought](https://adrianroselli.com/2019/07/ignore-typesearch.html) for more details.
[^4]: The `radiogroup` role is intended for a group of `radio`-like inputs elements, where only one input in a group is to be selected at a time. It would not be valid for use with checkboxes.
[^5]: A [test conducted by A List Apart](https://alistapart.com/article/inline-validation-in-web-forms/) found that inline validation resulted in a 22% increase in success rates, a 31% increase in satisfaction rating, and a 42% decrease in completion times.
[^6]: "In testing, participants were often frustrated by overzealous inline validation suggesting they had made a mistake before they even had a chance to type the input correctly." [Usability Testing of Inline Form Validation: 31% Don't Have It, 4% Get It Wrong](https://baymard.com/blog/inline-form-validation) by Edward Scott, January 9, 2024.