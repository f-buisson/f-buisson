# WooCommerce price checks before a CSV update

[Download the free Excel workbook (French interface)](https://raw.githubusercontent.com/f-buisson/f-buisson/main/docs/Controle-Tarifs-F-Buisson.xlsx) · [Guide en français](./woocommerce-prix.md)

Compare up to 500 rows per list by SKU, even if the rows are in different orders. The workbook runs locally and contains no macros. It does not update your store. **Never import the workbook into WooCommerce.**

1. Open **Exemple** to try the sample. Coffee goes from €4.80 to €6.00. A 25% increase can simply mean a promotion ended.
2. Keep the [original WooCommerce export](https://woocommerce.com/document/product-csv-importer-exporter/) intact. Use unique text SKUs, preserving leading zeros. Matching ignores case. Use the same unit and positive euro prices excluding tax on both sides.
3. In **Contrôle**, paste values only. New SKUs and prices go into A and B. Original SKUs and prices go into G and H. B3 sets the threshold, initially 25%. Keep matching items in the same batch.
4. Open **Bilan**. The top section covers your lists. The bottom section uses sample data. Clear filters before following a row number. Check duplicates and invalid prices before interpreting **Hausse** (increase) and **Baisse** (decrease).
5. Check pack sizes and promotion dates manually. Correct the source file only after confirming the change.

For recurring CSV price checks, [explore Alertarif for Windows](https://f-buisson.com/en/alertarif?utm_source=github&utm_medium=referral&utm_campaign=sku_guide). The workbook works independently.

[Exercise without Excel · Spot a pack price on a single item](./alertarif-six-pack.md)
