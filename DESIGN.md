# The Chapter Journal — Design System

## Product direction
A general-purpose, chapter-based editorial blog. Each published chapter is a standalone article with a topic/category, title, excerpt, reading time and long-form content. The archive grows over time and chapter pages link to their neighbours. Topics are unrestricted: technology, education, critical thinking, creativity, science, culture, personal development, research and more.

## Audience and voice
- Curious readers who enjoy thoughtful, accessible long-form articles.
- Editorial voice: clear, intelligent, welcoming, useful and human.
- The visual identity must not imply a single age group, subject or course.
- Articles should read like normal blog posts, not interactive worksheets.

## Visual concept
Playful, high-energy editorial journal inspired by colorful contemporary home/lifestyle storefronts, adapted for a multi-topic publication rather than commerce.
- Warm cream surfaces with hot pink, sunny yellow, teal, occasional lilac and bold near-black contrast.
- Heavy uppercase sans-serif display typography, rounded panels, chunky outlines and offset shadows.
- Bright abstract geometric cover art and typographic motifs; no fixed mascot or single-topic imagery.
- Rounded article cards, pill labels and lively section bands balanced with a comfortable long-form reading column.
- Responsive layouts preserve the energetic palette without sacrificing readability.

## Tokens
| Token | Value | Use |
|---|---|---|
| Paper | #FFF8F3 | Site background |
| White | #FFFFFF | Inputs and neutral surfaces |
| Ink | #17131B | Primary text |
| Muted | #625A62 | Supporting text |
| Line | #F1DCE5 | Dividers and borders |
| Accent | #EC0875 | Links, labels and highlights |
| Soft | #FFF0A8 | Notes and bright panels |

## Typography
- Display, body and interface: DM Sans, using heavy weights for display hierarchy.
- Metadata: DM Mono.
- Article body: 16px with 1.85 line height on desktop.

## Information architecture
- Home: journal introduction, latest/featured chapter and recent chapter cards.
- Archive: complete chapter collection, topic categories and search.
- Article: category, chapter number, title, deck, reading time, long-form body, share actions and previous/next navigation.
- About: explains the publication and its flexible subject range.
- Static-host hash routes provide shareable article links without a backend.

## Publishing model
All posts live in the ARTICLES array at the top of script.js. Add one object per chapter with a unique number and slug, title, category, excerpt, deck, readingTime, coverWord and content. Article content accepts paragraphs, h2/h3 headings, lists, blockquotes and optional note blocks. Add the newest chapter at the beginning of the array. The homepage, archive, search, topic filters and previous/next links are generated from the collection.

## Responsive and accessible behaviour
- Mobile-first layout, collapsible navigation and flexible article grids.
- Native anchors, buttons and search input.
- Keyboard focus, skip link, semantic landmarks and reading progress.
- No hover-only functionality; reduced-motion preference is respected.
- No build tooling or dependencies required.

## Avoid
- Childlike mascot or detective-club styling as the global brand.
- Dashboard UI, excessive rounded cards, generic gradients or glassmorphism.
- Restricting content categories to one niche.
- Turning every article into a quiz or course module.
- Placeholder testimonials, fake author credentials or invented engagement statistics.