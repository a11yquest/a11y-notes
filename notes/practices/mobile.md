---
title: Mobile Accessibility
description: Disabled people use mobiles too! Here's how to create accessible interfaces for mobile devices.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    reviewer: [gareth]
  published: "2024-05-14"
  changes:
    "2024-06-03": Based on review, added links to Apple and Android design guidelines.
    "2024-05-31": Added link to related Multimodal Guide.
---

## Introduction

Mobile devices make up, on average, 60% of all global internet traffic. [^6] This trend applies to disabled users too. For example, a recent survey showed that over 90% of users who use a screen reader also use mobile devices. [^4]

## Designer notes

Accessibility considerations for mobile web apps, native apps, and hybrid apps are the same as those for web apps on traditional computers. However, mobile devices do present their own set of challenges. Barriers like crowded layouts on small screens, hard-to-read content in bright sunlight, and media playing without sound [^8] are more likely on mobile devices. This makes accessibility criteria like adequate touch target sizes, good color contrast, and readable video captions even more important when designing for mobiles.

### WCAG still applies

The Web Content Accessibility Guidelines (WCAG) were created with desktop web browsers in mind, but their criteria can be applied to any digital interface, including mobile apps, digital TVs, kiosks, etcetera.

While there are no separate WCAG guidelines for mobiles, [^5] the most recent versions have introduced several criteria that address issues relevant to these platforms, including simplified touch gestures, responsive layout, changing orientation, and text spacing on small screens.

Laws and regulations for accessibility that refer to WCAG apply the same criteria to websites viewed on a desktop or mobile. Many also explicitly mention mobile apps. For instance, the European Accessibility Act (EAA) was written to apply to devices as varied as automated teller machines (ATMs), ticketing machines, check-in kiosks, interactive information kiosks, and e-readers.

