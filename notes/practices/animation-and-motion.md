---
title: Animation and Motion
description: Animation and motion can enhance a web page but may also cause issues for some. We'll show you how to present moving images without creating barriers.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [ian, gareth]
  published: "2023-09-13"
  changes:
    "2024-02-22": Based on reviewer feedback, added a note to clarify the range of conditions termed "ADHD."
    "2024-02-25": Based on reviewer feedback, added note on persisting opt-outs across sessions and devices, and playing content a limited number of times if the user expresses a preference for reduced motion.
assets:
  css: [_pages/pro/demos/animation-and-motion/video-card.css, _pages/pro/demos/animation-and-motion/notification-dot.css]
  js: [_pages/pro/demos/animation-and-motion/video-card.js, _pages/pro/demos/animation-and-motion/notification-dot.js]
---

## Introduction

Thoughtfully incorporating animation and motion into web content can improve understanding and make interactions feel more intuitive. However some users find these visual effects distracting, disorienting, or even physically harmful. Web designers should aim to strike a cautious balance, applying animation and motion judiciously and giving users control.

## Designer notes

### What we mean by animation and motion

Animation and motion are visual effects. This can include blinking, pulsing, or bouncing elements, moving backgrounds, transitions, or scrolling/panning content. These effects may be purely decorative, intended to add a sense of dynamism to an otherwise static interface. They can also be incorporated into content to explain and reinforce the meaning of that content, particularly interactive content.

This guide doesn't cover accessible media players, which may be used to watch videos. While video content can be used to create animation and motion effects, there are many more issues to consider when delivering an accessible media player.

### Understand the accessibility issues with animation and motion

A well-designed animation can _improve_ accessibility when it is used to visualize or illustrate a concept. However, these effects can make web content inaccessible for some people with certain conditions. It's important to remember that not everyone will know they have such a condition; this is particularly true in children.

Below, we list the conditions that may affect users requiring reduced motion.

- **Motion sickness:** Experienced when the brain tries to process a mismatch in visual and motion sensations, this unpleasant condition is likely familiar to anyone who has tried to read on a car journey. Large panning or parallax scrolling effects can cause similar feelings of sickness in susceptible users. [^8]
- **Photosensitive epilepsy:** A neurological disorder triggered by flashing lights or certain high-contrast repeating patterns. While rare, [^5] this condition can be serious, potentially causing seizures and loss of consciousness.
- **Migraines:** Intense or high contrast lighting effects, especially flashing patterns, can overstimulate the visual cortex and trigger migraines in some people.
- **Distraction:** Constant, repetitive movement on the screen can be highly distracting, particularly when it is on the periphery of the main content, making it difficult to focus on the task at hand. This creates barriers for older users, [^7] and those who have reading, memory, or attention related conditions such as ADHD (Attention-Deficit / Hyperactivity Disorder). [^9]
- **Visual stress:** Some neurological conditions, such as Meares Irlen Syndrome, involve difficulty processing visual information. For those affected, animation or motion effects that are high-contrast, jerky, or flashing can cause discomfort and visual strain.

In addition, if an animation effect is used to display content, for example, auto-scrolling text, maps, or illustrations, where reading or understanding that content is necessary to understand the intended meaning of the web page, you may also be creating **timing-based barrier**. [^4] People who have difficulty reading quickly or cannot track moving objects may be excluded. In that case, you must provide users with a way to control the timing/speed of the animation so that they can adequately perceive or interact with it.

### Letting users opt-in and opt-out

Considering the potential for harm to such a wide range of people, employing an opt-in or opt-out pattern when using animation and motion in web design is crucial.

#### Opt-in

This approach presents any animated content such as news tickers, animated ads, and carousels, in a static, non-animated state. Provide the user with a way to initiate the animation, for example, by pressing a play button. Then, provide them a way to pause, stop, or hide the animation once it is initiated.

#### Opt-out

Animated content designed to play automatically, for example, without the user pressing a play button, can be particularly problematic for users who are sensitive to them; their appearance can be unexpected and may cause harm before the user can avoid seeing them.

