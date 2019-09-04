# Expected data format
## Columns
* translatorCode
* entityCode
* item: The primary language text for each item
* periods: one or more periods (any column name is accepted)

## Rows
* One row for each translatorCode-entityCode entry

## Example
    translatorCode,    entityCode, item,                2016, 2017, 2018, 2019
    assets.total,      Entity 1,   Total Assets,         100,  200,  300,  400
    liabilities.total, Entity 1,   Total Liabilities,     70,  170,  270,  370
or

    translatorCode,    entityCode, item,                Year 1, Year 2, Year 3, Year 4
    assets.total,      Entity 1,   Total Assets,           100,    200,    300,    400
    liabilities.total, Entity 1,   Total Liabilities,       70,    170,    270,    370