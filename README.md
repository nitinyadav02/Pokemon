# Pikachu - Gen I Card

A responsive Pokémon hero card built with HTML and CSS. The page displays a Generation I Pikachu profile with a split yellow background, character artwork, navigation indicator, and menu control.

## Preview

Open `ny.html` in a web browser to view the page.

## Features

- Pikachu Generation I profile card
- Split two-tone yellow background
- Pokémon brand and menu controls
- Pagination counter and right-side indicator dots
- Responsive card layout
- External Pikachu artwork and Remix Icon menu icon

## Project Structure

```text
.
|-- ny.html
|-- ny.css
`-- README.md
```

## Getting Started

No build tools or package installation are required.

1. Clone or download this repository.
2. Open `ny.html` in a modern browser.

For the best development experience, serve the folder locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/ny.html`.

## Customization

The main visual properties are stored in `ny.css`:

- `.card` controls the card dimensions and corners
- `.bg-left` and `.bg-right` control the split background
- `.hero-content` positions the title and description
- `.pikachu-img` controls the artwork position and size
- `.dots` controls the pagination indicator

## External Resources

- Pikachu artwork: [Pokémon official assets](https://assets.pokemon.com/assets/cms2/img/pokedex/full/025.png)
- Menu icon: [Remix Icon](https://remixicon.com/)

An internet connection is required for the external artwork and menu icon to display.
