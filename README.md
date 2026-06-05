# LexiRater

Paste any text for instant readability stats — word count, reading time, grade level, character analysis.

## Features

- **Word count** — split by whitespace
- **Character count** — with and without spaces
- **Sentence count** — split on `. ! ?` followed by space or end
- **Paragraph count** — split on double newlines
- **Reading time** — based on average adult reading speed (238 wpm)
- **Flesch-Kincaid Grade Level** — color-coded readability score
- **Reading age** — FK grade + 5 years
- **Real-time analysis** — stats update as you type
- **Responsive editorial layout** — mobile-first, 320px to 1280px+

## Usage

Open `index.html` in any modern browser. No build step, no server needed.

Paste or type text into the textarea — all stats update live. The readability score is color-coded:

- **Blue** — simple text (FK < 6)
- **Green** — average readability (FK 6–12)
- **Red** — complex text (FK > 12)

## Tech

Vanilla HTML/CSS/JS with inline styling. Zero dependencies.

- Playfair Display (Google Fonts) for display typography
- Inter for body text
- CSS custom properties for theming
- Mobile-first responsive design with `clamp()` sizing

## Project Structure

```
index.html   — self-contained application
README.md    — this file
meta.json    — project metadata
```

## License

MIT
