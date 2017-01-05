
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
||||
|cashflow.depreciation|Depreciation||
|cashflow.adjustments|Adjustments|Any operating adjustments to [profit.netIncome]|
||||
|cashflow.change.receivables|Change in Receivables||
|cashflow.change.inventory|Change in Inventories||
|cashflow.change.currentAssets|Change in other cashflows from current assets|excluding cash, receivables, and inventory|
||||
|cashflow.change.currentLiabilities|Change in other cashflows from current liabilities|excluding short-term debt|
|cashflow.operatingOther|Change in Other|Changes in any other cashflows from operating activities|
||||
|cashflow.operating.total|Total Operating Cashflow|Depreciation, adjustments,change in receivables, inventory, other current assets, change in other current liabilities|
||||
|cashflow.capex|Capital Expenditures||
|cashflow.change.investments|Change in Investments||
|cashflow.investingOther|Change in Other|Changes in any other cashflows from investing activities|
||||
|cashflow.investing.total|Total Investing Cashflow||
||||
|cashflow.dividends|Dividends||
|cashflow.change.currentDebt|Change in Current Debt||
|cashflow.change.noncurrentDebt|Change in non-current Debt|Change in debt not covered by [cashflow.change.currentDebt]|
|cashflow.financingOther|Change in Other|Changes in any other cashflows from financing activities|
|cashflow.financing.total|Total Financing Cashflow||
||||
|cashflow.totalChange|Total Cash Change||
||||
|cashflow.change.fx|Change in FX|Total effect of foreign exchange changes|
