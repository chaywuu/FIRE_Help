# 💼 Holdings Management ᴾᴿᴼ

Holdings management is a members-only feature; please [upgrade to membership](https://help.fireapp.me/pro.html).

Holdings management is for managing stock investment assets. By recording buys, sells, and dividends/share distributions, it automatically calculates your holding quantity, cost, market value, and profit/loss — no need to maintain the asset balance manually. FIRE updates the balance based on market prices with a T+1 delay.

## Adding a Holding

![Asset image](/images/holding/holding1.png)

Go to the detail page of a "Stock" asset, then tap "Add Holding" in the "Add Entry" menu in the top-right corner:

* Search by security name or code (supports A-shares, Hong Kong stocks, US stocks, and other markets; results are labeled with their market)
* After picking the investment, fill in the buy price, quantity, and fee (fee is optional)
* Buy amount = quantity × price + fee; after saving, a "Security Buy" bill is generated automatically

Buy and sell bills are not counted in income/expense statistics; dividends are counted as income.

## Adding a Transaction

![Asset image](/images/holding/holding2.png)

Tap a holding to enter its detail page, then tap "Add Transaction" at the bottom and choose "Buy", "Sell", or "Dividend/Distribution" to record an additional transaction for that security — the security is pre-selected, so no need to search again:

* Buy / Sell: fill in the trade price, quantity, and fee (fee is optional). Buy amount = quantity × price + fee; sell amount = quantity × price − fee
* Dividend/Distribution: fill in the cash dividend amount and/or the bonus/converted share quantity — either one alone works. After saving, it is automatically split into two bills
* The trade date defaults to today; future dates are not allowed, and past transactions can be backfilled
* The form also supports choosing a book and currency, adding notes, and attaching images; when the market currency differs from the asset currency, a dialog pops up to confirm the conversion rate on save

Once a transaction is saved, the holding quantity, cost, and profit/loss update automatically. Saved transactions can be edited or deleted by swiping left in the transaction list on the holding detail page.

Tap a buy/sell/dividend/distribution record to view its bill details.

## Holdings Overview

The detail page of a stock asset has three tabs:

* **Holdings**: shows the securities you currently hold, including name/code, market value, quantity, previous close, cost, profit/loss, and return rate
* **Closed**: sold securities remain here, showing total profit/loss (realized P/L + cash dividends)
* **Transactions**: other bills that are not security trades, e.g. transfers in/out between the brokerage account and external assets

## Holding Details

Tap a holding row to enter its detail page:

* Statistics card: holding P/L, market value, cash dividends, quantity, previous close, cost price, total fees, days held
* Transaction list: shows the security's buy/sell/dividend records in reverse chronological order; tap to view bill details, swipe left to edit or delete
* Tap "Add Transaction" at the bottom to record a buy, sell, or dividend/distribution for that security directly

Deleting a transaction record affects the holding quantity and cost; once all bills of a security are deleted, its holding row disappears automatically.

## Price and P/L Rules

* Current price, market value, and holding P/L are all based on the **previous trading day's closing price** — T-1, non-real-time data that stays unchanged during the trading day
* P/L colors follow the convention **red for gains, green for losses**: profit is red, loss is green
* When market data is missing offline, cost price is used as a fallback and holding P/L shows 0
* When offline and market data cannot be fetched, entering the related pages prompts you to check your network

## Cost Price Methods

The holding detail page lets you switch the cost price calculation method (shared across devices; set once):

| Method | Cost price | P/L shown |
| --- | --- | --- |
| Diluted cost (default) | (Σ buy amounts − Σ net sell proceeds − Σ cash dividends) ÷ holding quantity | Holding P/L |
| Average cost | Moving weighted average (including buy fees); sells do not affect the cost price | Unrealized P/L |

For the difference between the two methods, tap the cost price toggle icon on the holding detail page to see the formula breakdown.
