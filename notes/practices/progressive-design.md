---
title: Progressive Enhancement and Responsive Design
description: Progressive enhancement ensures that users can use the widest possible array of devices and software while the core purpose of the web page is still usable and understandable.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [ian]
  published: "2024-02-03"
  changes:
    "2024-02-24": Based on reviewer feedback, added clarification to statement about browser zoom and non-relative CSS units.
---

## Introduction

Progressive enhancement and responsive design help to ensure that all users can access and use your website. Using these techniques helps to remove barriers for people who use assistive technology like screen readers or those who browse on various devices like smartphones and tablets.

## Designer notes

### Robustness

Accessibility demands robustness. Content cannot be fully accessible unless a comparable experience can be accessed by all users, regardless of the software or devices they are using. Web standards exist to facilitate robustness, and assistive technologies depend on compliant code to understand your site's content. Without it, you inadvertently exclude portions of your audience.

> Content must be robust enough to be interpreted reliably by various user agents, including assistive technologies.
>
> -- [Introduction to Understanding WCAG 2.0](https://www.w3.org/TR/UNDERSTANDING-WCAG20/intro.html#introduction-fourprincs-head)

Be accountable for learning the basic specifications of your craft, like HTML, CSS, WAI-ARIA, and JavaScript. This will help you know what is possible and accessible early in the design and development phases.

Don't assume your web page will work for everyone because it works on _your_ device and browser. Test your website on various browsers, devices, and assistive technologies:

- **Different browsers:** Test your website on a range of different browsers, including both popular and older browsers that may still be in use.
- **Different devices:** View your website on a variety of devices, including desktops, laptops, tablets, smartphones, and smart TVs.
- **Assistive Technology:** Access your website using assistive technologies like screen readers, switch controllers, and keyboard navigation.

### Progressive enhancement

Applying progressive enhancement practices will make your web page more resilient and inclusive.

Not every user will have fast connectivity, a powerful device, or the latest software. Sometimes, features may be turned off by a user deliberately. You should assume they have a good reason for doing so, but not every user has a choice. For example, they may be using a computer they don't maintain or control at an office, care facility, or library, which blocks some types of content. Or they may be in an area or situation where they are forced to use very limited or degraded network access, like on a bus, at a café, or in a remote location.

### Core purpose

The defined core purpose of each web page helps identify which parts must be accessible across different devices and technologies. The core content refers to the key information, features, or functionality that fulfills the main purpose of that page or document.

A robust website or application should rely on as few external dependencies as possible to function properly. The absolute minimum dependencies for a website should be:

- **An internet connection:** A minimal internet connection is initially necessary, but you should minimize the connectivity required after the page is loaded and displayed.
- **Ability to render HTML:** Every web browser needs to be able to parse and render HTML code. This is the core language of the web.

Beyond those two baseline requirements, a robust site should aim to deliver its core purpose with as few other requirements as possible:

- Don't require certain browsers, plugins, extensions, or other specialized software.
- Don't exclude operating systems, devices, or screen sizes.
- Use CSS and JavaScript to enhance content. The core purpose of a webpage should still be accessible without these.
- Minimize reliance on cookies or local storage. These could be restricted or disabled.

> [!CAUTION]
> Users who live or work in countries with extensive internet monitoring and censorship have many valid reasons for disabling or limiting anything that could reveal their digital activities or allow authoritarian surveillance. When you require technology that could be used for tracking and monitoring, consider the range of vulnerable people that may be excluded from your content.

## Developer notes

### Don't forget the doctype

Use a [W3C recommended Doctype](http://www.w3.org/QA/2002/04/valid-dtd-list.html) on all HTML documents and validate against that doctype.

```html
<!DOCTYPE html>
<html lang="en-US">
```

### Stick to standards

When possible, use standard web UI controls. HTML elements like `<input>` and `<button>` come with built-in accessibility features already understood by assistive technologies like screen readers.

This includes:

- Announcing the control's role and name.
- Conveying the control's state (e.g., "selected," "checked").
- Allowing the control to be navigated and operated using a keyboard.

Custom controls must explicitly add these accessibility features using ARIA attributes or JavaScript. Getting these things wrong is a frequent source of inaccessibility.

> [!CAUTION]
> The flipside of HTML standards is browser support. It is important to remember that browser makers, and in the case of disabled users, makers of assistive technology, will ultimately determine whether or not any standard works for the user. If you are using a new HTML tag or browser technology that is not yet universally supported, provide fallback options for users who have older browsers or devices.

An important part of standards is the use of semantic HTML. Avoid using generic elements, such as `<div>` and `<span>`, when more appropriate semantic HTML elements exist. For example, use the `<h1>` tag for the main heading on your page and the `<p>` tag for paragraphs. HTML elements like `<nav>`, `<article>`, and `<section>` provide structural information that screen readers can use.

### Let the user decide

The `user-scalable` attribute in the `<meta name="viewport">` tag controls whether users can zoom in and out on a mobile web page. Setting `user-scalable=no` can cause accessibility problems for users with low vision who rely on the ability to scale the web page content to make it easier to see.

The following example shows a value of `yes`, meaning the users can zoom in and out.

```html
<meta name="viewport" content="user-scalable=yes" />
```

Defining a `maximum-scale` of at least `2.0` is acceptable if you need to set a reasonable maximum upper limit.

```html
<meta name="viewport" content="maximum-scale=2.0" />
```

### Coding in proportions

Responsive design should allow users to adjust the content size to suit their needs. Be careful not to use the `px` unit in cases where the user may need to scale the content. Fixed units of measurement, like `px`, `cm`, `mm`, `in`, `pt`, and `pc`, will scale with browser zoom, but won't be effected by, for example, the user setting a large base font size on the body element.

Proportional CSS units, such as `em` and `rem`, are _relative_ units of measurement, which means that their size is relative to the size of the parent element or the document's root element. This allows users to scale text and other elements to a size that is comfortable to read.

### Don't count on `<noscript>`

Some web pages use a  `<noscript>` HTML tag to define alternative content for web browsers where JavaScript has been turned off. Research done by Gov.UK showed that a significant portion of users who could not run JavaScript did not have JavaScript turned off. In other words, JavaScript was turned on but didn't run for another reason. This matters because a web browser will only show `<noscript>` content in the specific case that JavaScript was turned off. When JavaScript doesn't run for another reason, the user will not see the content that requires JavaScript, nor will they see any `<noscript>` alternative content.

Using an intercepting proxy browser extension, a tester can block `.js` requests without disabling JavaScript in the browser. This is often a more realistic way to test how a web page will hold up without JavaScript.

### Reacting to a no-JavaScript context

If you are implementing a web component to present content, where that content must be readable regardless of whether the user has JavaScript available, start by building the content as it should appear without JavaScript. Then, add any implementation that relies on JavaScript so that it enhances that web component.

You don't need to rely on the `<noscript>` element for this. Our recommended approach is to use `classname` and CSS. Start with the assumption that JavaScript is unavailable by setting the `no-js` class on the root element within the HTML source code.

Then use JavaScript to change the `no-js` to `js`. Logically, this change could only happen if JavaScript were turned on and running.

```html
<!DOCTYPE html>
  <html lang="en" class="no-js">
    <script>
      document.documentElement.classList.replace('no-js', 'js');
    </script>
  <head>
```

With this in place, you can use CSS rules to hide any scaffolding HTML that would only be useful in a JavaScript-enabled context.

```css
.no-js .button-that-only-does-js-things {
  display: none;
}
```

## Testing notes

Having an array of physical devices is ideal for testing. Still, you can also use tools like the Chrome Browser DevTools and apply the [Device Mode settings](https://developer.chrome.com/docs/devtools/device-mode/) to approximate the web page under test on a range of devices, from mobiles to tablets and desktops. You can even simulate device input for touch, geo-location, and orientation.

### Test summary

When evaluating a web page for accessibility regarding progressive enhancement, add these checks to your usual testing process:

- When the text size is modified to 200% of its default size in the browser settings, all web page text must still be visible and readable.
- When the page zoom is increased to 200% in the browser, all text on the web page increases proportionally.
- In DevTools, with the browser CPU and Network Throttle simulator set to their most degraded settings, is the page's core purpose still delivered?
- In DevTools, when the browser has its Device Mode simulator set to the smallest available device screen, is the page's core purpose still delivered?

### Continuous checks

Standards compliance and device compatibility require ongoing and continuous checks. Incorporate validation into code reviews. Set site-wide conventions and rules. Review and update these processes regularly as standards evolve.

- Create a device compatibility matrix that lists all the devices and browsers your website needs to be compatible with.
- Validate each webpage using a service such as the [W3C Markup Validation Service](https://validator.w3.org/) tool, aiming for no errors.
- Integrate device compatibility testing into your development and testing workflow. This means testing your website on various devices and browsers at each stage of the development process.
- Use a continuous integration (CI)/continuous delivery (CD) pipeline to automate your device compatibility testing. This will help you to catch and fix compatibility issues early on.
