+++
draft = false
title = 'Accessible Design'
status = 'approved'
+++

> Identify a portion of the user interface that you designed.
>
> - How does your design adhere to one or more of the principles of accessible design?
> - How did you use validation tools (if at all) to ensure that your design was accessible?

## Accessible Design Sample

### Location

PRs [36](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/36) and [37](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/37), [`frontend/src/accessibility.css`](https://github.com/grinnell-csc324-fall-2026/room-reserve/blob/76cb9cb2e9df3d6d4059b473e28a86328c2656bb/frontend/src/accessibility.css), [`frontend/tests/accessibility.test.js`](https://github.com/grinnell-csc324-fall-2026/room-reserve/blob/76cb9cb2e9df3d6d4059b473e28a86328c2656bb/frontend/tests/accessibility.test.js)

### My contributions

I wrote the accessible version of the frontend based off Brian’s frontend code with Claude Code.

### Generative AI use

Claude Code helped me write this code.

### Competency Demonstration

We followed WCAG, the Web Content Accessibility Guidelines. It provided us the standard rules for making websites usable by people with disabilities. We tried to aim for level AA, the level most organizations are usually expected to meet.

I designed an accessibility mode, which is accessed with a button next to the account button. It is off by default, so the normal design does not change for anyone else. It turns on by itself if the person’s device is set to ask for more contrast, and the choice is saved by the device.

**What it changes:**

1. **Contrast**: the contrast ratio measures how different text is from its background, from 1:1 (identical) to 21:1 (black on white). WCAG requires 4.5:1 for text and 3:1 for shapes like status bars. In the mode, everything passes. For example, room locations went from 3.46:1 to 17.71:1.
2. **Not relying on color alone**: each room's status (Open, Taken or Locked) gets a word, an icon and a striped bar, not just a color. That way people who can't tell red from green can still read it.
3. **Keyboard use**: a thick, visible focus ring (the outline that shows which button is selected when using a keyboard).
4. **Touch**: larger tap targets, 44 pixels, for people with less precise movement.
5. **Size and motion**: text at least 15 pixels, and no animation, for low vision and motion sensitivity.

**How we checked it:**

1. **axe**: an automated tool that scans a web page for accessibility problems. We ran it on every screen, with the mode off and on. With the mode on, contrast failures dropped from 7 to 0. The first scan found 2 failures in my own mode, and PR 37 fixed them.
2. **Color blindness**: We compared screenshots through simulations of four kinds of color blindness.
3. **Keyboard**: We recorded the order the keyboard moves through the controls.
4. **Tests**: they check that every color pair in the mode meets the WCAG ratios.

**What’s left:** If time allows I still need to implement a screen reader which announces each room row with different words than the ones on screen, which confuses people who control the page by voice.

**Screenshots:**

{{< image-grid >}}
{{< image-card src="accessible-design/normal-design.webp" alt="The room list in the normal design, with a soft pink gradient background and light gray status labels" caption="Normal design" >}}
{{< image-card src="accessible-design/accessibility-mode.png" alt="The same room list in accessibility mode, with dark outlines, high-contrast text, and Open, Taken and Locked status labels that each have an icon and a patterned bar" caption="Accessibility mode" >}}
{{< image-card src="accessible-design/focus-ring.png" alt="Accessibility mode with a thick blue keyboard focus ring around the selected All button" caption="Keyboard focus ring" >}}
{{< /image-grid >}}

{{< image-grid >}}
{{< image-card src="accessible-design/color-blindness.webp" alt="A comparison grid of the normal design and accessibility mode under typical vision and four kinds of color blindness: deuteranopia, protanopia, tritanopia and achromatopsia" caption="Color-blindness simulation" >}}
{{< /image-grid >}}
