---
name: ux-skills
description: UX guidance for app interfaces covering easing, staggered lists, press feedback, popup origin and loading placeholders. Use when building or reviewing screens, lists, buttons, bottom sheets, menus or loading states.
---

# UX skills

Apply these rules to every screen, whatever the UI toolkit.

## Easing

Anything that appears or pops up (bottom sheet, menu, dialog) MUST start fast and stop slow, so it arrives quickly and settles gently. MUST NOT use linear motion for appearing elements.

## Staggered

Use staggered appearance in every list where it is possible.

- MUST NOT display all items at once.
- MUST add a 50 ms delay after each item appears: item 1 at 0 ms, item 2 at 50 ms, item 3 at 100 ms, item n at (n − 1) × 50 ms.
- When a list appears after a loading placeholder, stagger the real items in instead of swapping them all at once.

## Press animation

Every clickable item and button MUST give visible feedback when tapped, so the user feels the widget knows it is clickable.

The feedback style is optional. Pick one or combine several:

- Size: the item becomes small on press and returns to normal size on release of the tap.
- Color effect: a color change or highlight effect while pressed.
- Any other press effect animation that shows the tap was received.

The point is the feedback, not the size change. MUST NOT leave a clickable item with no visible reaction.

## Origin

A menu or anything that pops up MUST appear from the widget the user tapped, not from another place.

- The popup appears on the side where the tapped widget is. Example: a popup menu tapped at the top right appears at the right.
- MUST NOT show it from an unrelated place such as the screen center.

## Loading

Use a shimmer in every loading place where it is possible. MUST NOT leave a loading place blank when a shimmer can be shown.
