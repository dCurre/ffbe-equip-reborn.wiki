# Export and import data

My units, My inventory, My Espers and the builder's "Only owned equipments" option work from your own
collection. You can fill it by hand on those pages, or import it from a file on the **Data import** page.

## The file

The site reads the **full save** of [FFBE Offline](https://github.com/Elvlin/exvius-offline), the fan project
that lets you play the game offline. From that one file it takes:

- the **unit collection**: the units you own, with their TMR and STMR
- the **consumables**: the items that are used up (potions, tickets, fragments to awaken units, materials...), shown in the Items tab of My inventory
- the **inventory**: equipment, materia and vision cards
- the **Espers**: rarity, level and board

The Units, Inventory and Data import pages also accept the smaller files of the old FFBE Equip: a unit
collection, consumables, an inventory or Espers on their own.

## Import

1. Open the site and choose the server at the top (GL or JP). Your data is kept separately for each server.
2. Log in with Google. The import saves into your Google Drive, so it needs the login (see
   [[Google login and your data]]).
3. Open **Data import** from the menu.
4. Choose the file. The site works out by itself what it contains and lists what it found.
5. Start the import and wait until it reports that it is complete.

Do you make a tool that exports FFBE data? See [[Save file format]].

## Things to know

- **The import replaces your data.** After it, your collection on the site is the one of the file, not a
  merge with what you had. If you edited things by hand, export them first (the Units and Inventory pages
  have export buttons).
- Items, units or Espers the site does not know yet are **left out**. A later save imports them once the site
  knows them.
- A file that is empty, or that is not one of the formats above, is refused with a message.
