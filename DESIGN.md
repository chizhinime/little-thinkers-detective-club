# Little Thinkers Club — Design System

## Creative direction
**The Little Thinkers' Detective Club** is a playful, character-led educational reading experience for young learners. It should feel like opening a beautifully illustrated activity book: curious, warm, tactile and encouraging — never like a corporate dashboard or a school worksheet.

## Audience and experience
- Primary audience: children around ages 5–7, with parents and teachers as supporting readers.
- Main task: read a short lesson, understand a concept, then practise it through low-pressure interactions.
- Voice: friendly, curious, clear, encouraging and never condescending.
- Mobile-first: comfortable on small Android screens, with large tap targets and readable line lengths.

## Visual principles
1. **Editorial, not app-dashboard:** strong chapter title, serif reading moments, generous whitespace and a clear reading column.
2. **Illustrated personality:** CSS-built detective character and small clue motifs; avoid generic stock imagery and excessive decoration.
3. **Warm paper:** creamy background, subtle borders, quiet cards and soft shadows.
4. **Learning by doing:** short explanations followed by sorting, choices and reveal interactions.
5. **Calm hierarchy:** one display typeface, one reading serif and one functional sans-serif.

## Colour tokens
| Token | Value | Use |
|---|---|---|
| Paper | #F7F3E8 | Main page background |
| Paper white | #FFFDF7 | Reading surface |
| Ink | #243B32 | Primary text |
| Forest | #245744 | Primary action and emphasis |
| Sage | #DCE9D9 | Supporting surfaces |
| Lime | #D7EF8C | Small highlights and badge |
| Sunshine | #F5C85C | Illustration accent |
| Sky | #DCECF0 | Secondary learning surface |
| Coral | #EF9B7E | Warm accent |
| Line | #D9DDCF | Dividers and borders |

## Typography
- Display: **Fredoka**, for chapter titles, card headings and friendly labels.
- Reading: **Literata**, for editorial emphasis, quotes and examples.
- Interface/body: **DM Sans**, for paragraphs, navigation, buttons and utility text.
- Body copy target: 14–16px desktop, 13–15px mobile; generous line-height around 1.7.
- Labels: compact uppercase text with letter spacing. Use sparingly.

## Layout
- Desktop: two-column hero; chapter content in a constrained reading column with a sticky chapter index.
- Tablet: collapse the chapter index above the reading column.
- Mobile: single-column layout; hide desktop navigation links; keep the chapter index horizontally scrollable.
- Use fluid type and spacing; avoid horizontal overflow.

## Components
- Header: restrained wordmark, section links and one primary action.
- Hero: oversized chapter title, concise intro, CSS detective illustration and reading-time cue.
- Chapter index: numbered links with active section state.
- Learning cards: fact, opinion and guess cards with distinct but related pastel surfaces.
- Mini-game: one statement per row, three labelled choices, immediate explanatory feedback.
- Case file: evidence summary and one decision point.
- Reveal list: native accessible disclosure elements.
- Badge: visual milestone with a clear claim action.
- Reading progress: thin fixed indicator at the top of the viewport.

## Interaction and accessibility
- All controls are native buttons, links, or disclosure elements.
- Keyboard focus is visible.
- Feedback is announced through ARIA live regions.
- Buttons lock only after a correct answer; incorrect attempts remain retryable.
- Respect reduced-motion preferences.
- Maintain strong contrast and touch-friendly controls.

## Avoid
- Generic AI gradients, glassmorphism, neon accents and over-rounded SaaS cards.
- Decorative emoji overload, random icon sets, fake testimonials and invented metrics.
- Long walls of text without an activity or visual pause.
- Hover-only interactions or tiny mobile tap targets.
- Stock character art that breaks the handmade editorial feel.