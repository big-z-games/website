# Big Z Games website

The website of Big Z Games, a small independent game studio: https://bigzgames.com

It is plain HTML and CSS, with no build step. GitHub Pages publishes the `main` branch.

## Structure

| Path | What it is |
|---|---|
| `index.html` | Front door: sends visitors to `en/` |
| `en/`, `fr/`, `pt/` | The whole site in English, French and Portuguese (Brazil) |
| `<language>/index.html` | Home page: the studio, its games and contact |
| `<language>/games/<game>/` | A game's page |
| `<language>/games/<game>/privacy/` | That game's privacy policy |
| `<language>/privacy/` | The website's privacy policy |
| `style.css`, `img/` | Shared by every page |

Folder names are the same in every language, so the language links always lead to the same page.

## Preview

With Node.js installed, run this in the project folder, then open http://localhost:8000

```
npx http-server -p 8000 -c-1
```

## Adding a game

Do these steps in all three languages:

1. Copy `games/tic-tac-toe-plus/` to a new folder and change its texts, images and links.
2. Write its privacy policy. Don't reuse another game's promises without checking them.
3. Add the game to the home page, and its policy to the list in `privacy/index.html`.

Keep a published game's address: Google Play links to its privacy policy.

## Rights

The Big Z Games name, logo, artwork and texts belong to Big Z Games. All rights reserved.
