# Accessibility

Contrast, focus, motion and target size are part of the design, not a later pass.

## Contrast

PairRatioVerdict

ink on paper17.8:1AAA
muted on paper11.6:1AAA
faint on paper6.1:1AA
signal on paper4.8:1AA for text
signal-bright on paper3.4:1Large fills only, never text

## Focus

Every interactive element has a visible focus ring, offset so it is not
clipped by a container. Focus is never removed without a replacement.

## Motion

Animation is limited to short transitions. prefers-reduced-motion
disables all of it, including smooth scrolling.

## Target size

Interactive targets are at least 24×24 CSS pixels, and 44×44 where they are
primary actions on touch.
