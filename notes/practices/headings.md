---
title: Headings
description: Headings organize your content and improve navigation. We explain how to add headings that are clear and accessible.
section: practices
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
  published: "2023-08-30"
  changes:
    "2024-08-07": Added tip regarding exceptions to the don't-skip rule.
assets:
  css: [ "_pages/pro/demos/headings/headings.css" ]
---

## Introduction

Headings create a hierarchy of information and indicate the importance of various sections within a document. A well-thought-out and presented heading structure serves as a table of contents of a web page, making it easier for all users to navigate and find relevant information.

## Designer notes

Your heading structure should resemble an outline of the web page's content. To create an accessible heading structure, consider these best practices:

- **One Main Heading:** Designate one main heading ( using the `<h1>` element) for the web page, ensuring it concisely summarizes its main content. [^2]
- **Avoid Misusing Heading Styles:** Refrain from using styles that look like headings for non-heading purposes, such as for emphasis or pull-out quotes. Headings should be semantically coded as HTML heading elements to be recognized by assistive technology and be consistently visually distinct to be easily picked out from the surrounding content.
- **Hierarchical Structure:** Organize your content to follow an outline with a clear, logical hierarchy. Each section and subsection should visually indicate its increasing specificity from the main heading (level 1) down to the most specific subheading (level 6). This ranking approach provides a hierarchy that simplifies navigation for users of assistive technologies.
- **Simplicity and Relevance:** Keep headings concise yet informative. Strive to summarize the main idea of the content. Ideally, users should be able to scan the headings and get a complete overview of your page's content.

### Headings as navigation

Screen reader software will allow users to see a list of just the headings and to navigate by jumping directly to a specific heading. [^4] Keeping the total number of headings to a reasonable level, using descriptive but concise headings, and organizing headings logically and hierarchically will all make this much easier.

:::figure
<picture style="padding:0.4rem">
  <source srcset="/static/img/guides/headings/headings-navigation-example.webp" type="image/webp"> 
  <img src="/static/img/guides/headings/headings-navigation-example.jpg" style="width:100%; max-width:40rem" alt="">
</picture>

-- The VoiceOver screen reader presents a menu that allows the user to scan and navigate the web page by its headings.
:::

Be aware that screen readers may truncate navigational menus to about 50 characters, so it's important to _front-load_ your heading text so that the most specific and relevant words are near the beginning. For example, on a recipe website, to introduce a section about avocados use the text "Avocado Recipes We Think You and Your Whole Family Will Love" rather than "Recipes We Think You and Your Whole Family Will Love Using Avocados."

### Headings and visual styles

Sighted users visually scan a web page before diving in and reading specific parts. [^3] Headings provide a useful and well-understood map of the available content. Use a consistent visual style that makes each heading stand out and conveys each level's relative hierarchy; i.e., main headings should appear more visually prominent than subheadings.

HTML provides semantic markup tags that should be used as the foundation of all headings. Web browsers will apply default visual styles in the absence of any CSS. This can happen, for example, when the user enables "reader mode" in their web browser.

In the Chrome web browser, the default styles for each heading are:

- `<h1>`: `font-size 32px`
- `<h2>`: `font-size 24px`
- `<h3>`: `font-size 18.72px`
- `<h4>`: `font-size 16px`
- `<h5>`: `font-size 13.28px`
- `<h6>`: `font-size 10.72px`

:::figure
<picture style="padding:0.4rem">
  <source srcset="/static/img/guides/headings/default-headings.webp" type="image/webp"> 
  <img src="/static/img/guides/headings/default-headings.jpg" style="width:100%; max-width:32rem" alt="">
</picture>

-- A web page showing samples of each heading tag, level 1 to level 6, with the default browser styling and demonstrating the relative sizes of each heading.
:::

> [!NOTE]
> The default general text size in this browser is `16px` so the `<h5>` and `<h6>` elements appear smaller but bolder than the surrounding body text.

### Avoid All Caps

Assistive technology tools may interpret a series of all capital letters as an acronym and pronounce each individual letter. Words written in all capitals are hard to read by many people with dyslexia, [^1] who benefit from distinctive letter and word shapes.

The example below shows how words become block-shaped when written in all capitals.

```html
<!-- don't do this -->
<h1>EIGHT GREAT FRESH PASTA BAKES</h1>
```

When giving headings their more prominent visual styles, stick to using larger font sizes, higher-contrast colors, and emboldened text. This will generally be easier to read than text that uses all capitals, italics, or underlines.

:icon[flag] Learn more about accessible typography in our [Typography](/pro/guides/practices/typography) Guide.

## The handover

As part of the requirement for [a designed accessible experience](/guides/principles/designed-experience), you should confirm the design documentation for headings has defined:

- Which design elements are intended to be semantically marked up as headings?
- The style to be applied to make headings visually distinct, including specific styles for each level.


## Developer notes

### HTML

#### Use the `<h1>` element for the main heading