Limit these types of animations to relatively small, low-contrast content. Depending on the conditions listed below, you may need to provide a way for users to stop the animation. [^1]

- **Length:** If the animation is longer than **five seconds** (or is configured to loop for longer than that), you must provide a way for the user to pause, stop, or hide it.
- **Audio:** If the animation includes sound and plays for longer than **three seconds**, you must provide a way for the user to pause, stop, or mute it (without having to adjust their system sound settings).

#### Provide a way to reduce all animations.

Most OS (operating system) settings allow users to tick a setting to indicate they need or prefer a reduced-motion interface. On MacOS and iOS, this is the "Reduce motion" setting. On Windows, it's "Show animations."

When your web page detects this setting, your design should offer an alternative that uses minimal animation and motion. A preference for "reduced motion" does not necessarily mean _no_ motion. For content that requires animation and motion in order to be visually understood in a reduced-motion interface, warn the user and allow them to opt-in to viewing each instance.

Other strategies are to limit the number of cycles of animation, for example, playing an animation only once or twice, before it needs to be manually triggered by the user to play again.

:::figure
<picture>
  <source srcset="/static/img/guides/animation-and-motion/reduce-motion-setting.webp" type="image/webp"> 
  <img src="/static/img/guides/animation-and-motion/reduce-motion-setting.jpg" style="width:100%; max-width:30rem" alt="">
</picture>

-- An example of the Settings page on MacOS where users can indicate that they prefer an interface with reduced motion.
:::

Opt-outs should be persistent across sessions and, if possible, stored in centralized user settings so it can be applied across devices.

### Consider performance

On average, disabled users are more likely to be affected by poverty than non-disabled people, [^3] so they may disproportionately rely on older or less powerful devices and software to access the web. Playing multiple animations in the background when a web page loads can be a barrier that prevents some people from accessing the core content of a web page.

Techniques like lazy-loading resource-intensive animations, starting and stopping animations based on their visibility in the browser viewport, or detecting when page loading times are slow and then displaying a lighter, static alternative are advisable.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for animation and motion has defined:

- What static alternative effect should be used if the user has enabled an OS preference for "reduced motion."
- For animation that lasts (or loops) longer than 5 seconds, what control should be provided to pause or hide the animation?
- For content that could trigger migraine or photosensitive epileptic seizures, what warning message should be displayed instead of the animation until the user opts in to play it? 

:icon[flag] Learn more about working with accessibility preference modes in our [Display Modes and Preferences](/pro/guides/practices/display-modes) Guide.


## Developer notes

### Using media queries

You can use CSS media queries to switch animated effects off, or to slow them down in cases where the effect is important to express the content's meaning. For example when showing a loading spinner, the effect can be given a much slower rate as a default.

```css
:root {
  --pulse-rate: 0; /* no animation by default */
}
@media screen and (prefers-reduced-motion: no-preference), (update: fast) {
  :root {
    --pulse-rate: 1s;
  }
}
```

Based on this media query, if you are on an e-reader or if you have set your OS preferences for reduced motion enabled, you should see no animation effect in the demo below.

:::div{.demo .needs-js}
{{ include "_pages/pro/demos/animation-and-motion/notification-dot.html" }}
<footer><a class="demo-link" href="/pro/demos/animation-and-motion/notification-dot">Open demo page with source code</a></footer>
:::

Note that this animation will end after five seconds to prevent it from becoming a distraction barrier.

### Check for the reduced motion preference in JS

Before initiating JavaScript-driven animation, you should check the OS-level reduced motion setting. [^2]

In this example, we add a class to the document element based on the reduced motion setting and the screen refresh rate.

```js
const mq = window.matchMedia(
  'screen and (prefers-reduced-motion: no-preference), (update: fast)'
);
if (mq && mq.matches) {
  // enable animation effects
}
```

To load an entire stylesheet based on the reduced motion preference being set, use the `media` attribute, as shown below.

