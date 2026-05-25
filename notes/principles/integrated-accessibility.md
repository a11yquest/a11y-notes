---
title: Integrated Accessibility
description: Reducing the cost and improving the efficacy of accessibility delivery by taking an integrated approach.
section: principles
layout: layouts/article.vto
meta:
  contributors:
    author: [michael]
    technical reviewer: [ian]
  published: "2023-05-15"
---

## Introduction

The quality of the product we deliver is _everyone's_ responsibility.

This principle guides and explains the concept of integrated accessibility and accessibility quality assurance; no single person or team can add missing accessibility into a product that wasn't designed, authored, and built to be accessible. 

The more effective approach is to delegate each role in the process to be responsible for the accessibility concerns that they have control over.

An applied example of this philosophy is the Gov.UK website:

> "We just wanted GOV.UK to be as accessible as possible, which is why inclusive design is one of our design principles. It's also the reason why we consider accessibility to be everyone's responsibility, why we follow accessibility guidelines, and why we test everything we do with older and disabled people."
>
> -- Tom Loosemore, quoted on [_GOV.UK accessibility: beyond box-ticking_, by Léonie Watson](https://gds.blog.gov.uk/2013/02/11/beyond-box-ticking/)

## Areas of responsibility

Below is an example of how to integrate four areas of accessibility responsibility into each different team based on areas of expertise. 

### Implementation Checks

These checks are made on the code that implements a feature. These seek to identify barriers in the markup, scripting, styling code or other implementation-specific resources. Such checks are most likely to be the domain of **Software Developers**. Many, but not all, of these checks, may be automated and included in the existing functional and non-functional testing already conducted at this stage of the product cycle.

#### Examples

- Does the implementation validate against relevant standards?
- Does the implementation conform to relevant legal and organizational requirements and regulations for accessibility? 
- Is the implementation compatible with all supported assistive software and devices?
- Is the implementation compatible with its core purpose on functionally limited or restricted client software?

### Usability Checks

These checks seek to reveal barriers relating to operating and interacting with the web component. These checks challenge assumptions about which devices and interactions users use web components. This testing is likely to be the domain of **UX Designers**. Some of these checks, but not all, may be automated.

#### Examples

- Can the feature be operated efficiently by the supported range of assistive software and devices, such as a keyboard or voice control?
- Can disabled users complete typical tasks efficiently, on par with users who are not disabled?
- Can users identify and correct errors easily, regardless of using assistive software or devices?
- Does the feature remain usable for its core purpose even when the client software or hardware is functionally limited or restricted in typical ways?
- Is keyboard focus controlled appropriately so a user navigating by keyboard does not get lost or trapped?

### Interface Checks

These checks are traditionally concerned with a user's experience of the visual elements in an interface, but, crucially for accessibility, it should also consider the interface as experienced by users who may be unable to see it at all, who are partially sighted, have limited sight in terms of contrast or color perception, or who use magnifiers or filters to augment their vision. Other interface elements, such as sound or animation, are considered against the supported range of possible user abilities. These checks are likely to be the domain of **UI Designers**. Some of these checks may be automated, such as measuring relative contrast and checking for the presence of alternative content formats on visual elements. User testing with people having a range of disabilities will also be helpful.

#### Examples

- Are the interface elements appropriately easy to identify, recognize and learn regardless of assistive software or devices?
- Are critical web features such as links, buttons, headings, forms, and lists presented in a way that can be identified as such by their appearance or when using a screen reader?
- Do elements identified by color provide alternative ways of perceiving their meaning?
- Has the user journey been deliberately considered and designed to be satisfying and effective for users with each of the supported types of disability?
- Can users easily determine where they have navigated and how to navigate away or back at any time?
- Do elements that automatically change over time allow users to control the interaction at their own pace?
- Are elements that flash or have looping animations limited or controllable to prevent distractions or photosensitive epilepsy symptoms?
- Is it possible for users who navigate by keyboard to easily identify which element currently has focus and to easily predict where focus will go next?
- Is a visible label present for all interactive elements so that it is obvious what such elements are for and what they are called?
- Do adjacent elements have enough contrast to be recognized by users with low contrast or color perception?

### Content Checks

Barriers that come from content production are primarily avoided by skillful copywriting and editing. Having well-considered standards and style guides for writers and visual content producers is vital. Additionally, in the case of web pages, content management systems add another layer in which accessibility barriers must be monitored. These checks will likely be the domain of **Information Architects**, **Copywriters**, **Editors**, and **CMS Operators**. Some of these may be automated, for example, by using software to measure the complexity of sentences or vocabulary level.

#### Examples

- Is the content logically ordered and organized to be easily scanned and navigated?
- Is the page title descriptive of the content specific to this page?
- Is the language used on the page defined in the page metadata?
- Is the wording, icons, and imagery clear and easily understood for users with each of the supported types of disability and by people of varying class, education, and cultural backgrounds?
- Is the arrangement and grouping of words, sentences, and paragraphs conducive to ease of reading and understanding?
- Are the words or images used inclusive such that they don't unnecessarily exclude, stereotype, or disparage disabled people?
- Is the information available to more than one mode of perception, each having comparable meaning in the overall article or page?
- Considering how content may be extracted and selectively presented by assistive technologies, will each element still be easily understandable in that context?

## Automation Tools

> "Even if they do detect a barrier, sometimes the results they give will be inconclusive or require further investigation. Or even just wrong."
>
> -- [Gov.UK Accessibility in government](https://accessibility.blog.gov.uk/2017/02/24/what-we-found-when-we-tested-tools-on-the-worlds-least-accessible-webpage/)

There are many tools available that can help with accessibility checks. These can reduce the burden of running checks by quickly flagging specific accessibility problems, but no automated tool can detect every kind of barrier.

This fact was demonstrated when a Gov.UK Digital Service study found that automated tools failed to identify a large minority of errors in their test case. [^1] Even vendors of popular automated testing tools point out that these tools can only be expected to identify fewer than six out of ten [^2] accessibility issues.

Automated tools can be a good way to augment your overall testing strategy but can not substitute for manual testing. Define your strategy for conducting regular accessibility checks to include automated tools where appropriate, but also ensure that each team is trained and supported to carry out necessary manual checks.

[^1]: "While the tools [we tested] picked up the majority of the accessibility barriers we created – 71% – there was a large minority that would only have been picked up by manual checking." [What we found when we tested tools on the world's least-accessible webpage](https://accessibility.blog.gov.uk/2017/02/24/what-we-found-when-we-tested-tools-on-the-worlds-least-accessible-webpage/), 2017.
[^2]: "Deque Study Shows Its Automated Testing Identifies 57 Percent of Digital Accessibility Issues, Surpassing Accepted Industry Benchmarks." [Deque Blog Post](https://www.deque.com/blog/automated-testing-study-identifies-57-percent-of-digital-accessibility-issues/), 2021.