hdpantry suggests a best-before date for what you put into a container. This page explains what that date is worth and where it comes from.

> ⚠️ **The dates are estimates, not guarantees.** They help you keep track of what to eat first. Whether something is still good is always yours to check: look at it, smell it, and if in doubt throw it away. This holds above all for raw fish, raw meat and minced meat.

## How a date is suggested

1. From the name you type, hdpantry guesses the **kind of food** – "Provolone" is hard cheese, "Lachsfilet" raw fish, "Linsensuppe" a cooked dish. You can change it with one tap; hdpantry remembers your choice for that name.
2. The kind of food decides which **places of storage** suit it. The best place is preselected.

   | Shown as | Means |
   | --- | --- |
   | green | recommended |
   | orange | not recommended |
   | dashed border | cannot be chosen (raw fish in the pantry, for example) |

3. Kind of food, place and whether it is **vacuum-sealed** give a number of days, counted from the day the content went in.

A date you type yourself always wins and stays as it is. Names hdpantry does not recognise get the kind "Other" and no date.

## How the values were chosen

- Figures of German public bodies come first; where they give none, the FoodKeeper data of the U.S. Department of Agriculture.
- Where a source gives a range, its lower end is used; of two figures the more cautious one.
- None of these bodies publishes figures for the **zero-degree zone** or for food **vacuum-sealed at home**. Those values are the project's own cautious estimates:
  - the zero-degree zone: about one and a half times the fridge for fresh food,
  - vacuum: about twice the open value, and never more than 10 days for perishable food in the fridge.
- **Raw fish, seafood, poultry and minced meat get no extra time from vacuum-sealing while chilled** – some germs that matter there do not need air. The vacuum only helps them in the freezer.

The values are deliberately cautious and clearly shorter than the tables of appliance makers.

## Where to look them up

- In the app: **Settings → Guide values** shows the whole table; every value carries the number of its source.
- In the source code: [`src/lib/food/shelfLife.ts`](https://github.com/dvnkln/hdpantry/blob/main/src/lib/food/shelfLife.ts).

## Sources

- [Bundesamt für Verbraucherschutz und Lebensmittelsicherheit (BVL) – Lebensmittel richtig lagern](https://www.bvl.bund.de/DE/Arbeitsbereiche/01_Lebensmittel/03_Verbraucher/03_UmgangLM/01_LMkonservierenLagern/01_Lagerung/lm_lagerung_node.html)
- [Bundesinstitut für Risikobewertung (BfR) – Fragen und Antworten zu verdorbenem Fleisch](https://www.bfr.bund.de/fragen-und-antworten/thema/fragen-und-antworten-zu-verdorbenem-fleisch/)
- [Bundeszentrum für Ernährung (BZfE) – Lagerung](https://www.bzfe.de/einfache-sprache/kochen-und-aufbewahren/lagerung)
- [Bundesministerium für Ernährung und Landwirtschaft, „Zu gut für die Tonne!“ – Richtig lagern](https://www.zugutfuerdietonne.de/tipps-fuer-zu-hause/richtig-lagern)
- [Verbraucherzentrale – Fleisch: Haltbarkeit und Lagerung](https://www.verbraucherzentrale.de/wissen/lebensmittel/auswaehlen-zubereiten-aufbewahren/fleisch-das-muessen-sie-bei-haltbarkeit-und-lagerung-beachten-58928)
- [Klingshirn et al. (2025): Gefrierlagerung und Verbraucherverhalten, Hauswirtschaft und Wissenschaft](https://haushalt-wissenschaft.de/wp-content/uploads/2025/01/HUW_10_2024_Klingshirn_Gefrierlagerung.pdf)
- [U.S. Department of Agriculture, FSIS – FoodKeeper data](https://catalog.data.gov/dataset/fsis-foodkeeper-data) (public domain)

The values are part of the app.