```html
<link
  rel="stylesheet"
  href="reduced-motion.css"
  media="(prefers-reduced-motion: reduce)"
>
```
 
You may also wish to add your own "Reduce Motion" toggle your website to allow users to enable or disable animations, then save their preference and respect it on future visits. This will be appreciated by users who cannot change their OS settings (for example, those that share a computer at their school or a library) or who may not know how to change the setting.

### Demonstration

The demonstration below will not show an animated background if you have set your system setting for "reduce motion" enabled. 

:::div{.demo .needs-js}
  {{ include "_pages/pro/demos/animation-and-motion/video-card.html" }}
  <footer><a class="demo-link" href="/pro/demos/animation-and-motion/video-card">Open demo page with source code</a></footer>
:::

## Testing notes

### Test summary

When evaluating a web page for accessibility regarding animation and motion, add these checks to your usual testing process:

- If you suspect a visual effect might contain flashing or strobing imagery, [^6] ensure that it passes a Harding Flash and Pattern Analyses (FPA) Test or other suitably robust equivalent test or is gated behind a static warning message such as "warning: contains flashing images" near to the play button.
- If any animation is longer than 5 seconds, or if it includes sound longer than 3 seconds, check that the user can stop or pause it.
- If the animation includes content meaningful to the core purpose or function of the web page content, ensure that the user can control the speed at which that content is presented, for example by pausing or stopping the animation.
- Check that animations do not run unnecessarily. They should only play when the user has initiated them or, if they play automatically, only when they become visible.

[^1]: See [WCAG Success Criterion 2.2.2: Pause, Stop, Hide](https://www.w3.org/WAI/WCAG21/Understanding/pause-stop-hide.html).
[^2]: Some web servers and browsers may support a (currently experimental) "client hint" request header, like `Sec-CH-Prefers-Reduced-Motion: "reduce"`, which can allow the server to modify the content it returns based on the user's settings.
[^3]: Disabled people are six percentage points more likely to be in poverty than non-disabled people (27% compared with 21%), according to [the Health Foundation](https://www.health.org.uk/evidence-hub/money-and-resources/poverty/inequalities-in-who-is-in-poverty).
[^4]: See [WCAG Success Criterion 2.2.1: Timing Adjustable (Level A)](https://www.w3.org/WAI/WCAG21/Understanding/timing-adjustable).
[^5]: Around 1 in 100 people in the UK have epilepsy. And of these people, 3 in every 100 have photosensitive epilepsy, according to [Epilepsy Action](https://www.epilepsy.org.uk/info/seizure-triggers/photosensitive-epilepsy).
[^6]: In general, web or computer content will not provoke seizures if either of the following is true: There are no more than three general flashes and no more than three red flashes within any one second, or the combined area of flashes occurring concurrently occupies no more than a total of one-quarter of any 341 x 256 pixel rectangle anywhere on the displayed screen area when the content is viewed at 1024 by 768 pixels, according to [Trace Research and Development Center](https://trace.umd.edu/peat/).
[^7]: A study designed to measure visual detection accuracy found that distraction impairs detection, with the degree of impairment depending on the difficulty of the distraction task. The older group in the study (aged over 60) was found to respond more slowly than the younger group (aged 18 to 25) and detected fewer targets. [The effect of distraction, response mode and age on peripheral target detection to inform studies of lighting for driving](https://journals.sagepub.com/doi/10.1177/1477153520979011)
[^8]: Stéphanie Walter, a digital accessibility specialist, gives a personal account of onscreen motion and a disability related to a vestibular disorder (affecting the inner ear and sense of balance) in this [interview on YouTube](https://youtu.be/tloDlfzjuBU?si=xcC3qWwnDzVXBOoA&t=430).
[^9]: We use the terminology from the _US Centers for Disease Control and Prevention_, "Attention-Deficit / Hyperactivity Disorder." We are aware of the range of different types and conditions this includes. ADHD is a spectrum of issues and people can _predominently_ present one type of ADHD or show a _combination_ of types. Distracting content can affect people who don't strictly have only, or predominately, the inattentive type of ADHD.