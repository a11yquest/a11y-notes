---
title: Multimodal
description: How does your interface work without a mouse? We explain how to design and build interfaces that work with many different input devices.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
  published: "2024-05-26"
---

## Introduction

A mouse is only one way users can interact with a web page or app, but consider the range of interaction modes possible. Depending on the device and technology, users might tap a touchscreen, press a key on a keyboard, use spoken commands, or employ a range of assistive technologies.

## Designer notes

Multimodal design involves creating [a designed experience](/guides/principles/designed-experience) for as many different modes of interaction as possible. By allowing users to communicate through different modes, the interaction becomes more efficient and natural and removes barriers based on unmet user needs and preferences. 

The following gives an overview of the most common modes of input that users are likely to use.

### Keyboard

Many users rely on their keyboards to navigate and interact with web pages. This input mode can be a preference for efficient keyboard users or a necessity for those with physical impairments that make using a pointer impossible.

Web browsers and HTML specifications already support a wide range of keyboard interactions, from using the <kbd>tab</kbd> or <kbd>shift</kbd> + <kbd>tab</kbd> keys as a way to skip to the next or previous interactive element, [^3] to following links and clicking buttons with the <kbd>enter</kbd> key, or choosing a select list or radio button option using the arrow keys.

When using a keyboard-accessible webpage or app, you should always be able to unplug the mouse or trackpad and continue using the keyboard for everything you need.

:icon[flag] To learn more about supporting users who rely on keyboard navigation, see our [Keyboard Navigation Guide](/pro/guides/practices/keyboard-navigation).

> [!CAUTION]
> If you are creating keyboard shortcuts for custom component features, it's essential to know and avoid using shortcuts already built into the browser, assistive technology, or operating system (unless your shortcut serves the same purpose in a more bespoke way).


### Touch

Touch input allows users to control digital interfaces directly by touching or gesturing on a touch-sensitive surface.

### Screen reader

Screen readers convert onscreen information into text that can be transformed into speech or braille output. This allows blind or visually impaired users to navigate and interact with digital content.

Screen readers can be used to:

- **Navigate:** Move a virtual cursor across the elements of a webpage or app.
- **Scan:** Produce a list of all the web page's regions, headers, links, or forms.
- **Operate:** Provide keyboard shortcuts, often configurable, to useful functions for interacting with the web page. [^2]
- **Read:** Read out the content on the page, including body text, links, buttons, forms, and other elements.
- **Describe:** Read out text alternatives--provided by the webpage author--for graphical elements like images, charts, and diagrams.

### Voice control

Speech recognition software lets users use spoken commands to control their computer or mobile device. This is particularly useful for those with physical disabilities or mobility impairments that make using a keyboard or mouse difficult.

### Pointer

A pointer is any device or technology used to control the position of an onscreen cursor. The cursor's position can be directly mapped to the physical movements detected by the input device.

Below is a list of common pointers.

- **Mouse:** A hand-controlled device that can be moved across a flat surface to move an onscreen cursor.
- **Pen or stylus:** Pen or stylus input acts similarly to touch input when the pen has physical contact with a digitizer pad, sometimes allowing hover interactions when held near the surface.
- **Pointing sticks or track points:** A small nub-like joystick embedded amongst the keys of a physical keyboard. Users can apply pressure and push the button in the desired direction with a fingertip to move the onscreen cursor.
- **Trackpads:** The cursor on some laptops and desktop computers can be controlled by a touch-sensitive trackpad. Dragging a finger moves the onscreen cursor.
- **Trackballs:** A ball held in a base so the user can roll the ball in any direction. The direction of the motion controls the onscreen cursor.
- **Head tracking:** Cameras or other sensors that can track any movement of the user's head and respond by moving an onscreen cursor depending on where the head is pointed.
- **Eye tracking:** (or "eye gaze") This is like head-tracking but responds solely to the movement of the user's eyes without requiring them to move their heads.

### Switch control

Some users who are unable to use a pointer, keyboard, or voice control may be able to interact using switch control. This device or software can detect and interpret various physical actions, such as a head nod, foot tap, or sipping and puffing air through a straw.

Examples of devices that can be used as a switch control:

- **Button, joystick, or pad switch:** Devices that attach a large round button, joystick, or soft pad to the user's device. These can be pressed with a hand, foot, or other body part.
- **Grasp switch:** Tube-shaped switches that can be activated by squeezing or pinching.
- **Sip-and-puff switch:** Activated by inhaling (sipping) or exhaling (puffing) into a tube.
- **Tilt Switch** Small tilt-sensitive sensor on a headband, for example. It is activated by the user tilting their head in a particular direction.
- **Head Switch:** Soft pillow or pad attached to a chair like a headrest and activated by the user pressing their head against the pad.
- **Facial expression:** The user's facial movement can activate this feature. Raising an eyebrow, opening the mouth, sticking out the tongue, or pursing the lips can be configured to perform different input actions.
- **Keyboard switches:** Keyboard switches Are used by assigning specific keys on a keyboard to act as switches.

#### An example: tracking and switch control

To better understand the experience of a user who relies on assistive technology, consider the interactions from someone who cannot use a keyboard or mouse. This user will provide input using a combination of three different assistive technologies: head-tracking, facial expression switch, and voice dictation.

All these accessibility features can be turned on in any iPhone or iPad device that is capable of facial recognition. This can be configured in the iOS **Settings** app, in the **Accessibility** and **Switch Control** settings.

When using head tracking, an onscreen cursor that looks like a semi-transparent gray circle moves across the screen in response to where the user turns their head.

When this cursor is over an element they wish to activate, they raise their eyebrows to cause the software to click on that spot.

When entering text, they can click the dictation button on the iOS virtual keyboard to speak and have their words transcribed as text into the form.

:::figure
<div>
<video class="video-player" playsinline muted controls poster="/static/img/guides/multimodal/headcontrol.jpg" style="background-color: #333333; width: 100%">
<source src="https://media.a11yquest.com/videos/headcontrol.webm" type="video/webm">
<source src="https://media.a11yquest.com/videos/headcontrol.mp4" type="video/mp4" >
Your browser does not support this video.
</video>
</div>

-- A demonstration of several built-in assistive accessibility features on iOS. The user moves a cursor around the Wikipedia homepage by turning their head, uses facial expressions to click on elements, and dictates text into input elements by speaking. By doing this, they can search for the word "accessibility" and click the top result.
:::

### WCAG requirements

The Web Content Accessibility Guidelines (WCAG) principle of robustness requires that webpages and apps be compatible and flexible enough for use with a wide variety of hardware and software, including assistive technologies.

Recent versions of WCAG have included success criteria [^1] that explicitly address the problem of web pages or apps that cannot be used--or easily used--by assistive technology like switch controls.

> …ensure that content can be controlled with a range of pointing devices, abilities, and assistive technologies. Some people cannot perform gestures in a precise manner, or they may use a specialized or adapted input device such as a head pointer, eye-gaze system, or speech-controlled mouse emulator. Some pointing methods lack the capability or accuracy to perform multipoint or path-based gestures.

When designing complex interfaces, such as a diagram that zooms when you pinch with two fingers, you must also provide an alternative interface that can be operated with just one finger or pointer (like a mouse) and a simple tap or click. For example, a set of zoom-in and zoom-out buttons can be clicked to achieve the same effect.

Interfaces should be designed and implemented so that keyboard-only users, which includes most screen reader users, pointer-only users, and switch control users, can perform all required interactions with only a click (potentially triggered by a key press) or tap gesture.

### Dragging

Interactions that require a dragging gesture can be particularly difficult to make accessible.

Below are a few common drag-based operations that require careful consideration.

#### Reorder

Rearranging items in a list or grid by dragging and dropping them into a new order. An accessible alternative would be to provide each list item with a "move up" and "move down" button.

#### Panning and Zooming

Users who rely on a keyboard or switch control must be able to operate controls like panning or zooming. An interface like a map that supports drag-based input must also provide a simplified alternative that can be operated with a single pointer. [^4]

:::figure
<picture>
  <source srcset="/static/img/guides/multimodal/map-controls.webp" type="image/webp"> 
  <img src="/static/img/guides/multimodal/map-controls.jpg" style="width:100%; max-width:20rem" alt="A street map is overlaid with three buttons: two are labeled with a magnifying lens icon having either a plus or minus sign; one is labeled with directional triangles indicating the pan feature. A popup pointing to the pan button has four directional buttons with arrows and text labels: up, down, right, and left.">
</picture>

-- An example of a control for manipulating the view of a map. The zoom and pan functions can be operated with only single clicks or taps.
:::

## Developer notes

