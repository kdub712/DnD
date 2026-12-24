# Dungeon table

A D&D map room with a Dungeon Master view and a player view. The whole site is one file, `index.html`. There is nothing to build or install.

## Test it on your computer

In the folder that holds `index.html`, run:

    python3 -m http.server 8000

(On Windows, `py -m http.server 8000`.) Then open http://localhost:8000

## Put it on GitHub Pages

1. Create a new repository on github.com.
2. Choose **Add file > Upload files** and add `index.html` and `README.md`. Commit.
3. Open **Settings > Pages**. Under "Build and deployment", pick **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. Wait a minute or two. The same Pages screen shows your site's address.

Do not upload your D&D book PDFs. The DM loads them in the browser, under Resources.

## Sign-ins

| Who | Username | Password |
|---|---|---|
| Dungeon Master | `DM` | `Master` |
| Player | `Kyle` | `Zuko` |
| Player | `Jesse` | `Kegg` |
| Player | `Mike` | `Weeks` |
| Player | `Adam` | `Meyer` |

These only choose which view opens. Anyone can read them in `index.html`.
To add a player, add them to the `PLAYERS` line in `index.html`, for example
`const PLAYERS={Kyle:'Zuko',Sam:'secret'};`. The **Player** name on their sheet must match the username.

## Test checklist

1. Open the site and sign in as DM.
2. Press **+ New** beside Players. Set the character name, and set **Player** to `Kyle`. Close the sheet.
3. Drag Kyle's card onto the map.
4. Open the site in a second tab of the same browser and sign in as `Kyle`.
5. Drag Kyle's token in the player tab. It should move in the DM tab.
6. Give XP on the DM's sheet. The level on Kyle's card should change.
7. Click Kyle's token, pick an attack, and check the range shading.

## What works on GitHub, and what does not

- **Works in one browser:** the map, sheets, player view, moves, XP and pictures. Data is saved in that browser only.
- **Does not work across devices:** a friend on their own computer sees an empty table. Shared saving came from Claude's hosting, which GitHub Pages does not have.
- **Does not work:** the D&D DM Q&A answers, which also need Claude.
- A new site starts empty. Maps and characters made in the Claude version do not come across.

## Credits

Icons from [game-icons.net](https://game-icons.net), CC BY 3.0. PDF reading by [pdf.js](https://mozilla.github.io/pdf.js/). Fonts from Google Fonts.
