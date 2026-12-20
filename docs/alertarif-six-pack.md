# Which shelf label would you check before opening?

[Français](./alertarif-pack.md)

Yesterday, a six-pack of A cost €10.80. Today’s update was supposed to change only the pack price. Here are the **single-bottle prices** after the import.

| Item | Yesterday | Today |
| --- | ---: | ---: |
| Bottle A | €1.80 | €10.80 |
| Bottle B | €2.40 | €2.40 |

Which label would you check first, and why?

<details>
<summary><strong>Show the answer</strong></summary>

**Bottle A** is six times as expensive, a 500% increase. In this example, the pack price was assigned to a single bottle. B is unchanged.

Check the barcodes for the single bottle and the pack against the intended prices before editing anything. A large increase alone does not prove a mistake.

</details>

## Reproduce the check in Alertarif for Windows

**Use an empty, isolated test database only.** Imports can change your catalogue. If you only have a live database, stick to the table above.

1. [Download the fictional CSV files and bilingual instructions](https://raw.githubusercontent.com/f-buisson/f-buisson/main/docs/Alertarif-Demo-Pack-6.zip) and unzip them.
2. Import `01-avant-before.csv` as a product list. Check that both bottles appear.
3. In the same database, import `02-apres-after.csv`. Compare the alerts with the answer above.

One item may have multiple warnings. If you see no increase, check the import order. The second file alone contains no previous prices.

[Explore Alertarif](https://f-buisson.com/en/alertarif)