Screen readers and other assistive technologies often use the `<h1>` element to understand the main subject of a web page. The text of the `<h1>` element should be a descriptive and concise summary of what that particular page is about, similar in purpose to the `<title>` element.

For example, don't use an `<h1>` element to mark up navigation or general site-wide branding elements at the top of every page.

```html
<!-- don't do this -->
<header>
  <h1>The Cooking Website</h1>
</header>
<main>
  <h2>Choosing the Perfect Rice Cooker</h2>
    <h3>What size will you need?</h3>
    ...
</main>
```

The `<h1>` element does not need to appear as the first heading on a web page but should be positioned to be the first semantic element inside a region denoted with using the `<main>` element.

```html
<header>
  <h2>The Cooking Website</h2>
</header>
<main>
  <h1>Choosing the Perfect Rice Cooker</h1>
    <h2>What size will you need?</h2>
    ...
</main>
```

#### Don't repeat yourself

Keeping headings within a level unique will help readers scan and navigate to the specific content they are interested in. This is particularly true for screen reader users who may distill a page down to just a list of its headings, for example, a list of all the `<h2>` elements, when navigating.

```html
<!-- don't do this -->
<h1>Our Products</h1>
  <h2>Limited offer</h2>
    <h3>Super juicer</h3>
  <h2>Limited offer</h2>
    <h3>Smoothie machine</h3>
```

```html
<!-- do this -->
<h1>Our Products</h1>
  <h2>Limited offers</h2>
    <h3>Super juicer</h3>
    <h3>Smoothie machine</h3>
```
 
#### Heading rank should be hierarchical

Structure heading levels like a good outline, from the most general, using the `<h1>` element, down to the most specific, using the `<h6>` element.
 
```html
<h1>Our Products</h1>
  <h2>Kitchen Appliances</h2>
    <h3>Countertop Cookers</h3>
      <h4>Personal Quick-Veggie Steamer</h4>
      <h4>Mini Electric Hibachi Grill</h4>
```
    
#### Avoid skipping down

You should try to maintain the heading rank in order from high (level 1) down to low (level 6), without skipping down a rank when opening a new level. This will aid users of assistive technology who are likely to navigate the document by moving down the heading list and will wonder where any missing headings are.
    
```html
<h1>About Us</h1>
  <h2>Our Story</h2>
      <!-- Did I miss an h3 somewhere? -->
      <h4>History</h4>
        <h5>Our first shop</h5>
  <h2>The team</h2>
```

```html
<!-- do this -->
<h1>About Us</h1>
  <h2>Our story</h2>
    <h3>History</h3>
      <h4>Our first shop</h4>
  <h2>The team</h2>
```

The following code can be used for testing to highlight any headings that are out of order; it adds an `out-of-order` class to heading elements that skip a level.

```css
.out-of-order {
  outline: 3px dashed red;
}
```

```js
document.querySelectorAll('h1, h2, h3, h4, h5, h6')
  .forEach((h, i, headings) => {
    if (
      i > 1 &&
      headings[i - 1].tagName[1] - h.tagName[1] > 1
    ) {
      h.classList.add('is-invalid')
    }
  });
```

> [!TIP]
> There are exceptions to the "don't skip" rule in cases where it makes the page easier to use and understand. For example, for global elements like site navigation or a table of contents, it's better to keep the heading levels consistent, even if it means skipping levels in the overall structure.

#### Headings should precede their content

The source code position of a heading element has semantic implications. If, for visual styling reasons, you need a heading to appear below (or after) some meaningful content that the heading describes, be aware that rearranging the source order changes the screen reader experience.

:::figure
<picture>
  <source srcset="/static/img/guides/headings/card-heading.webp" type="image/webp"> 
  <img src="/static/img/guides/headings/card-heading.svg" style="max-width:24rem;" alt="A generic design mock-up using placeholder image above a heading and some text.">
</picture>

-- A component design that shows a related image positioned above (or before) the heading that introduces it.
:::

Placing the related image before the heading in the source code breaks the semantic relationship. Screen reader users who navigate by heading will arrive without hearing about the related image sitting above (or before) the heading. If the image is meaningful content, the user might wonder what the heading refers to.

