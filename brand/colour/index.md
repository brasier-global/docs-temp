# Colour

Two colours, not three. Orange is the one accent, and it sits on a warm neutral ramp against a near-black band.

## The accent

TokenValueUse

--color-signal#c74816Text and rules on paper. 4.8:1 on white.
--color-signal-bright#e95f21The logo orange. Large fills only.
--color-signal-deep#b34013Hover. 5.7:1.
--color-signal-soft#fdf0d5The one deliberately warm tint.

## The neutrals

A warm ramp, not a pure grey. A cold grey beside an orange accent reads as a
cold interface with a warm sticker on it; a warm ramp reads as one material.

TokenValueRole

--color-ink#18171dBody text. 17.8:1 on paper.
--color-muted#3a383dSecondary text. 11.6:1.
--color-faint#646163Tertiary. 6.1:1.
--color-rule#ecebeaHairlines.
--color-rule-strong#dcdbd9Borders that need to be seen.
--color-sunken#f7f7f5Recessed surfaces, code blocks.
--color-navy#050408The one near-black band.

## Status

TokenValueMeaning

--color-ok#0c7265Healthy
--color-warn#b34013Degraded
--color-stop#c52042Critical

> Orange is not a warning colourOrange is the brand accent, not a severity. Do not use it to mean "attention needed" — that is what the status ramp is for, and conflating them makes both unreadable.
