Besides containers, hdpantry keeps **bought packs**: frozen peas, a jar of pickles, bread from the baker. A product is one line in your stock, however many packs of it you have.

## Containers or products?

| | Container | Product |
| --- | --- | --- |
| What it is | Something you fill yourself: a bag, a jar, a box | Something you buy packed |
| Recognised by | Its QR code or short code – or recorded by hand | Its barcode – or recorded by name, without a code |
| Shown as | A bag or jar with its fill level | Its pack with the number of packs inside |
| Best before | Suggested from the kind of food ([[Shelf life guide values]]) | As printed on the pack |

## Adding a product

1. Tap **Scan** and hold the barcode in front of the camera – or tap **Type in** and type the digits below the bars, or just the name (for bread without a code).
2. A product hdpantry knows opens **Add pack** right away. A new one asks for its name first – unless it was [looked up](#looking-up-names).
3. Choose where the packs go, the date and how many.

**The date**

- Pick month and year, as most packs print it – the year starts at the current one, and a month already past moves to next year. hdpantry counts it as the last day of that month.
- If the pack shows the day too, pick it in the first field; “–” means no day.
- No date at all is fine as well.
- **Stored since today** is a quiet line below: tap it for packs that have been in the freezer for a while.

**The brand** – optional, next to the name. Brands you used before show up as you type; one tap takes one. Each brand keeps one spelling: “QUIXO” and “quixo” become the brand you already have, and a new brand in capitals throughout is written “Quixo”. Changing only the spelling of a brand changes it for all its products.

**The packaging** – box, bag, can, jar, bottle or cup. hdpantry suggests one from the name and the kind of food; one tap changes it, and the product keeps it.

**The place** – the colours show how well each place suits the kind of food. Unlike containers, no place is locked: frozen spinach belongs in the freezer, even if fresh spinach does not. Names like “TK-Spinat” or “frozen peas” suggest the freezer by themselves.

## In your stock

- One line per product and place of storage, with the number of packs and the date of the one to eat first. The brand is a small tag behind the symbol of the place.
- **Everything of one brand:** tap its tag on a card or on the product page. Tap the tag with the ✕ to see everything again. The search looks at brands too.
- The product page lists every pack with its own date.
- **Eaten** takes the pack to eat first – or tap the symbol next to a pack to mark exactly that one.
- The pencil corrects name, note, kind of food, packaging and place, and the packs: their number, date and place. Fewer packs there is a correction, not “eaten”.
- Several packs with the same date send **one** reminder (see [[Notifications]]).

## Finding it again

**Type in** shows everything you recorded before – products and containers, the ones used last first. One tap adds a pack of what you buy every week. Typing narrows the list down, by name, short code or barcode digits.

A product recorded without a code can get its barcode later: product page → **Assign barcode**.

## Looking up names

> **Off by default.** Switch it on under **Settings → Products**.

When you scan an unknown barcode, hdpantry asks the free product database [Open Food Facts](https://world.openfoodfacts.org) about it, and the form starts filled in:

- the name – a variety is only included where the database has it in the name;
- the brand, in its own field;
- the kind of food and its symbol, from the description and kinds of the product;
- the freezer, for frozen food;
- the packaging, where the database says one thing only.

Change whatever you like. Each barcode is asked once; without an answer within a few seconds you simply type the name.

Only the barcode is sent, from your server. Details: [Privacy and security](Privacy-and-security#product-lookup).

## Settings → Products

- All products hdpantry knows, also those with nothing in stock.
- The pencil edits one, the bin deletes it with its packs and history – the next scan of its barcode adds it anew.
- **Delete all products** removes every product with its packs and history, after typing a confirmation word. Containers stay.
