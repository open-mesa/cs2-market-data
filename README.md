# Counter-Strike 2 market data

Six datasets from [cs2.sh](https://cs2.sh/). The market data ends on November 28, 2026. The item database uses the public schema from December 17, 2026.

| Dataset | Coverage | Download | Browse |
| --- | --- | --- | --- |
| [CS2 Item Database](https://doi.org/10.5281/zenodo.25775690) | A complete snapshot of Counter-Strike 2 items, collections, and variants. | [ZIP](https://zenodo.org/records/25775690/files/cs2-item-database.zip?download=1) | [DoltHub](https://www.dolthub.com/repositories/cs2sh/cs2-item-database/data/main/items) · [Kaggle](https://www.kaggle.com/datasets/idomanteu/cs2-item-database) |
| [CS2 Skin Price History on Six Marketplaces](https://doi.org/10.5281/zenodo.25775779) | Daily bid and ask prices for 3,000 CS2 items from June through November 2026. | [ZIP](https://zenodo.org/records/25775779/files/cs2-skin-price-history.zip?download=1) · [ARFF](https://github.com/open-mesa/cs2-market-data/releases/download/2026-12/CS2-Skin-Price-History.arff) | [DoltHub](https://www.dolthub.com/repositories/cs2sh/cs2-skin-price-history/data/main/daily_prices) · [Kaggle](https://www.kaggle.com/datasets/idomanteu/cs2-skin-price-history) |
| [CS2 Steam Community Market Sales, 2023-2026](https://doi.org/10.5281/zenodo.25775828) | Daily median sale prices and volume for 3,000 CS2 items on the Steam Community Market. | [ZIP](https://zenodo.org/records/25775828/files/cs2-steam-market-sales.zip?download=1) · [ARFF](https://github.com/open-mesa/cs2-market-data/releases/download/2026-12/CS2-Steam-Market-Sales.arff) | [DoltHub](https://www.dolthub.com/repositories/cs2sh/cs2-steam-market-sales/data/main/steam_sales) · [Kaggle](https://www.kaggle.com/datasets/idomanteu/cs2-steam-market-sales) |
| [CS2 Skin Market Indexes](https://doi.org/10.5281/zenodo.25775750) | Daily closing levels for the broad CS2 market and its main item categories. | [ZIP](https://zenodo.org/records/25775750/files/cs2-market-indexes.zip?download=1) · [ARFF](https://github.com/open-mesa/cs2-market-data/releases/download/2026-12/CS2-Skin-Market-Indexes.arff) | [DoltHub](https://www.dolthub.com/repositories/cs2sh/cs2-market-indexes/data/main/index_closes) · [Kaggle](https://www.kaggle.com/datasets/idomanteu/cs2-market-indexes) |
| [CS2 Skin Float Premiums on CSFloat](https://doi.org/10.5281/zenodo.25776223) | Median sale prices by float range for 491 CS2 skins sold on CSFloat in November 2026. | [ZIP](https://zenodo.org/records/25776223/files/cs2-float-premiums.zip?download=1) · [ARFF](https://github.com/open-mesa/cs2-market-data/releases/download/2026-12/CS2-Skin-Float-Premiums.arff) | [DoltHub](https://www.dolthub.com/repositories/cs2sh/cs2-float-premiums/data/main/float_premiums) · [Kaggle](https://www.kaggle.com/datasets/idomanteu/cs2-float-premiums) |
| [CS2 Marketplace Price Differences](https://doi.org/10.5281/zenodo.25775853) | Daily differences in closing asks for 3,000 CS2 items across six marketplaces. | [ZIP](https://zenodo.org/records/25775853/files/cs2-marketplace-price-differences.zip?download=1) · [ARFF](https://github.com/open-mesa/cs2-market-data/releases/download/2026-12/CS2-Marketplace-Price-Differences.arff) | [DoltHub](https://www.dolthub.com/repositories/cs2sh/cs2-price-differences/data/main/price_differences) · [Kaggle](https://www.kaggle.com/datasets/idomanteu/cs2-marketplace-price-differences) |

## Files

Each ZIP contains its tables in CSV and Parquet, a README with coverage and field definitions, and SHA-256 checksums. The item database also contains the original schema JSON.

The [December release](https://github.com/open-mesa/cs2-market-data/releases/tag/2026-12) includes all six ZIP files and their [SHA-256 checksums](https://github.com/open-mesa/cs2-market-data/releases/download/2026-12/SHA256SUMS.txt).

## ARFF files

The five ARFF files contain the same rows as the corresponding CSV and Parquet tables. Each time series counts days from the start date in its file header. A question mark means a value is missing. The item database has six related tables and is available in the ZIP. Use [ARFF-SHA256SUMS.txt](https://github.com/open-mesa/cs2-market-data/releases/download/2026-12/ARFF-SHA256SUMS.txt) to check the ARFF downloads.

## OpenML

- [CS2 Item Attributes](https://www.openml.org/d/48767) covers all 50,347 items. To find an item’s market name, match `item_row` to its row in `items.csv` from the December 17 snapshot. The first row after the header is 1.
- [CS2 Skin Market Indexes](https://www.openml.org/d/48765) includes 11,648 daily closing levels.
- [CS2 Skin Float Premiums](https://www.openml.org/d/48766) uses `buff_id` for each skin. Match it to [openml-items.csv](https://github.com/open-mesa/cs2-market-data/releases/download/2026-12/openml-items.csv) to recover the full `market_hash_name`. The ARFF download above already includes the names.

### November 1-28, 2026

These three OpenML tables cover the same 3,000 items. Day 0 is November 1 and day 27 is November 28. Join the tables on `buff_id` and `day`. Include `marketplace` when matching prices to price differences.

- [CS2 Skin Price History](https://www.openml.org/d/48770) has 494,015 daily price observations across six marketplaces.
- [CS2 Steam Community Market Sales](https://www.openml.org/d/48768) has 82,914 daily summaries covering 22,788,557 units sold.
- [CS2 Marketplace Price Differences](https://www.openml.org/d/48769) has 406,928 comparisons with the Steam closing ask.

The full histories above start on June 1, 2026 for prices and price differences and January 1, 2023 for Steam sales.

## Item selection

The price history, Steam sales, and marketplace comparisons cover 3,000 market names. The sample contains 2,000 weapon skins, 300 knives, 200 gloves, 150 cases and capsules, 250 stickers and 100 other items. Within each group, cs2.sh ranked tradable items by Steam units sold from June 1 through November 28, 2026. Ties use market_hash_name in ascending order. Each wear, StatTrak or Souvenir version has its own market name. The selection excludes separate phase and pattern variants.

## Float premiums

Each row groups sales of the same skin and wear by float range. The premium is the percentage difference between the group’s median sale price and the median for that skin and wear. Groups with fewer than 20 sales are omitted. Stickers and patterns can also affect prices. The file contains 4,558 groups from November 1 through November 28, 2026. These groups represent 254,334 sales.

## Citation and license

Cite the DOI of each dataset you use.

The data in this release is available under CC BY 4.0. Credit cs2.sh, link to the dataset and https://creativecommons.org/licenses/by/4.0/, and indicate any changes. This license excludes third-party images and other material linked from the files.