One of the most likely ways a developer might run afoul of writing device-independent code is when defining JavaScript event listeners. Some events will only fire when triggered via specific hardware. For example, the `pointer*` events are not triggered when a control is activated via the keyboard.

Confusingly, however, most touchscreen devices will emulate some `mouse*` events when a tap is performed. Below is a sample of all the events triggered when activating a simple `<button>` on different devices and in various ways.

### Events

A mouse click on a button, including the voice control command "click" and screen reader click shortcut, will produce the following series of events:

1. pointerdown
1. mousedown
1. pointerup
1. mouseup
1. **click**

Keyboard focus on a button and <kbd>enter</kbd> key press will produce the following series of events:

1. keydown
1. keypress
1. **click**
1. keyup

A touchscreen tap on a button, including the voice control command "tap," will produce the following series of events:

1. pointerdown
1. touchstart
1. pointerup
1. pointerout
1. pointerleave
1. touchend
1. mouseenter
1. mousedown
1. mouseup
1. **click**

### Device-independent events

Notice that the `click` event is triggered when a mouse or finger is used and a <kbd>enter</kbd> key is pressed on a focused button. This is true for all forms of assistive technology, too. This makes the `click` event handler particularly friendly for multi-modal interfaces.

A keyboard, mouse, or assistive technology will also trigger the `focus`, `blur`, `select`, `input`, and `change` event handlers too.

### Events to avoid

Be aware of JS event handlers that are specific to only certain devices. Consider users who may not be able to use those devices.

- **Pointer users only:** While many touchscreen devices will emulate `mouse` events in tandem with touch events, the `mouseup`, `mousedown`, `mouseover`, and `mouseout` events are not considered device independent since keyboard users do not trigger them.
- **Keyboard users only:** The `keydown` and `keyup` events can only be triggered when using a keyboard.
- **Touchscreen users only:** The `touchstart`, `touchmove`, and `touchend` events can only be triggered when using a touch screen.

Using voice control, a user can fill out a complex form without operating a touchscreen, keyboard, or mouse. So, if you add functionality to your form that can only be triggered by a `keyup` or `mousedown` event, it's likely that some assistive technology users will miss out.

```html
<!-- don't do this -->
<input type="text" onkeydown="updateSearch(this.value)">

<!-- do this instead -->
<input type="text" oninput="updateSearch(this.value)">
```

### Hover

Hover interactions can be challenging or impossible for some users. They rely on fine dexterity to position the cursor, which can be a barrier for users with motor disabilities. There is no direct equivalent to a hover interaction for touchscreen users, so non-hover alternatives must be provided. Popups on hover can be disruptive if triggered unintentionally and not dismissable.

> [!WARNING]
> The movement of the onscreen cursor when using a switch control is not like that of a mouse cursor; it will not trigger `:hover` effects or a `mousemove` event.

Avoid requiring a hover interaction to access crucial features or display necessary information. They may not be accessible to some users and could create barriers for others.

:icon[flag] For an example of using tooltips in an accessible way, see out [Tooltips Guide](/pro/guides/patterns/tooltip).

## Testing notes

### Test summary

When evaluating a web page for device-independent accessibility, add these checks to your usual testing process:

- Manually check that all essential content and interactions can be accessed in the following ways:
  - Using only the keyboard.
  - On a touchscreen device.
  - Using only voice control.
  - Using a screen reader.
- For interactions that involve dragging or flicking gestures, ensure that the same effect can also be achieved with a simple click or series of clicks.

[^1]: WCAG 2.1 SC 2.5.1 _Pointer Gestures_ (Level A), "All functionality that uses multipoint or path-based gestures for operation can be operated with a single pointer without a path-based gesture unless a multipoint or path-based gesture is essential."
[^2]: As an example, see a complete list of [keyboard shortcuts](https://support.apple.com/en-gb/guide/iphone/iph6c494dc6/ios#iph1aa7290ca) supported by the Apple VoiceOver screen reader on iPhone (with an external keyboard connected).
[^3]: In some browsers <kbd>tab</kbd> key navigation is not enabled by default. To enable it in the Safari browser, for example, open the menu **Safari** > **Settings…** > **Advanced**, then check the option labeled "Press Tab to highlight each item on a web page."
[^4]: WCAG 2.2 SC 2.5.7 _Dragging Movements_ (Level AA), "All functionality that uses a dragging movement for operation can be achieved by a single pointer without dragging unless dragging is essential or the functionality is determined by the user agent and not modified by the author."
