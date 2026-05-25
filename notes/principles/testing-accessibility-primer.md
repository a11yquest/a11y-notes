---
title: An Accessibility Testing Primer
description: Effective accessibility testing improves user experience, increases visitor traffic, protects your positive brand image, improves legal compliance, and delivers better search engine results.
section: principles
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [ian]
  published: "2023-05-16"
  changes:
    "2024-02-25": Added section Prioritizing accessibility errors.
---

## First, validate

Validating the HTML of a web page is required to ensure it works for web browsers, assistive technologies, and search engines. This should always be "Step Zero" of any accessibility testing.

We understand that you may use a variety of frameworks or tech stacks to generate HTML, but at some point in your workflow, HTML, the Web's founding _lingua franca_, must be produced to be rendered by standard web browsers. This end product, the thing being shown to the user, is what you must validate.

Validation can easily be automated with the help of a variety of free tools, like those shown below:

- **[W3C Markup Validation Service](https://validator.w3.org/):** An online tool provided by the World Wide Web Consortium (W3C), which is the organization responsible for developing web standards. This tool checks your HTML code for correctness and provides suggestions for how to fix it. It can also check for accessibility and internationalization issues.
- **[HTML5 Outliner](https://chrome.google.com/webstore/detail/html5-outliner/afoibpobokebhgfnknfndkgemglggomo?hl=en):** A browser extension available for Chrome that analyzes the HTML code and generates an outline of the page's structure, making it easy to see the hierarchy of headings, sections, and other elements. This can be especially useful for ensuring accessibility and SEO.
- **[Web Developer Extension](https://chrome.google.com/webstore/detail/web-developer/bfbameneiokkgbdmiekhjnmfkcnldhhm):** A browser extension available for Chrome, Firefox, and Edge that provides a suite of tools for web development, including an HTML validator that can check the code for errors and provide suggestions for fixes.
- **Code Editor Extensions:** Extensions, such as [HTMLHint](https://marketplace.visualstudio.com/items?itemName=mkaufman.HTMLHint), available for Visual Studio Code, can be used to validate HTML syntax and highlight errors and warnings in real-time as you write code, providing suggestions for fixing issues.

## A note about WCAG

WCAG (Web Content Accessibility Guidelines) is a widely-recognized set of technical standards and guidelines developed by the World Wide Web Consortium (W3C) to help ensure that web content is accessible to people with disabilities. WCAG covers various essential topics, including alternative text for non-text content, keyboard accessibility, color contrast, and clear and straightforward language. 

By necessity, WCAG can only address the technical aspects of a web page, but in reality, there will always be a range of factors that affect a web page's accessibility performance. These include the user, the different states of the application, and the technical platform the application is running on. Passing any automated tests that use WCAG success criteria should only be considered a starting point; it does not ensure that the website will be accessible or usable in all, or even most, circumstances. Addressing these nuances will require human judgment: the experience and evaluation of a manual tester.

> "WCAG isn't the final word in making things accessible, but it is the baseline."
>
> -- Quoted from [Adrian Roselli](https://adrianroselli.com/)

Of course, having automated tests that check your web site using WCAG guidelines is a good idea; by definition, starting points are a good place to start, and automating tests so that manual testers can focus on what they're best at is a smart move. But basic manual tests for accessibility can and should be practiced by everyone involved when building any web page.

:icon[flag] Learn more about WCAG in our [What is WCAG?](/pro/guides/principles/wcag) Guide.

## Manual accessibility checks

Manual accessibility testing is a human-driven process requiring time, expertise, and resources, but it allows for a more nuanced testing strategy that will identify issues automated tests would miss.

### What pages should you check?

Manually checking every page of your website isn't necessary or a good use of your resources. So start by selecting what pages to include and exclude from your sample.

- **Components:** Test repeated components, for example a site navigation menu, in isolation. Then, test it integrated into a larger webpage as well.
- **Important pages:** Include critical and popular pages like the website homepage, section index pages, and the most highly trafficked sub-pages.
- **Complex pages:** Pages with interactive elements that facilitate user input or transactions: web forms, login screens, shopping features, etc. This includes pages that rely on players for media, such as animations, video, or audio.
- **Gateway pages:** Pages that feature critical navigation or authentication, such as site menus, log-in forms, entry gates, etc.
- **Compliance pages:** Any pages required for legal or regulatory compliance, such as data protection, privacy, cookie notices, terms of service, or legal disclaimers.
- **Business-critical pages:** Pages considered essential to the website's core business or organizational purpose: contact pages, e-commerce features, registration forms, marketing information, core content, etc.

It's worth choosing a random sample from a pool of these pages to test regularly if you can't afford the resources to test every page. It's better to test a few representative pages than none at all.

### A checklist for basic manual accessibility testing

- **Review your web page with keyboard-only navigation:** Try navigating your website with a keyboard only, using no mouse or other pointing device. This can help you identify keyboard accessibility issues, such as links or buttons that can't be reached or activated with the keyboard alone.
- **Try your web page on a mobile device:** Using only touchscreen interactions, it should be possible to use all core features and access all core content. Ensure you don't require complex gestures: operating the web page using only one finger, for example, should be possible.
- **Check color contrast:** Ensure the color contrast between the text and the background is sufficient. You can use online tools such as [WebAIM's Color Contrast Checker](https://webaim.org/resources/contrastchecker/) to check the contrast ratio.
- **Use descriptive text for links and images:** Ensure that all links, form labels, and non-decorative images have descriptive text or alt text that conveys the appropriate meaning or purpose to users who cannot see them. This helps screen readers and other assistive technology users understand your website's content.
- **Use clear and straightforward language:** This will make it easier for users with reading or cognitive disabilities to understand the content. Avoid jargon, abbreviations, and complex sentence structures.
- **Ensure video and audio content is accessible:** Provide captions, transcripts, and audio descriptions for all video and audio content to make it accessible to users who cannot see or hear such content. Unless a web page's _only_ point is to watch or listen to audio or video, don't auto-play these media and allow the user to pause or disable them easily.
- **Build pages to be at least usable when JavaScript and stylesheets are disabled:** Following a practice of progressive enhancement will ensure that the broadest possible range of assistive technologies will function for disabled users.
- **Don't rely only on color or graphics to communicate content:** When activating High Contrast Mode and disabling images, you can understand how a web page will be experienced by users who cannot perceive color or images. Can the meaning of the web page's core content still be perceived and understood?
- **Review page title and headings for understanding:** A clear, logical, and hierarchical outline of text content on your web page is critical for many disabled users who rely on assistive technology or other tools to navigate content according to its organization.

## Options for automated testing

- **Browser extensions:** These are convenient tools for quick automated checks. Options include: [Siteimprove](https://www.siteimprove.com/integrations/browser-extensions/), [HTML CodeSniffer](https://squizlabs.github.io/HTML_CodeSniffer/), [Deque axe devtools](https://chrome.google.com/webstore/detail/axe/lhdoppojpmngadmnindnejefpokejbdd?hl=en-US), [Lighthouse](https://chrome.google.com/webstore/detail/lighthouse/blipmdconlkpinefehnmjammfjpmpbjk?hl=en), [Accessibility Insights](https://accessibilityinsights.io/downloads/), or [WAVE](http://wave.webaim.org/extension/).
- **Built-in browser tools:** Try browser extensions like the [Accessibility Inspector for Mozilla Firefox](https://developer.mozilla.org/en-US/docs/Tools/Accessibility_inspector) and the [accessibility features in Chrome DevTools](https://developers.google.com/web/tools/chrome-devtools/accessibility/reference).
- **Build tools:** These add another layer of automated testing to your process: [axe-core](https://github.com/dequelabs/axe-core), [jsx-a11y](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y), [Lighthouse](https://github.com/GoogleChrome/lighthouse/blob/master/docs/readme.md#using-programmatically), or [AccessLint](https://accesslint.com/).

> [!WARNING]
> Avoid relying too heavily on an automatically generated "score" to rate your accessibility performance. Good accessibility is measured in outcomes, not points. Knowing that you've passed 100% of your automated tests is of little value if users are still excluded from accessing your content. Treat these tests as tools, not targets.

## Testing with a screen reader

Ultimately, to measure your web page's performance when used with a screen reader, you must engage a person who can use your web page with a screen reader. This doesn't necessarily need to be a screen reader _power-user_; as with any group of people, proficiency varies among assistive technology users. Screen reader users accumulate expertise over time and develop personal patterns and habits that improve efficiency. 

Activating screen reader software for testing without any knowledge or experience in its use can be counterproductive. If you're inexperienced with screen readers, training yourself or a few people on your team to build this skill is worth it. Each screen reader software has its idiosyncrasies for configuration, integration with web browsers, and keyboard-combination or gesture-based shortcuts.

When testing, it makes sense to include the most-used screen readers. The most popular screen readers (in order) are:

- **JAWS:** Job Access With Speech is the oldest, most popular screen reader today. [^2] Like NVDA, it's designed to work on the Windows operating system. While not free, users generally report that JAWS is highly configurable (including support for custom scripted behaviors) to allow users to customize their experience and integrate easily with Windows software.
- **NVDA:** NonVisual Desktop Access is another popular screen reader designed to work with Windows. Unlike JAWS, NVDA is open-source and free. Users generally report that NVDA is practical and provides all the basic needed features with add-ons available.
- **VoiceOver:** Apple's built-in screen reader reads text on a MacOS or iOS device, including web pages and documents.
- **Other options:** Windows Narrator, Window-Eyes, Android TalkBack, ChromeVox, Orca (Linux).

> [!NOTE]
> Since the top two popular screen readers only run on Windows OS, you might face a challenge testing with these if you only have access to a Mac- or Linux-based machine. We suggest looking into options, such as purchasing a cheap secondhand Windows laptop or using Virtualization software like [Parallels Desktop](https://www.parallels.com/), [VMware Fusion](https://www.vmware.com/products/fusion.html), or [VirtualBox](https://www.virtualbox.org/). For corporate or ongoing projects, consider using a cloud-based virtual machine subscription like [AWS Workspace](https://docs.aws.amazon.com/workspaces/latest/adminguide/getting-started.html).

It's worth pointing out that while most people associate screen reader software with speech synthesis, it is only part of a more complex process of interpreting digital content for users. In the case of a web page, this will include the operating system and web browser software that provides the content, the screen reader then makes that content available as text, and text-to-speech software that translates that text into a synthesized voice. However, not every screen reader user can hear speech; it is estimated that there are approximately 160 million deafblind people worldwide. [^3] These users are more likely to use another type of text interpretation, such as a Braille display. [^4]

## Testing with voice control

Voice control users navigate and interact with a web page by giving voice commands to assistive software like Dragon Naturally Speaking or Apple Voice Control. These users can move a visible focus point around a screen and click, select, or edit content by saying the accessible name of the elements they wish to interact with. This, however, is only possible if the accessible names of those elements are visible.

> [!NOTE]
> Voice control users can also identify web page elements using a numbered overlay or by dividing the screen into progressively smaller grids. These alternatives can be slower and more arduous, so you should always strive to keep the accessible name of web page elements visible (or obvious to guess) for users who need or prefer to use them.

### A minimum assistive technology test matrix:

These combinations are based on the WebAIM survey of disabled users and assistive technologies. [^6] You should adjust this if needed to address specific issues or demographics for your website.

- **JAWS screen reader:** Test with the latest Chrome and Edge browsers on Windows.
- **NVDA screen reader:** Test with the latest Chrome, Firefox, and Edge browsers on Windows.
- **VoiceOver screen reader:** Test with the latest Chrome and Safari browsers on Mac OSX and the latest Mobile Safari on iOS.
- **TalkBack screen reader:** Test with the latest Chrome, Firefox, and Edge browsers on Android.
- **Voice control:** Use Dragon Naturally Speaking on Windows to test with the latest Chrome and Edge. Use Apple Voice Control with the latest Chrome and Safari on MacOS desktop and Mobile Safari on iOS.
- **ZoomText:** Test with the latest Chrome and Edge browsers on Windows.

## Prioritizing accessibility errors

When resources are limited, the practical reality is that not every accessibility error can be fixed with the same priority. With that understanding, it can be useful to indicate which errors should be addressed most urgently by categorizing each error based on its severity and impact on users.

### Showstopper errors

These errors may result in actual harm to users if they are not fixed. Use this category for errors that:

- Could cause seizures, migraines, nausea, stress, or other harmful or uncomfortable physical symptoms.
- These errors may be mitigated by gating the content behind a clear warning, communicated in the same format as the potentially harmful content itself, that explains the risk. Be aware that this is not a perfect solution however because some users may not be aware that they are susceptible to potential harm.
- The same content or utility must be made available in an alternative format (as per _Urgent priority errors_, below).
- Always must be fixed before a release is signed off.

An example of a showstopper error is one where, without warning, a video opens with a high-contrast strobe flashing effect.

### Urgent priority errors

These errors are serious and should be given urgent priority. Use this category for errors that:

- Prevent disabled users from accessing, perceiving, or using the **core content** (defined as the overall purpose of the content; the reason it exists).
- May be mitigated, but not necessarily resolved (see _Medium priority errors_, below), if a comparable experience is made available in a different way.
- Must be fixed or mitigated before a release is signed off. A competing urgent priority, such as a legal mandate to publish, may dictate content must at least partly be released with errors for a short time.

An example of a urgent priority error is one where text or interactive controls cannot be reached or operated using only the keyboard.

### Medium priority errors

These errors are important and should be given moderate priority. Use this category for errors that:

- Result in an experience that creates a more difficult, time-consuming, or annoying experience for disabled users to access, perceive, or use the core content or supplementary content.
- Should be prioritized to fix as soon as possible.

An example of a medium priority error is one where a user who navigates by keyboard must press the <kbd>tab</kbd> and <kbd>enter</kbd> keys multiple time to advance content within a carousel interface; ideally they should only have to press one key.

## Checkpoints for the Tester

- Ensure the web page passes HTML validation.
- As a minimum, aim for compliance with WCAG 2.1 level AA. Ensure you are testing that all core content and functionality are perceivable, operable, understandable, and robust. [^5]
- Develop and document a plan for sampling web pages to test manually that maximizes test resources and provides the most benefit to users.
- Define user testing profiles that include disabilities that affect vision, hearing, mobility, and cognitive/understanding. Consider that these classes of disability may occur to greater or lesser degrees in individuals, from slight to severe; some will be temporary or based on situations, and some users will be disabled in multiple ways.
- If possible, design your plan for accessibility testing from the start. Don't wait until the code is complete to check its accessibility!
- Work with designers, developers, and testers to apply the appropriate automated testing checks throughout the workflow.
- Ensure manual testers can access the most common assistive technologies and any training necessary to use them effectively.

[^2]: A [2021 survey of Screen Reader Users by WebAim](https://webaim.org/projects/screenreadersurvey9/) found that 53.7% used JAWS, and 30.7% used NVDA. 6.5% of respondents used VoiceOver.
[^3]: Statistics cited by the [Sense International](https://www.senseinternational.org.uk/our-work/understanding-deafblindness/) organization: "Research has shown that 0.2% of the world's population is living with severe deafblindness. A further 2% of people worldwide live with milder forms of deafblindness."
[^4]: See [this demonstration of refreshable Braille display](https://www.youtube.com/shorts/Gug23VRlsGg) on Youtube.
[^5]: The [_WCAG 2.1 Quick Ref_](https://www.w3.org/WAI/WCAG21/quickref/) lists specific checkpoints for each type of accessibility requirement.
[^6]: [_WebAIM Screen Reader User Survey #9 Results_](https://webaim.org/projects/screenreadersurvey9/)