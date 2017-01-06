
Welcome to the Zyan Financial Statement Visualisation (zfsv) wiki. 

The zfsv website is [here](http://zyanfsv.appspot.com/).


# translatorCodes
These are the standard zfsv translatorCodes with their English display titles:

|translatorCode|Display Title (en)|Description|
|---|---|---|
|revenue.total |Revenue|Value for all the revenue. Used in [gross.profit] calculation|
|cost.revenue|Cost of Revenue|Value for all the direct costs of revenue. Used in [gross.profit] calculation|
|profit.gross|Gross Profit|[revenue-total]-[cost.revenue]|
||||
|cost.operating.research|R&D|Value for Research and Development costs|
|cost.operating.general|General & Admin|Value for General and Administration costs (excluding non-recurring)|
|cost.operating.nonrecurring|Non-Recurring|Value for all non-recurring operating costs|
|cost.operating.other|Other operating costs|Value for all other operating costs|
|cost.operating.total|Expenses|Sum of all (R&D, General, non-recurring) operating costs. Used in calculating [profit.ebit]|
||||
|profit.ebit|EBIT|Earnings before Income and Taxes|
||||
|cost.interest|Interest||
|cost.tax|Tax||
|cost.minorityInterest|Minority|Value for minority interests following [profit.ebit] calculation|
|cost.other|Other|Value for any other adjustments following [profit.ebit] calculation|
|profit.netIncome|Net Income||
||||
|assets.current.cash|Cash||
|assets.current.other|Other||
|assets.current.receivables|Receivables||
|assets.current.inventory|Inventory||
|assets.current.total|Current Assets|Sum of all current assets (cash, receivables, inventory, other)|
||||
|assets.noncurrent.investments|Investments||
|assets.noncurrent.property|Property and Equipment|Property, plant, and equipment|
|assets.noncurrent.goodwill|Goodwill||
|assets.noncurrent.other|Other||
|assets.noncurrent.total|Non-Current Assets|Sum of all non-current assets (Investments, property, other)|
||||
|assets.total|Total Assets|Current assets + non-current assets|
||||
|liabilities.current.payables|Payables||
|liabilities.current.debt|Debt|Short-term and current period long-term debt|
|liabilities.current.other|Other||
|liabilities.current.total|Current Liabilities|Sum of all current liabilities (Payables, other)|
||||
|liabilities.noncurrent.debt|Debt||
|liabilities.noncurrent.other|Other||
|liabilities.noncurrent.total|Non-Current Liabilities|Sum of all non-current liabilities (Debt, other)|
||||
|liabilities.total|Total Liabilities||
||||
|equity.stock.common|Common Stock||
|equity.retainedEarnings|Retained Earnings||
|equity.other|Other Equity||
|equity.total|Total Equity||


* Cashflow
    * Operating
|translatorCode|Display Title (en)|Description|
|---|---|---|
|cashflow.operating.receipts|Change in Receipts|Changes in operating receipts|
|cashflow.operating.costs|Change in Costs|Changes in operating costs|
|cashflow.operating.depreciation|Depreciation||
|cashflow.operating.other|Change in Other|Changes in any other operating cashflows|
||||
|cashflow.operating.total|Total Operating Cashflow|Sum of all operating cashflows|


    * Financing
|translatorCode|Display Title (en)|Description|
|---|---|---|
|cashflow.investing.receipts|Change in Receipts|Changes in investing receipts|
|cashflow.investing.purchases|Change in Purchases|Purchases of assets|
|cashflow.investing.investments|Change in Investments|Purchases of investments|
|cashflow.investing.other|Change in Other|Changes in any other investing cashflows|
||||
|cashflow.investing.total|Total Investing Cashflow||
||||
|cashflow.financing.receipts|Change in Receipts|Changes in financing receipts|
|cashflow.financing.costs|Change in Costs|Financing costs|
|cashflow.financing.debt|Change in Debt|Change in debt|
|cashflow.financing.other|Change in Other|Changes in any other investing cashflows|
||||
|cashflow.financing.total|Total Financing Cashflow||
||||
|cashflow.change.total|Total Cashflow Change||
||||
|cashflow.change.fx|Change in FX|Total effect of foreign exchange changes|
|cashflow.cash.start|Cash Start|Value of Cash at period start|
|cashflow.cash.end|Cash End|Value of Cash at period end|