---
title: Typography
description: Communicate with type in ways that do not create barriers for people with visual impairments, learning difficulties, or other reading conditions.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
  published: "2023-09-03"
  changes:
    "2024-08-16": Added example of Unicode codepoint rendering differences based on <code>lang</code> value.
    "2024-07-31": Added clarification about browser default font sizes, 16px for non-monospace fonts and <code>13px</code> for monospace fonts.
assets:
  css: []
  js: []
---

## Introduction

The legibility of every web component that includes text is affected by the design and implementation of web typography. Users may be excluded from content based on how typographic features are implemented. 

## Designer notes

### Typeface

When choosing a typeface to use with body text, select a typeface that emphasizes clarity and legibility. Using a decorative or stylized typeface should be limited to the display of a logotype or a text-based decoration.

The traits that make a typeface more or less readable can be challenging to isolate, identify, and measure. The list below [^10] lists the factors that must be considered when selecting a typeface.

1. Use a typeface appropriate to your audience and the organization's brand. For example, a playful script font may work well for a children's brand, while a traditional serif font like Times New Roman might better suit a law firm.
2. Avoid imposter letter shapes designed to be very similar to other letter shapes. Certain fonts contain letter pairs that look very similar, such as an uppercase "I" and a lowercase "l". Letters like "O" and "Q" or "S" and "5" can also be crafted to look nearly identical in some fonts.
3. Avoid a typeface that has mirrored letter shapes. These are letter shapes which are identical but flipped when compared with other letter shapes. The letters "d", "b", "p" and "q" are typical examples. A readable font will vary the curves and strokes of these letter shapes slightly to make them easier to distinguish.
4. Humanist typefaces are generally more legible at smaller sizes than grotesque typefaces. Humanist fonts have letter forms modelled after handwriting. Open counters, large x-height and unobtrusive serifs give humanist fonts the edge for legibility at small sizes.
5. Ensure the typeface has adequate letter spacing (also called tracking). Letter spacing that is too tight can lead to crowded letters while letter spacing that is too wide can create odd gaps that interrupt the reading flow and rhythm.
6. There should be a visible difference between capital heights and ascenders. Ascenders are the parts of lowercase letters that extend above the x-height, like the tops of "b", "d", "f", etc. Capital letter height refers to the height of major capital letters, like "H", "M", and "O". Having a clear difference between these heights improves legibility by making ascenders distinct from body text.
7. Always test the suitability of any typeface/font in context. Use real text samples if possible, rather than placeholder text.
8. Stick to a small number of typefaces across the document, two or three, for example. Use each font consistently for specific purposes.

#### Dyslexia-friendly typefaces

Dyslexia is one of the reading difficulties most commonly thought to be affected by the choice of typeface. Several typefaces have been developed and marketed as better for dyslexic readers, but the research data around those claims are largely anecdotal.

In one of the few large quantitative studies that measured the entire range of traits that affect readability across several popular typefaces, including those specifically marketed as being better for readers with dyslexia, the evidence was decidedly _mixed_. Only about 20% of the test subjects identified as having dyslexic traits preferred a dyslexia-friendly typeface. [^9]

This result was confirmed by other studies that measured the effort and effectiveness of reading using different fonts.

