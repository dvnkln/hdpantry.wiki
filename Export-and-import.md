hdpantry can write your whole stock into one file and read it back in. You find both under **Settings → Data**.

## What is in the file

- every container (its code, size and how it was recorded),
- what is inside each one, and the history of what was inside before,
- every product with its packs in stock and the packs eaten (see [[Products]]),
- what hdpantry has learned from your corrections (which kind of food and symbol belong to a name).

**Not** in the file: your username, your password, your logins and your settings. The file is plain text (JSON) and can be opened with any editor.

## Export

Tap **Download export**. The file is called `hdpantry-<date>.json`. Keep it somewhere safe – it is your backup.

## Import

1. Tap **Choose file** and pick an export file.
2. hdpantry shows what the file contains and what is in the app right now.
3. Type the confirmation word and tap **Replace stock**.

> ⚠️ **Importing replaces everything.** All containers, products, contents and history in the app are deleted and replaced by the file. Nothing is merged, and it cannot be undone. Download an export first if you are unsure.

Good to know:

- The file is checked completely before anything is deleted. If it is damaged, was changed by hand in a way that no longer fits, or comes from a newer version of hdpantry, nothing happens and the app says why.
- Account and settings stay as they are. After moving to a new installation, set language and colours again by hand.
- Files of older versions of hdpantry load as well; they simply hold no products.
- Files of up to 10 MB are accepted – far more than a household will ever need.

## Backing up the whole installation

The export covers your stock. To keep everything, including account and settings, use the backups described in [[Backups and restore]].
