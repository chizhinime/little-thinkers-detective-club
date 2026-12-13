# The Chapter Journal

A responsive, multi-topic editorial blog built with plain HTML, CSS and JavaScript. Each article is a numbered chapter in a growing journal.

## Live website
https://little-thinkers-detective-club-gith.vercel.app

## Project files
- index.html — shared site shell and navigation
- styles.css — responsive editorial design system
- script.js — chapter data, homepage, archive, article pages and navigation
- DESIGN.md — visual direction and design tokens

## Publish a new chapter
Open script.js and add a new object to the ARTICLES array near the top. Use the next chapter number ("02", "03", "04"...) and a unique URL-safe slug. Include:
- number, slug, title and category
- excerpt (short summary for the homepage and archive)
- deck (the longer introduction at the top of the article)
- readingTime and coverWord
- content (the article HTML)

Write the content as a normal blog article using paragraphs, section headings, lists, blockquotes and optional note blocks. Add the newest chapter at the beginning of the array.

The site automatically displays the latest chapter on the homepage, adds it to the archive and topic filters, creates a shareable article URL, and connects chapters through previous/next navigation.

After committing the new chapter to GitHub's main branch, Vercel automatically deploys the update.

## Run locally
Open index.html in a browser. No build step, package manager or framework is required.