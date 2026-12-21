# RoozBolour — UI Design Guide

## Visual direction
- Language: Persian; layout direction: RTL.
- Primary accent: emerald green / turquoise.
- Support both dark and light themes; the promotional concept uses a deep teal night background with luminous emerald accents.
- Use restrained glassmorphism: translucent cards, subtle borders, soft blur and clear text contrast.
- Rounded cards and compact, consistent iconography; avoid excessive glow behind text.
- Motion should be subtle and purposeful, with reduced-motion support.

## Main screens in the design concept
1. **Calendar** — Persian month grid starting Saturday, today highlighted, Fridays and official holidays visually distinct; show Solar Hijri, Gregorian and Hijri dates.
2. **Add event** — event title, date selection, reminder toggle and a prominent save action.
3. **Tools** — magnetic compass, date converter, biometric app lock, age and date-distance calculator.
4. **Settings** — theme, accent color, glass effect, animation, timezone and lunar-date adjustment.
5. **App lock** — biometric authentication screen with a clear fallback to device credentials.
6. **Date widget** — compact date card with legible Persian typography.

## Design tokens (suggested)
- Primary: emerald #00D6A0
- Deep background: #031B1B
- Surface: #0B3434
- Highlight: #65F5D0
- Text: #F4FFFC
- Muted text: #A9C6C0
- Radius: 20–28 dp for major cards; 14–18 dp for controls.
- Spacing: 8 dp base scale.

## Implementation notes
- Keep the existing app architecture and behavior; apply this guide to the existing screens rather than replacing working features.
- Ensure strong contrast in both themes and do not rely on color alone to communicate holidays or selection.
- Use native Android blur only where supported; provide a translucent-surface fallback on older Android versions.
- Validate the layout on compact and large screens, and test RTL text, font scaling and accessibility labels.

## Reference image
The promotional mockup should be stored in this folder as roozbolour-ui-concept.png when binary image upload is available.
