# Аймшгийн лавлах — Betrayal at House on the Hill (Mongolian haunt reference)

A Mongolian-language reference site to keep open at the table while playing *Betrayal at House on the Hill* (2nd edition). Look up the haunt number from the table, tap its card, and read that haunt's instructions on a phone or laptop.

**«Толгод дээрх байшин дахь урвалт»** тоглоомын 50 аймшгийг монголоор, тоглолтын үеэр утсан дээрээ хурдан харах лавлах сайт.

## Pages

| Page | What it contains |
|---|---|
| **Нүүр** (Home) | The 10 core rules, the haunt selection table (room × omen → haunt number), the traitor for each haunt, and a glossary |
| **Дүрэм** (Rules) | A full rules guide in plain Mongolian: setup, turns, rooms, cards, dice, traits, the haunt roll, attacking, monsters, and a worked example. Two parts are interactive: a trait track you can move, and a haunt-roll simulator |
| **Урвагч** (Traitor) | 50 numbered cards with the traitor's instructions from the *Traitor's Tome* |
| **Баатрууд** (Heroes) | 50 numbered cards with the heroes' instructions from *Secrets of Survival* |

## Features

- **Flip-to-read cards.** Each card opens the full haunt instructions, starting with a one-line story and a highlighted win condition.
- **Search.** Find a haunt by number or by any word on the Traitor and Heroes pages.
- **Haunt table links.** Tap a number in the haunt table and choose the traitor or heroes version.
- **Switch sides.** From any haunt, jump to the other side's version of it, or step to the previous or next haunt.
- **Links to a single haunt.** Every haunt has its own address, such as `#traitor-26` or `#heroes-18`, so you can send someone straight to it.
- **Works on phones.** The layout is responsive, works with a keyboard (Esc closes, ← → step between haunts), and turns off animations when the device asks for reduced motion.

## Tech

A plain static site with no build step and no framework.

```
index.html      page, styles and script
table.json      haunt selection table, traitor list, glossary
traitor.json    50 traitor haunts (HTML)
heroes.json     50 hero haunts (HTML)
vercel.json     static hosting settings (optional)
```

Fonts load from Google Fonts. Everything else is in the repository.

## Run locally

The page loads its data with `fetch()`, so open it through a local server rather than as a file:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy

**Vercel:** import this repository with the framework preset set to *Other* and no build command, or run `npx vercel --prod` in the project folder.

**GitHub Pages:** go to Settings → Pages, set the source to the `main` branch and the root folder.

## Disclaimer

This is an unofficial fan project for personal use at the table. *Betrayal at House on the Hill* and its content belong to Avalon Hill / Hasbro, and this project is not affiliated with or endorsed by them. The Mongolian text is a fan translation and simplification of the haunt books, so you need a copy of the game to play.