Suppose the related image is not essential to the meaning of the content (it's merely a bit of visual decoration, perhaps). In that case, the best approach is to set its `alt` attribute to an empty string, making it ignored by screen readers. You can then place it anywhere in the source code.

On the other hand, if the heading loses meaning without its related image (or the text set using the `alt` attribute), you can position the image under the heading in the source code but use CSS flexbox to keep the visual arrangement of the image at the top.

```css (_pages/pro/demos/headings/headings.css)
```

```html (_pages/pro/demos/headings/headings.html)
```

:::div{.demo}
  {{ include "_pages/pro/demos/headings/headings.html" }}
:::

#### Prefer native heading elements

Generally, the native semantic heading elements are more straightforward and better supported than any alternative and should be your first choice. In exceptional cases where you cannot use a native heading element, WAI ARIA (Web Accessibility Initiative - Accessible Rich Internet Applications) provides the `role` and `aria-level` attributes which can be applied to a generic element, such as a `<div>` element.

In this example, the HTML author needs a heading level beyond that provided by the `<h6>` element, so they cannot use a native heading element.

```html
<!-- Do this only when necessary -->
<div role="heading" aria-level="7">Need support?</div>
<p>Our support team is standing by...</p>
```

#### Headings as labels

In some cases, where a web page section would benefit from an accessible label, a heading within that section is a logical choice.

The example below shows a web page with two footers, one for the article and a second shared across the entire website; each uses ARIA to provide an accessible label for their page section. In the first case, the visible heading is the most logical content to use as the label. 

```html
<footer aria-labelledby="footer-heading">
  <h2 id="footer-heading">Related articles about vegan cooking</h2>
  ...
</footer>
<footer aria-label="Other links across our site.">
  ...
</footer>
```

### Headings with a subtitle

It is common for authors to give an article a title plus a subtitle. Don't use a heading element to markup a subtitle, as shown in the example below.

```html
<!-- don't do this -->
<h1>Smoky Tofu Kebabs</h1>
<h2>A delicious vegetarian alternative to meat kebabs</h2>
```

This is a confusing misuse of the semantics of the `<h2>` element. But how should a subtitle be marked up, then? One possible approach is using the `<hgroup>` element, which combines a heading element with one or more related paragraphs.

```html
<hgroup>
  <h1>Smoky Tofu Kebabs</h1>
  <p>A delicious vegetarian alternative to meat kebabs</p>
</hgroup>
```

Support for the `<hgroup>` element is not implemented by any assistive technology; it is presented simply as a heading and a paragraph. To clarify the intended semantics for screen reader users, we can add the ARIA `role` and  `aria-roledescription` attributes, as shown in the example below.

```html
<hgroup role="group" aria-roledescription="Heading group">
  <h1>Smoky Tofu Kebabs</h1>
  <p aria-roledescription="subtitle">A delicious vegetarian alternative to meat kebabs</p>
</hgroup>
```

Be careful not to overuse this technique unless it is shown to be helpful to your screen reader users; it can add unappreciated complexity to a simple heading.

> [!WARNING]
> Some accessibility checkers may warn that the `<hgroup>` element is "deprecated or obsolete" because it was at one point. But it was redefined in 2020 and is now documented in the [WHATWG specification](https://html.spec.whatwg.org/#the-hgroup-element) and [valid in all modern browsers](https://caniuse.com/?search=hgroup).

## Testing notes

### Test summary

When evaluating a web page for icon accessibility, add these checks to your usual testing process:

- Check that all content that may be considered part of the main body of the page has a heading.
- Check that all headings are correctly nested. When the heading level increases, it should be in numerical order - e.g., using the elements `<h1>`, `<h2>`, and `<h3>` sequentially to create a hierarchical heading structure. (Note that the first heading on the page is not required to be an `<h1>` element.)
- Check that headings levels are not skipped down. For example, don't go from an `<h2>` element directly to `<h4>`, skipping `<h3>`.
- Check that no more than one `<h1>` element is used. It is best practice only to use one main heading per page to signify the primary topic.
- Check that the heading text is descriptive of the content it introduces.
- Check that the heading text is concise but informative. Avoid very long headings. The most relevant words in the heading should be nearer the beginning.
- Check that the same heading text at the same level is not repeated.
- Test using a screen reader. See if headings are announced correctly and in a logical order. Test with multiple screen readers.
- Check that headings are visually distinct and easy to recognize as headings compared to the surrounding content.
- Test in reader mode. Check that all headings visible are displayed as expected.

[^1]: "Avoid using all capital letters and uppercase letters for continuous text. Lowercase letters are easier to read." [_Creating a dyslexia friendly workplace_, The British Dyslexia Association](https://www.bdadyslexia.org.uk/advice/employers/creating-a-dyslexia-friendly-workplace/dyslexia-friendly-style-guide)
[^2]: When writing your text for an `<h1>` element, focus on the user experience, not how it may affect your search engine rankings. John Mueller of _Google Webmasters_ explains, "Google systems work with one H1 heading, multiple H1 headings, or just styled pieces of text without semantic HTML at all. In short, when thinking about this topic, SEO shouldn't be your primary objective." [John Mueller (YouTube Video)](https://youtu.be/zyqJJXWk0gk?feature=shared)
[^3]: A [study conducted by the Nielsen Norman Group](https://www.nngroup.com/articles/applying-writing-guidelines-web-pages/) found that a majority of users reported a preference for web pages designed to be easily scannable.
[^4]: For example, a user of the JAWS (Job Access With Speech) screen reader can press the keyboard combination <kbd>insert</kbd> <kbd>F6</kbd> to hear a list of all the web page headings. The navigation quick key <kbd>H</kbd> will move to the next heading. And the navigation quick keys corresponding to the heading level, the numbers <kbd>1</kbd> through <kbd>6</kbd>, will jump to the the heading at that level.