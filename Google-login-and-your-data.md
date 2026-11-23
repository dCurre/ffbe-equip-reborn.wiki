# Google login and your data

Logging in is optional. Without it the site works, but nothing you enter is kept: the Units, Inventory and
Espers pages, saved teams and the "Only owned" builds need it.

## What is saved

Your data goes into a hidden **app folder** of your own Google Drive, as one JSON file per kind of data and per
game server (GL and JP are kept apart):

| File | Content |
|---|---|
| `units_<server>.json` | the units you own |
| `itemInventory_<server>.json` | your equipment, materia and vision cards |
| `consumables_<server>.json` | your consumables |
| `espers_<server>.json` | your Espers |
| `savedTeams_<server>.json` | the teams saved from the builder |

The site can only see its own app folder, not your other Drive files. The data goes straight from your browser
to Google Drive, and the site's code runs on GitHub Pages without a database of its own.

## What stays in the browser

- the theme (light or dark)
- a login token that lasts about an hour, and a session id used to renew it

## The renewal token

To keep you logged in until you log out, a small service of this site (a Cloudflare Worker) keeps the Google
renewal token. Logging out deletes it. The site never sees your Google password.

## Remove everything

- **Log out** from the site: deletes the renewal token and the token in the browser.
- To delete the data too, remove the app's access at
  [drive.google.com](https://drive.google.com/drive/settings), under Settings, Manage apps: there you can
  delete the hidden app data of FFBE Equip Reborn.
- If the login fails with a missing refresh token, remove the app's access at
  [myaccount.google.com/permissions](https://myaccount.google.com/permissions) and log in again.

The privacy page of the site, linked from its footer, has the full text.