> "...font types impact the readability of people with dyslexia. Good fonts for people with dyslexia are Helvetica, Courier, Arial, Verdana, and CMU, taking into consideration both reading performance and subjective preferences."
>
> -- [Good Fonts for Dyslexia](https://www.dyslexia-reading-well.com/support-files/italian_study_on_fonts_2013.pdf)

This suggests that the traits that make a typeface preferable to readers are more complex than exaggerated letter shapes: familiarity and context, for example. For this reason, it is essential to do user testing with your audience, including those with reading disabilities, before deciding on a typeface.

### Line length

Psychologically, large blocks, and long lines of text can feel intimidating.

> "...long lines of text are typically perceived by users as intimidating and overwhelming. As a result, users faced with overly long lines of text are more likely to avoid reading the text."
>
> --  [Readability: The Optimal Line Length](https://baymard.com/blog/line-length-readability)

Physically, longer lines and more complex language require greater reading effort. This can be tracked by measuring eye movement as people read, counting saccades and fixations. A saccade is a rapid eye movement that takes the eyes from one point to another. A fixation is a brief pause in eye movement during which the eyes are relatively still.

When we read, our eyes perform a series of saccades and fixations across the text. The saccades move our eyes from one word to the next, and the fixations allow us to process the information in the words that we are looking at. 

:::figure
<img style="background-color:white" class="figure-img img-fluid m-2" src="/static/img/guides/typography/saccade-fixations.svg" alt="The text 'The quick brown fox jumped over the lazy fox.' with circular marks to show fixation points and lines to show saccades. This sentence has ten fixation points shown.">

-- A sentence of placeholder text with a visualization of saccade and fixation pattern overlaid.
:::

Studies measuring eye movement and reading speeds in people who have reading difficulties, including those with dyslexia, show that keeping line length shorter can improve readability. [^1]

> "If the eye must traverse great distances on the page, the reader is easily lost and must hunt for the beginning of the next line. Quantitative studies show that moderate line lengths significantly increase the legibility of text."
>
> --  _Web Style Guide - Basic Design Principles for Creating Website_, Patrick J. Lynch and Sarah Horton

The ideal line length will naturally be relative to the font size used. Commonly accepted recommendations say to aim for between 50 to 70 total characters per line [^2] (including spaces and punctuation), equating to between 10 to 18 words per line.

This advice should always be applied to blocks of text on larger screens. Exceptions can be made to allow shorter-than-ideal lines in exceptional circumstances, such as block quotes, asides, and call-outs. And there may be times when text lines must be wrapped to less-than-ideal lengths to maintain a large-enough font size on smaller screens.

> [!NOTE]
> As a quick rule of thumb, you should be able to fit the English alphabet about two and a half times (totaling 65 characters) on a line. If you can fit _three alphabets_ on a line, your lines are too long.

### Font size

The [Web Content Accessibility Guidelines](https://www.w3.org/WAI/standards-guidelines/wcag/) (WCAG) do not require a specific minimum font size for the web. This is likely because no single size will be exactly right for everyone, for every font, or every circumstance. Two fonts displayed at the same point size may appear relatively larger or smaller than each other due to differences in their [_x-height_, _em-square_](https://fonts.google.com/knowledge/choosing_type/exploring_x_height_the_em_square), and baseline position values.

:::figure
<img style="background-color:white" class="figure-img img-fluid m-2" src="/static/img/guides/typography/x-height.svg" alt="The word 'Textual' is shown in two different typefaces, with measurement lines overlaid to demonstrate the relative differences in the heights of the letters. Arial's letter x for example is noticeably larger than the letter x in Paltino.">

-- An example of two typefaces (Arial and Palatino) rendered at the same point size. The typeface on the left (Arial) will appear to be visually larger than the typeface on right (Palatino) due to differences in their relative character heights.
:::

There is a range [of other variables](https://www.w3.org/WAI/WCAG21/Understanding/reflow.html#viewing-distance-and-display-resolution) to consider, such as the distance from the reader to the screen, the screen size, and the screen resolution. A font size large enough for a desktop monitor may not be adequate for a handheld device.

Choosing the best font size is especially important for body text, as multiple typographic characteristics conspire to create a good or bad reading experience. A value of 16 pixels (or 12 points) is generally considered the minimum size for the readability of body text; this will be sufficient for most people with typical vision or minor vision problems. Only supplemental text such as logotypes and tangential, non-essential content should use font sizes smaller than the body text.

Users must not be prevented from overriding a web page's font size with adjustments they may prefer or require.

### Use size to indicate hierarchy

Make headings visually stand out so readers can quickly scan the web page to see how it is organized. Using a larger text size for headings, between 2.5 and 1.5 times the body text size, as well as increased font weight or contrast, will make each section easier to find and navigate.

#### Screen magnification

In contrast with Text Zoom and Resizing Text, the Screen Magnification setting [^6] simulates the view you would have if you were to look at your screen through a magnifying lens: _everything_ on the screen being magnified will appear up to 64 times larger, including the browser menus and other OS controls. Unlike Zoom, Screen Magnification will not trigger responsive layout changes. Just like a handheld magnifying lens, the user will only see a limited portion of the screen at any given time and must move the magnifier across and around the screen to see it all.

When designing for screen magnification, do not assume that the user can see all of the screen at once. When text appears in one part of the screen in response to an interaction in another part, the new text may be unseen by a screen magnification user.

A screen magnification user will naturally drag their cursor around the screen to see all parts of the web page. You should not require the user to hover over one specific element to reveal or hide the content whenever they move their cursor away.

### Font weight

Avoid using light or thin font weights for body text. Even at maximum contrast, delicate letter shapes can be challenging to read at body text sizes by people with low contrast perception. Choose a regular font weight for the body text.

It's important to remember that users can adjust font sizes and typefaces through their browser settings. It's the layout's job to adapt to such restyled text and ensure that it isn't cropped or overlapping with nearby content, even if the text is rendered slightly wider.

#### Example of overly light font-weight

The following examples show the relative legibility of text rendered with the same color contrast but different weights. The top sample uses an extra light weight of 100, while the bottom example uses a regular weight of 400.

:::figure
<img style="background-color:white" class="figure-img img-fluid" src="/static/img/guides/typography/font-weight.jpg" alt="">

-- The top sample uses an extra light weight of 100, while the bottom example uses a regular weight of 400. The text rendered in a light weight appears to be lower contrast due to the minimal area of each letter shape.
:::

### Spacing

#### Intra-letter spacing

Studies show that when letter spacing (also known as "tracking") is overly tight, it can lower users' reading performance. [^13] Choosing a typeface with comfortable spacing will enable readers to scan your text more easily, quickly, and accurately.

The ideal letter spacing will depend on the typeface, font weight, and font size. Generally, the heavy or smaller-sized text will benefit from looser letter spacing than lighter or larger-sized text.

> [!NOTE]
> If your design supports a "dark mode," you will likely find that light-colored text on a dark-colored background is more readable when using looser letter spacing.

#### Intra-line spacing

You should use a line height between 140% and 200% to keep the text density sparse enough for readability and accessibility. This may require trial and error: each typeface has a unique combination of x-height, ascender, and descender size that affects the appearance of line spacing.

Extra space should be used to separate paragraphs visually. Use enough extra space to clarify the separation of paragraphs: make sure there are at least 1.5 times as much white space between paragraphs as between text lines. [^12]

#### Margins 

Margins create visual separation and grouping. When one element introduces, describes, or otherwise conceptually links to another, it's helpful for the related elements to be visually connected. For example, margins should be used to group a heading with the text it introduces visually, lowering ambiguity and cognitive dissonance barriers for readers. Apply at least 1.5 times the margin around the related elements as is visible between them.

#### Allow adjustments

There must be no loss of information or functionality when users need or prefer to override page styles to a reasonable degree: ensure that your web page is still fully usable when paragraph spacing is set to 2 times the font size, line height, and spacing at 1.5 times the font size, word spacing at 16% and letter spacing at 12% the font size. [^21]

### Alignment and justification

For left-to-right languages, use a left-aligned layout of body text with an unjustified (ragged) right edge; do not fully justify text. [^22] Fully justified alignment of text is problematic for many readers because it creates uneven gaps between characters and between words. These flowing patterns of whitespace can be very distracting for some readers.

### Controlling line length

Controlling the line length of a web element will require taking into account the context of that element, too: margins, padding, and min and max widths of any container elements, for example, will all have an effect. You can eliminate at least one of those variables from your calculations, the font size, by specifying the maximum width of your text container using the `ch` unit. This will allow you to set line length according to the number of characters displayed.

```css
.card .card__body {
  max-width: 70ch;
}
```

By definition, a single `ch` unit is equivalent to the width of the "0" (zero) character in the typeface and font size used to render it. So by setting an element's `max-width` to `70ch`, we limit the length of a line in that element to no more than seventy "0" characters.

### Hyphenation

Effective hyphenation becomes more critical when displaying text in narrow columns. You may not see the need at regular font sizes, but in cases where the user overrides font size, creating wider words in a fixed space, hyphenation becomes critical.

If you operate a multilingual website, you should be aware that browsers are unreliable when hyphenating across different languages. If in doubt, you can manually specify where hyphens should appear using the invisible `&shy;` entity (representing a soft or syllable hyphen, abbreviated <abbr title="soft hyphen">SHY</abbr>) in the text content yourself.

Do not disable hyphenation, especially when applied to fully justified text passages.

#### Example of hard-to-read justification

By setting the CSS `hyphens` property to `none`, this stylesheet makes the mistake of preventing any hyphenation. This, combined with the fully justified alignment and relatively narrow column width, results in a hard-to-read block of words. [^19]

```css
/* do not fully justify body text, do not disable hyphenation */
p {
  hyphens: none;
  text-align: justify; 
}
```

##### Result of poorly justified text

Notice the awkward gaps created by the layout resulting in distracting visual rivers and pools of whitespace. This makes reading difficult in general but is significantly disabling for people with reading difficulties.

:::div{.demo}
<p style="max-width: 16rem; hyphens: none; text-align: justify; line-height: 1.5">
You have seen that kind of people who will never let on that they don't know the meaning of a new big word. The more ignorant they are, the more pitifully certain they are to pretend you haven't shot over their heads.
</p>
:::

#### Example of more accessible justification

Setting the CSS `hyphens` property to `auto` allows the browser to decide when and where to add hyphens.

```css
p {
  hyphens: auto;
  text-align: left; 
}
```

##### Result of better-justified text

The browser will automatically optimize whitespace, and the text should visually flow along each line from one to the next.

:::div{.demo}
<p style="max-width: 20rem; hyphens: auto; text-align: left; line-height: 1.5">
You have seen that kind of people who will never let on that they don't know the meaning of a new big word. The more ignorant they are, the more pitifully certain they are to pretend you haven't shot over their heads.
</p>
:::

### Text styling

Using style judiciously to highlight and draw attention to specific words is an excellent way to add meaning and clarity to the text. Be sparing and consistent in your application of these styles. Avoid long passages of italicized, underlined, bolded, or all-caps text. In body text, these treatments can make reading uncomfortable and difficult.

### Text contrast

Body text must be presented with a contrast ratio of at least 4.5 to 1. Large text (at least 18pt or 24px) or very heavy text may have a lower contrast ratio of 3 to 1. Logotypes, incidental text, or purely decorative text have no contrast requirements. [^18]
    
Web browsers will default to displaying black text on a white body element. Those sensitive to very high contrast may find this difficult to read for long passages. Setting the body text color to dark gray and the background color off-white is a reasonable compromise.

It is impossible to choose a color combination that works for everyone; some users will need or prefer custom color schemes. Check that your web page is still usable with custom color schemes applied in the system or browser settings. [^23]

> "…many people with dyslexia and other reading impairments need low contrast between text color and background color, while many people with low vision and many people with declining eyesight due to aging require high contrast."
>
> -- [_On personalizing Web content through reinforcement learning_](https://doi.org/10.1007/s10209-016-0463-2)

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for typography has defined:

- Font family and size: What font are you using and what size is it?
- Fallback: What system typeface and size to use when the preferred font is not loaded?
- Font weight and style: Is it bold, italic, or something else?
- Line height: How much space should be between each line of text?
- Letter spacing: Is the letter spacing (tracking) used for body text, headings, etc modified (or does it use the default)?
- Text transformation: Is any text is transformed (uppercase, lowercase, capitalize).
- Alignment: Should the text be left-aligned, right-aligned, center-aligned, or justified?
- Margins: How much space should be around the text?
- Color: What color is the text?

Confirm typographic treatments for specific elements, for example:

- Headers
- Body copy
- Buttons
- Links
- Lists
- Form labels and fields


## Developer notes

### Responsiveness

It is common practice to implement the layout of a web page so that the elements reflow to accommodate different viewport sizes. By collapsing tangential elements, such as headers or navigation, or resizing images at smaller breakpoints, you can keep the [core content of the web page](https://www.bbc.co.uk/accessibility/forproducts/guides/html/core-purpose/) readily visible.

Users may trigger this reflow by resizing their browser window, changing the orientation of their device, or magnifying all page elements within a fixed-size viewport using Page zoom. Reflowing content should retain core information and functionality, even as the content is enlarged by up to 400%. And horizontal scrolling should not be required for pages designed to scroll vertically, even at widths down to 320px. [^20]

Do not create barriers for users who choose to or need to apply adjustments to how they view text. People with low vision may:

- Zoom the page, enlarging all elements on the web page using the zoom-in gesture or key combination in the browser.
- Resize the text by modifying the browser settings or applying a user stylesheet to enlarge only the text on the web page.
- Use screen magnification, software that enlarges the screen display on the computer or mobile device screen.

### Page zoom

Page zooming is supported by practically all browsers and devices, using gestures, key combinations, or settings. All elements appear larger when a page is zoomed to greater than 100%, and this can be a helpful solution when users need to magnify an entire web page to make it more perceivable.

Certain HTML meta tags will disable the page zoom feature. A "viewport" meta tag that includes the `user-scalable=no` key/value in the `content` attribute creates a barrier for users needing page zoom. This unnecessarily limits users and must be avoided. An accessible meta tag is shown below:

```html
<meta name="viewport" content="width=device-width; initial-scale=1.0; user-scalable=yes;">
```

### Text resize

Browsers such as Chrome and Firefox have preference settings [^4] that allow the user to override the size of just the text of a page, leaving all other elements displayed at their default sizes. This is separate from any page zoom adjustment and applies to all websites and pages displayed in the browser, whereas using page zoom only affects the single website where it is changed.

The user should be able to resize body text up to 200% [^16] of its original size while keeping all text visible and fully readable without clipping or overlapping.

```css
/* don't do this */
.card .card-body {
  width: 300px;
  height: 200px;
  overflow: hidden;
}
```

:::figure
<picture>
<source srcset="/static/img/guides/typography/text-overflow.webp" type="image/webp">
<source srcset="/static/img/guides/typography/text-overflow.jpg" type="image/jpeg"> 
<img src="/static/img/guides/typography/text-overflow.jpg" alt="Two views of an email sign-up form. In the first the text is rendered at a default size and can be read: 'I would like to opt in to receive email communications.' In the other the text is enlarged and is partly clipped so that it is unreadable." style="max-width:500px">
</picture>

-- An example of inaccessible text in a newsletter sign-up component that has become unreadable when resized to 200%. The form label text became clipped when it overflowed the fixed-size container element.
:::

#### Units can prevent resize

Text resizing is prevented in many browsers for elements styled with an absolute-sized unit such as `cm`, `mm`, `in`, `pt`, or `px`. Contrast that with the `em` unit, a relative-sized unit originally based on the size of the uppercase letter "M" character in the typeface used. For example, in 12-point type, an `em` is 12 points; in 60 point type, an `em` is 60 points. Confusing the matter, however, an element's `em` scale is also relative to the font size of its parent elements. [^5]

The `rem` unit is like an `em,` but it is always relative to the size of the document's _root element_ (the top-level, `<html>`, element of a web page). If the root element doesn't have a font size assigned, then the browser default value is used, commonly 16px. The user may override these values in their browser settings. Using the `rem` unit, the size is always calculated relative to the root element.

> [!CAUTION]
> Most browsers don't have only one default font size. They use a default size for the generic `monospace` font that is 18.75% smaller (13px) than for other fonts (16px). Browsers do this for stylistic reasons; monospace fonts typically have taller x-heights and so will _appear_ larger at the same point size relative to non-monospace fonts. If, in CSS, you set the `font-family` to any non-generic value or set the `font-size` to any non-relative unit you will override this internal adjustment. That's why, when doing this, you'll find that your monospace fonts suddenly look 18.75% larger.

### Language direction

The HTML `lang` and `dir` attributes control how text alignment and justification are handled but these attributes also impact how screen readers and [text-to-speech](https://www.w3.org/WAI/perspective-videos/speech/) software read and pronounce the text.

> When authors specify the correct natural language of content, user agents, including assistive technologies, can present text more accurately. Screen readers can load the correct pronunciation rules and braille tables for languages.
>
> -- _Method: HTML lang attribute indicates the language of text_, [WCAG 3 Methods](https://www.w3.org/WAI/GL/WCAG3/2022/methods/html-lang-attribute/)

Don't rely on the browser to infer the correct text direction from the language; it may guess incorrectly. 

> [!NOTE]
> The _visual appearance_ of text characters also depends on the `lang` attribute. For example, if you use a language declaration like this: `<html lang="zh">` for Chinese content, the unicode character `U+5B57` <span lang="zh">字</span> will rendered using the typical Chinese glyph style but if you set `<html lang="ja">`, **the same codepoint** will be rendered slightly differently <span lang="ja">字</span> using stroke dynamics that conform to Japanese typographic standards.

For short exceptions like a single paragraph rendered in a different language, Hebrew, for example, override those attributes on that section: `<p lang="he" dir="rtl">`.

## Testing notes

### Test summary

When evaluating a web page for accessibility of typography, add these checks to your usual testing process:

- Ensure that the body font is large enough to read comfortably. For most fonts, ensure a minimum size of 16px for body content.
- Ensure a line length that promotes comfortable reading. At most, 60 to 75 characters per line are acceptable, and aim for about 65 characters per line. Shorter lines are permitted for text, such as captions, marginal text, and forms.
- Ensure that the chosen body copy typeface is legible. Refer to the list of factors in this guideline.
- Check the document headings to define the content's hierarchy visually. Styles should allow the headings to stand out when the page is quickly scanned.
- Ensure a line height that can be comfortably read in relation to the font size. Body copy should be at least 1.5, headings about 1.3, and captions or short lines about 1.3.
- Ensure that the body copy is not fully justified. In languages read left-to-right, the copy should be left-justified, for example.
- Ensure that the text weight of the body copy is not too light to make it hard to read; a font weight of at least 400 is required for most fonts.
- Ensure that the font size of the body text can be overridden by adjusting the browser settings (if available). 

[^1]: Jenny M. Thomson, Gerhard Sonnert, Marc Pomplun, Chen Chen, Amanda Heffner-Wong (August 5, 2013). [Shorter Lines Facilitate Reading in Those Who Struggle](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0071161) 
[^2]: _Typographie: A Manual on Design_, Emil Ruder
[^4]: In Chrome go to _Preferences > Appearance > Customize fonts_. In Firefox, go to _Settings > Language and Appearance_, remembering to click the "Zoom text only" checkbox.
[^5]: _The Elements of Typographic Style_ Robert Bringhurst
[^6]: In Windows, go to the Magnifier setting under the _Ease of Access section in the Windows control panel_.
[^7]: Richard Rutter, [The Elements of Typographic Style Applied to the Web](https://texify.davidar.io/WebTypography/)
[^8]: Conrad Chavez, ["Rethinking the Pixel"](https://creativepro.com/rethinking-the-pixel-it-s-all-relative-now/)
[^9]: Presentation (video) _Don't Believe The Type! - axe-con 2021_, https://www.youtube.com/watch?v=h8IOqUl1zII
[^10]: Quoted from _[A Guide to Understanding What Makes a Typeface Accessible](https://medium.com/the-readability-group/a-guide-to-understanding-what-makes-a-typeface-accessible-and-how-to-make-informed-decisions-9e5c0b9040a0)_, Gareth Ford Williams
[^12]: _Design Guidelines for Web Readability_, Aliaksei Miniukovich, Antonella De Angeli, Simone Sulpizio, Paola Venuti
[^13]: _Extra-large letter spacing improves reading in dyslexia_, Zorzi, Barbiero, Facoetti, Ziegler
[^16]: "The working group feels that 200% is a reasonable accommodation that can support a wide range of designs and layouts and complements older screen magnifiers that provide a minimum magnification of 200%." _Understanding Success Criterion 1.4.4 Resize Text (Level AA)_, [WCAG 2.1](https://www.w3.org/WAI/WCAG21/Understanding/resize-text)
[^18]: _Contrast (Minimum)_, [Understanding WCAG 2.0](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html)
[^19]: Sample text from _Connecticut Yankee in King Arthur's Court_, a Novel by Mark Twain.
[^20]: _Understanding Success Criterion 1.4.10: Reflow_, [WCAG 2.1](https://www.w3.org/WAI/WCAG21/Understanding/reflow.html)
[^21]: _Understanding Success Criterion 1.4.12: Text Spacing_, [WCAG 2.1](https://www.w3.org/WAI/WCAG21/Understanding/text-spacing.html)
[^22]: _Success Criterion 1.4.8 Visual Presentation_, [WCAG 2.1](https://www.w3.org/TR/WCAG21/#visual-presentation)
[^23]: _[Change color contrast in Windows](https://support.microsoft.com/en-us/windows/change-color-contrast-in-windows-fedc744c-90ac-69df-aed5-c8a90125e696)_