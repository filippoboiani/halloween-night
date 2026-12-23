# Halloween Night

An animated Halloween night for the living room screen. The page text is in Italian.

[Open it online](https://filippoboiani.github.io/halloween-night/)

The night runs by itself and moves through five places: a graveyard, a haunted house, a pumpkin field, a witches' clearing and Dracula's castle. The sound is off until you turn it on. The page has flashes and jump scares.

## Controls

| Input | Effect |
|---|---|
| Click | Ghost |
| ← → or 1–5 | Change place |
| G | Ghost |
| B | Bats |
| L | Lightning |
| S | Jump scare |
| W | Witch |
| R | Giant spider |
| K | Skeleton |
| Z | Zombie hands |
| C | Black cat |
| O | Eyes in the dark |
| M | Blood moon |
| F | Full screen |

## Use your own phrases

The phrases under the title come from a config file. Copy the template, then edit the copy:

```bash
cp phrases.example.js phrases.js
```

Git ignores `phrases.js`, so your phrases stay on your computer. Without this file, the page shows the template phrases.

## Run it

Open `index.html` in a browser. There is no build step and there are no dependencies. Only the fonts come from Google Fonts.
