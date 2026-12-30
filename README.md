# Counter-Strike 2 market data

Six datasets from [cs2.sh](https://cs2.sh/). The market data ends on November 28, 2026. The item database uses the public schema from December 17, 2026.

| Dataset | Coverage | Download | SQL tables |
| --- | --- | --- | --- |
| [CS2 Item Database](https://doi.org/10.5281/zenodo.25775690) | A complete snapshot of Counter-Strike 2 items, collections, and variants. | [ZIP](https://zenodo.org/records/25775690/files/cs2-item-database.zip?download=1) | [DoltHub](https://www.dolthub.com/repositories/cs2sh/cs2-item-database/data/main/items) |
| [CS2 Skin Price History on Six Marketplaces](https://doi.org/10.5281/zenodo.25775779) | Daily bid and ask prices for 3,000 CS2 items from June through November 2026. | [ZIP](https://zenodo.org/records/25775779/files/cs2-skin-price-history.zip?download=1) | [DoltHub](https://www.dolthub.com/repositories/cs2sh/cs2-skin-price-history/data/main/daily_prices) |
| [CS2 Steam Community Market Sales, 2023-2026](https://doi.org/10.5281/zenodo.25775828) | Daily median sale prices and volume for 3,000 CS2 items on the Steam Community Market. | [ZIP](https://zenodo.org/records/25775828/files/cs2-steam-market-sales.zip?download=1) | [DoltHub](https://www.dolthub.com/repositories/cs2sh/cs2-steam-market-sales/data/main/steam_sales) |
| [CS2 Skin Market Indexes](https://doi.org/10.5281/zenodo.25775750) | Daily closing levels for the broad CS2 market and its main item categories. | [ZIP](https://zenodo.org/records/25775750/files/cs2-market-indexes.zip?download=1) | [DoltHub](https://www.dolthub.com/repositories/cs2sh/cs2-market-indexes/data/main/index_closes) |
| [CS2 Skin Float Premiums on CSFloat](https://doi.org/10.5281/zenodo.25776223) | Median sale prices by float range for 491 CS2 skins sold on CSFloat in November 2026. | [ZIP](https://zenodo.org/records/25776223/files/cs2-float-premiums.zip?download=1) | [DoltHub](https://www.dolthub.com/repositories/cs2sh/cs2-float-premiums/data/main/float_premiums) |
| [CS2 Marketplace Price Differences](https://doi.org/10.5281/zenodo.25775853) | Daily differences in closing asks for 3,000 CS2 items across six marketplaces. | [ZIP](https://zenodo.org/records/25775853/files/cs2-marketplace-price-differences.zip?download=1) | [DoltHub](https://www.dolthub.com/repositories/cs2sh/cs2-price-differences/data/main/price_differences) |

## Files

Each ZIP contains its tables in CSV and Parquet, a README with coverage and field definitions, and SHA-256 checksums. The item database also contains the original schema JSON.

## Item selection

The price history, Steam sales, and marketplace comparisons cover 3,000 market names. The sample contains 2,000 weapon skins, 300 knives, 200 gloves, 150 cases and capsules, 250 stickers and 100 other items. Within each group, cs2.sh ranked tradable items by Steam units sold from June 1 through November 28, 2026. Ties use market_hash_name in ascending order. Each wear, StatTrak or Souvenir version has its own market name. The selection excludes separate phase and pattern variants.

## Float premiums

Each row groups sales of the same skin and wear by float range. The premium is the percentage difference between the group’s median sale price and the median for that skin and wear. Groups with fewer than 20 sales are omitted. Stickers and patterns can also affect prices. The file contains 4,558 groups from November 1 through November 28, 2026. These groups represent 254,334 sales.

## Citation and license

Cite the DOI of each dataset you use.

The data in this release is available under CC BY 4.0. Credit cs2.sh, link to the dataset and https://creativecommons.org/licenses/by/4.0/, and indicate any changes. This license excludes third-party images and other material linked from the files.