:icon[flag] To learn more about the  European Accessibility Act, see our [Accessibility and the Law Guide](/guides/principles/accessibility-and-the-law#the-european-accessibility-act-(eaa)).

### Responsive design

Mobile screen sizes vary tremendously from compact handheld phones to large high-resolution tablets. [^7] Responsive layouts with adaptive components that resize and reflow and flexible, legible text sizes are crucial to preventing barriers for many users.

:::figure
<picture style="max-width: 26rem; border: 1px solid #999; border-radius: 8px; display: flex; margin: auto; overflow: hidden;">
  <source srcset="/static/img/guides/mobile/responsive.webp" type="image/webp">
  <img src="/static/img/guides/mobile/responsive.jpg" alt="A BBC Weather page showing Worcester's rainy conditions and forecast. A side-by-side comparison of the responsive layout when the display is similar to a tablet versus a mobile phone.">
</picture>

-- Even complex layouts can be designed to adapt to different viewports, such as this BBC Weather forecast that includes a form, a map, a table, and sliding content. The left example corresponds to the dimensions of a typical tablet while the right example is more like a mobile phone.
:::

#### Resize, reflow, zoom, and magnification

Unlike a printed page, users expect a certain amount of control to adjust the basic presentation of how information is displayed on digital screens. This may be for various reasons -- some require larger text due to vision impairments, some prefer smaller, denser text to minimize scrolling.

Resizing content will necessarily cause the layout to reflow as lines rewrap and elements grow or shrink in response. How this reflow happens depends on the type of resize:

- **Text resize:** This involves increasing (or decreasing) the font size of text content on a web page without scaling the size of non-text elements like images and videos. This will likely result in layout reflow.
- **Page zoom:** Involves scaling all elements on the entire web page, including text, images, videos, and layout elements, by the same factor. You can try this in popular browsers by pressing <kbd>ctrl</kbd> (or <kbd>command</kbd>) and the <kbd>+</kbd> or <kbd>-</kbd> keys or using the pinch-to-zoom gesture on touchscreen devices. This will result in layout reflow.
- **Screen magnification:** This involves using assistive technologies or operating system features to enlarge the display of pixels within a portion of the screen (as if looking through a magnifying lens). Examples include Android _Magnification_ or MacOS _Zoom_. This does **not** result in layout reflow.

The [WCAG criteria for Resize Text (Level AA)](https://www.w3.org/WAI/WCAG21/Understanding/resize-text) requires that all text on a web page should be resizable (using Page Zoom, for example), up to 200%, without any loss of content or functionality. The exceptions are captions (displayed on videos, for example) and images of text.

The [WCAG criteria for Reflow (Level AA)](https://www.w3.org/WAI/WCAG21/Understanding/reflow.html) requires that content reflow on smaller screens web content so that it can still be presented without causing any loss of information, functionality, and so that it does not require both horizontal and vertical scrolling. The only exceptions are for content requiring two-dimensional scrolling, such as large maps, diagrams, games, magnified images, and large data tables.

Screen magnification can be accommodated by positioning important information like error messages and pop-ups near to the relevant controls that triggered them; users may only be able to see a small portion of the screen at a time when using a screen magnifier.

### Touch targets

Design touch targets (the interactive areas of buttons, links, etc.) that are large enough for precise interaction with fingers or assistive devices. Individuals with disabilities affecting fine motor skills or dexterity, such as tremors or limited muscle control, benefit from larger touch targets that are easier to tap accurately. Provide sufficient spacing between interactive elements to help users avoid accidentally tapping nearby elements.

### Gestures and interactions

Interfaces that rely on tilting, shaking, precise dragging, or multi-finger gestures can be inaccessible for users with impaired dexterity. However, all users occasionally experience situational impairments, such as holding a child or standing on a crowded bus, where precise touch interactions become a challenge. Providing simplified alternatives like a one-click button helps reduce these barriers.

:icon[flag] To learn more about supporting different input modes, see our [Multimodal Guide](/pro/guides/practices/multimodal).

### Color and contrast

Color choice and contrast ratios impact readability, especially in bright sunlight. While mobile platforms offer accessibility display filters, text with sufficient color contrast ensures a good baseline legibility. Provide alternatives to color alone for conveying information, an accommodation that will also benefit users with reduced color perception.

### Dynamic text sizing

Dynamic text sizing options, such as [Dynamic Type on iOS](https://developer.apple.com/documentation/uikit/uifont/scaling_fonts_automatically/) and [text scaling on Android](https://support.google.com/accessibility/android/answer/12159181?hl=en-GB), allow users to adjust the size of text content displayed in apps according to their visual needs and preferences. However, this system-wide setting only affects the appearance of text in apps if they use font sizes specified in relative (or scalable) units.

### Screen readers on mobiles

People who use screen readers commonly use them on mobile devices, the most popular being VoiceOver for Apple devices and TalkBack for Android devices. [^1]

- **Touch gestures:** Unlike desktop computers, where screen reader users are likely to navigate with a keyboard, mobile screen readers are much more likely to use touchscreen gestures. Users can swipe, tap, and double or triple-tap in specific ways to navigate the screen and interact with onscreen controls. [^3]
- **Explore by touch:** Users can switch their screen reader into "explore by touch" mode as a supplementary technique for navigating to elements on a mobile screen. This will cause the screen reader to announce the elements under the user's fingertip as they drag it around the screen.

#### Other accessible interfaces on mobiles

- **Speech input:** Dictation can be much more efficient for blind users than typing. Voice assistants such as Siri and Google Assistant allow for hands-free queries via spoken commands.
- **Braille output:** Some people may use a refreshable Braille display in conjunction with the speech output (TalkBack braille keyboard). This provides a tactile representation of the on-screen content for those who read Braille.
- **Enlarged text sizes:** Low-vision users frequently increased the text size as their primary way to magnify digital content and also adjusted the viewing distance by moving closer to the display. [^2]
- **Screen magnifiers:** Mobile devices have built-in screen magnification features like Zoom on Apple iOS and Magnification on Android.

:::figure
<picture style="max-width: 12rem; border: 1px solid #999; border-radius: 8px; display: flex; margin: auto; overflow: hidden;">
  <source srcset="/static/img/guides/mobile/magnifier.webp" type="image/webp">
  <img src="/static/img/guides/mobile/magnifier.jpg" alt="A New York Times news screen, with a square outline frame representing the iOS Zoom feature. The framed content is magnified to about three times its default scale. The visible text describes an article about a multi-talented chef and a headline that reads What's More Fun Than Poking Fun at Fashion?">
</picture>

-- The iOS Zoom feature increases the magnification of any screen content within a draggable square-shaped region. Users can control the magnification level and apply filters if they wish.
:::

### Follow interface conventions

The two most popular mobile operating system (OS) makers publish guidelines on how to create usable and consistent interface designs: the [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) and the [Android Core App Quality Guidelines](https://developer.android.com/quality/user-experience).

Users already familiar with the Apple or Android ecosystem will find these interface designs intuitive, reducing the cognitive and learning load while benefiting from the extensive accessibility research and testing these guidelines incorporate.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for mobile interfaces has defined:

- Sufficient touch target sizes to meet the minimum requirements of 44x44 points for Apple and 48x48 dp for Android.
- How will the design scale to support dynamic type (iOS) or font scaling (Android)? Include specifics on how text should reflow within the interface to maintain readability and usability at different text sizes.
- Any custom gestures used within the app, and what alternatives will be provided for users who cannot perform those gestures.

## Developer notes

When building mobile apps, developers must consider platform-specific accessibility features and how they are interpreted by assistive technology like VoiceOver (iOS) and TalkBack (Android). The knowledge and skillset required for this are specialized, but many of the functional criteria we describe in our guides will apply equally to web pages and mobile apps.

This section highlights some of the most common issues we see when auditing online content for mobiles.

### Don't disable scaling

Disabling scaling might seem like a way to assert control over how your web content is laid out, but it will make content inaccessible for users who rely on screen zoom.

```html
<!-- don't do this -->
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">

<!-- do this -->
<meta name="viewport" content="width=device-width, initial-scale=1">
```

This is such an anti-pattern that many browsers, for example, iOS Safari, will ignore `user-scalable=no` and `maximum-scale=1` attributes in an HTML `<meta>` tag. If you must use the `maximum-scale` parameter, ensure it is not less than `2` (meaning up to 200%); never set the `user-scalable` attribute to `no`.

### Use relative units

Relative CSS units like `em`, `rem`, `ch`, and `%` scale proportionally based on the webpage's default font size. Browsers translate these relative unit values into pixels while considering the browser's default and the user's settings and overrides. A non-relative CSS unit, like `px`, locks a size at that specific value regardless.

Using relative CSS units for font sizes, padding, margins, and layout elements allows them to scale together and in proportion to the browser's default size.

#### How wide is an M? How high is an x?

The CSS `em` unit is so-called because, in typography, it originally referred to the size of the uppercase letter "M" in whatever typeface is used. In CSS, it equates to whatever the font size of the parent element is. Be aware that this effect is cumulative: the result depends on _all_ the ancestor elements since each measurement is relative to its previous parents.

> [!NOTE]
> Like `em`, the CSS `ch` and `ex` units are relative to the character's size in whatever typeface is used. The `ch` unit corresponds to the width of the `0` (zero) character. The `ex` unit originally referred to the lowercase letter "x" height. In CSS, an `ex` is one half of an `em`.

By contrast, the CSS `rem` unit refers to the "root em," meaning that while it is still relative, it is only relative to the `em` unit of the document's root element, usually the `<html>` element. Changing the size of any non-root parent elements _will_ affect the size of an `em`, but not a `rem`. There is no official standard, but by convention, most web browsers default to a root size of `16px`.

```css
/* The root font size usually defaults to 16px */

body {
  /* so this is equivalent to 18px */
  font-size: 1.125rem;
}

h1 {
  /* equivalent to 32px */
  font-size: 1.5rem;
}

p {
  /* equivalent to 16px */
  font-size: 1rem;
}
```

The beauty of relative units is that if the user modifies the root element (perhaps using a browser extension or their browser settings), any element using these units will automatically scale proportionally together.

```css
:root {
  /* equivalent to 24px */
  font-size: 150%;
}

body {
  /* so this is equivalent to 27px */
  font-size: 1.125rem;
}

h1 {
  /* equivalent to 36px */
  font-size: 1.5rem;
}
```

### Dynamic text sizing

Dynamic Text is a feature introduced in iOS 7 that allows users to configure a global setting to adjust the text size used in apps. Users can specify a preference for increased (or decreased) text size system-wide. Go to the iOS _Settings_ app and choose _Accessibility › Display & Text Size › Larger Text_. Apps that support Dynamic Text can then scale the text they display accordingly. This is particularly useful for apps that display large amounts of text, such as digital newspapers and magazines, e-books, news feed readers, or e-commerce apps.

Using Swift, set the `adjustsFontForContentSizeCategory` property to `true` for any UI elements that should scale their font size dynamically. This allows the element to respond to changes in the user's preferred text size.

```js
titleLabel.font = UIFont.preferredFont(forTextStyle: .largeTitle)
titleLabel.adjustsFontForContentSizeCategory = true
```

:icon[flag] To learn more about supporting Dynamic Text on web pages, see our [Resize and Zoom Guide](/pro/guides/practices/resize-and-zoom#responding-to-accessibility-text-size-settings).

### Other mobile accessibility gotchas

- **Semantic HTML:** Prefer semantic elements (either HTML or platform native) for composing content.
- **Labels:** Label form fields, buttons, and interactive elements with short and descriptive names.
- **Keyboard navigation:** It is not uncommon for people to attach a Bluetooth keyboard to touchscreen devices, including mobile phones and tablets. In many cases, assistive technology such as a switch device will emulate a keyboard, so supporting and testing with a keyboard is still required on mobile apps. Ensure all interactive elements are accessible using only a keyboard and include visible focus indicators.
- **Text alternatives:** Provide text alternatives (captions, transcripts) for audio and video content. If your app allows people to upload images or video, ensure that the contributor is able and encouraged (required?) to include alternative text descriptions.
- **Progressive enhancement:** Implement progressive enhancement techniques to ensure core functionality is available even with limited JavaScript support. Offer simplified fallback options for users with older devices or limited capabilities.

### Going further

Each of the most popular frameworks for building mobile apps has its APIs for building and managing accessibility features. While an exhaustive list is beyond the scope of this guide, we sampled several to illustrate the range of different APIs developers need to become familiar with when delivering accessible interfaces on mobile.

- **Flutter:** An open-source Google UI SDK, Flutter is used to build natively compiled mobile, web, and desktop apps using the Dart programming language.
  * Flutter has a class called `SemanticsNode`, which provides semantic nodes in the UI tree for annotating widgets with information like labels, hints, and traits.
  * The `Semantics` widget can add semantic data to parts of the UI.
  * The `AccessibilityBridge` class in Flutter enables querying and interacting with platform accessibility services, such as VoiceOver on iOS and TalkBack on Android.
- **React Native:** A Facebook-created open-source framework for building mobile applications for iOS and Android using JavaScript and React.
  * React Native provides built-in accessibility APIs, such as the `AccessibilityInfo` API to test if a screen reader is enabled and the `AccessibilityEvent` API to subscribe to accessibility events.
  * The `accessible` prop can make a component accessible, and `accessibilityLabel` provides a label for screen readers.
  * Developers can use `accessibilityRole` to indicate a component's purpose and `accessibilityState` to change its accessibility state.
- **Xamarin:** A Microsoft-owned framework for creating applications in C# targeting all platforms, including iOS, Android, and Windows.
  * Xamarin.Forms has built-in accessibility support with `AutomationProperties` and `SemanticsProperties`.
  * Xamarin.iOS integrates with iOS accessibility APIs such as `UIAccessibilityTraits`, `isAccessibilityElement`, and `accessibilityLabel`.
  * Xamarin.Android utilizes its accessibility APIs, such as `ContentDescription`, `ImportantForAccessibility`, and `FocusableInTouchMode`.
- **SwiftUI:** An Apple framework developed for building user interfaces across all Apple platforms, including iOS, iPadOS, macOS, tvOS, and watchOS, using the Swift programming language.
  * SwiftUI has built-in accessibility support with modifiers like `accessibilityLabel`, `accessibilityValue`, `accessibilityHint`, and `accessibilityAddTraits`.
  * Developers can use `AccessibilityNode` to represent the accessibility node hierarchy.

## Testing notes

### Testing tools for mobile apps

A wide range of tools are designed to improve the accessibility testing of native mobile apps. We've listed a few below, but your specific testing process may require other tools.

- **Accessibility Inspector in Xcode:** An XCode [tool from Apple](https://developer.apple.com/documentation/accessibility/accessibility-inspector) that allows you to inspect, query, and test the accessibility of elements in your app. Use it to run an [accessibility audit on your app](https://developer.apple.com/videos/play/wwdc2023/10035/) for issues like clipped text, unlabeled elements, and insufficient text size or color contrast. Open Xcode and choose _Xcode › Open Developer Tool › Accessibility Inspector_. The inspector provides raw accessibility data to help debug accessibility problems, supplementing other testing methods.
- **XCTest and Accessibility for UIKit:** [XCTest](https://developer.apple.com/documentation/xctest) is an Apple framework for writing unit tests for Xcode projects. [UIKit](https://developer.apple.com/documentation/uikit/accessibility_for_uikit) provides various features for building apps, including accessibility information about views and controls in an app's user interface. Used together, these can provide a foundation for writing unit-level accessibility tests.
- **Android Ally:** A [third-party tool for accessibility testing on Adroid](https://plugins.jetbrains.com/plugin/23902-android-ally). It's an Android Studio/IntelliJ plugin that adds a pane with various TalkBack actions, such as showing a menu, swiping, or navigating back.  
- **Flutter's Accessibility Guideline API:** [Flutter's Accessibility Guideline API](https://api.flutter.dev/flutter/flutter_test/AccessibilityGuideline-class.html) can be used to check if your app's UI meets Flutter's accessibility recommendations. These can be applied to iOS, Android, or web-based apps.
- **Playbook Accessibility Snapshot:** This is an extension to Playbook that uses [AccessibilitySnapshot](https://github.com/cashapp/AccessibilitySnapshot), an open-source, Apache-licensed framework, to produce snapshots with information about the app's accessibility hierarchy, such as activation points and labels. This is intended to make it simple to add regression tests for accessibility in iOS apps.
- **AXE DevTools Mobile** A commercial [product by Deque Systems](https://docs.deque.com/devtools-mobile/2024.2.14/en/intro)† that supports writing automated accessibility tests using any framework: Apple with XCTest, Android with Espresso or UIAutomator, and React Native.

### Manual testing mobile apps

Automated (or part-automated) accessibility tests can surface many common low-level issues, but manual testing will still be required, particularly for new features, custom UI components, and high-risk or business-critical user journeys. Below is an example accessibility checklist of functional tests specific to native mobile apps.

- **Accessibility Labels and Traits:** Ensure all UI elements have proper accessibility labels and traits. Custom views should have appropriate accessibility information added. Without this, a screen reader cannot access or describe the elements correctly.
  * Test custom UI components like a rating widget or carousel to ensure they have appropriate accessibility labels and traits set.
  * Verify that unlabeled icons or images have accurate text alternatives provided via accessibility labels.
- **Navigation Order:** The order in which the screen reader focuses on elements should match the visual layout and be logical for users. Ungrouped or improperly grouped elements can make navigation confusing for assistive technology users.
  * Test a form with multiple input fields to ensure the screen reader focuses the elements in the expected order (e.g., first name, last name, email).
  * Navigate through a list or grid view and verify the reading order matches the visual layout.
- **Descriptions and State:** UI elements should have clear labels and descriptive hints (if necessary) that convey their purpose, content, and current state (enabled, selected, etc). Don't rely solely on visual cues.
  * Test stateful (toggle-like) buttons to ensure the screen reader conveys whether they are currently "on" or "off."
  * Verify that `disabled` or inactive buttons are announced as non-interactive or ignored by the screen reader.
  * Check that the screen reader reads all descriptive labels; ensure no labels are missing or ambiguous.
- **Complex UIs:** For intricate UI components, provide custom accessibility representations that describe their state and functionality concisely.
  * Include non-trivial custom components such as a date and time picker and ensure screen reader users can navigate and interpret all its features.
  * Test visual data presentation like a chart, graph, or figure to ensure it has an appropriate text representation for screen reader users.
- **Primary Navigation:** Test getting back to the main view or content from various points in the app's flow. Improper element grouping can make this difficult.
  * From a deep-linked view, test navigating back to the app's home screen using in-built screen reader navigation gestures.
  * Ensure users can consistently find and operate the "back" button or other primary navigation controls.
- **System Integration:** Ensure screen reader users can share content, switch between apps, and use system-level controls as expected.
  * Test sharing content from your app with other apps to ensure the screen reader experience works as expected.
  * Verify a screen reader user can navigate system-level controls like an on-screen keyboard when text input is entered into your app.

### Device testing

You will be limited in manual testing without having real devices on hand. Plan and start to build a device lab with a diverse range of mobile devices and operating systems to test your applications across different screen sizes, resolutions, and with different input methods (such a bluetooth keyboard, or switch control).

† All references to products or services are provided for informational purposes only. No endorsement is intended or implied.

[^1]: According to data from the [WebAIM Screen Reader User Survey](https://webaim.org/projects/screenreadersurvey10/) of 1,539 screen reader users, 71% said they used VoiceOver (available on Apple iPhone, iPad, or iPod touch devices), while nearly 28% used TalkBack (available on Android devices). You can see the [complete list on the WebAIM website](https://webaim.org/projects/screenreadersurvey10/#mobilescreenreaders).
[^2]: One study into how low-vision users adjust their displays for reading digital content showed that they frequently increased the text size as the primary way to magnify content and adjusted the viewing distance by moving closer to the display. See [How People with Low Vision Achieve Magnification in Digital Reading](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6123827/) by Christina Granquist, BS, Yueh-Hsun Wu, MS, Rachel Gage, BA, Michael D. Crossland, PhD, MCOptom, and Gordon E. Legge, PhD.
[^3]: The iOS VoiceOver screen reader supports [a variety of gestures](https://support.apple.com/en-gb/guide/iphone/iph3e2e2281/ios). For example, when the screen reader is active, the user can swipe right anywhere on the screen to select the next item and then double-tap anywhere on the screen to click it.
[^4]: According to data from the [WebAIM Screen Reader User Survey](https://webaim.org/projects/screenreadersurvey10/) of 1,539 screen reader users, more than 90% of respondents reported that they use a screen reader on a mobile device.
[^5]: "Mobile accessibility is covered in existing W3C WAI accessibility standards/guidelines. There are not separate guidelines for mobile accessibility." From [Mobile Accessibility at W3C](https://www.w3.org/WAI/standards-guidelines/mobile/).
[^6]: Internet traffic statistics from January 2024, published by [Statista](https://www.statista.com/statistics/306528/share-of-mobile-internet-traffic-in-global-regions/).
[^7]: The author's very own iPhone Mini has CSS pixel dimensions (viewport size) of 360 pixels wide and 780 pixels high. Some iPad Pro models have a viewport size of 1366 pixels wide and 1024 pixels high.
[^8]: A [study by Verizon Media and Publicis Media](https://www.forbes.com/sites/tjmccue/2019/07/31/verizon-media-says-69-percent-of-consumers-watching-video-with-sound-off/) found that 69% of people in public places watch videos with the sound turned off.