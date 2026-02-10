DAX (Data Analysis Expressions) becomes "difficult" when you move beyond simple aggregations and start wrestling with **Filter Context**, **Row Context**, and **Context Transition**.



---

## 1. The "New vs. Returning Customers" Pattern

This is a classic "difficult" formula because it requires comparing a customer’s current activity against their entire history. 
```dax
New Customers = 
VAR CurrentCustomers = VALUES('Sales'[CustomerID])
VAR PriorCustomers = 
    CALCULATETABLE(
        VALUES('Sales'[CustomerID]), 
        FILTER(
            ALL('Date'), 
            'Date'[Date] < MIN('Date'[Date])
        )
    )
RETURN
COUNTROWS(
    EXCEPT(CurrentCustomers, PriorCustomers)
)

```



---

## 2. Semi-Additive Measures (Last Ever Non-Blank)

In inventory or banking, finding the balance on the last day that actually had a transaction requires sophisticated filtering.

```dax
Last Balance = 
VAR LastDateWithData = 
    CALCULATE(
        MAX('AccountBalances'[Date]), 
        REMOVEFILTERS('Date'), 
        'AccountBalances'[Balance] <> 0
    )
RETURN
CALCULATE(
    SUM('AccountBalances'[Balance]), 
    'Date'[Date] = LastDateWithData
)

```



---

## 3. Dynamic Ranking with "Others" Category

Users often want a Top 10 list where everyone else is bundled into a single "Others" row. This requires a disconnected table and a complex `SWITCH` statement.

```dax
Top N + Others = 
VAR TopNValue = 10
VAR CurrentBrand = SELECTEDVALUE('RankingTable'[Brand])
VAR TopBrands = TOPN(TopNValue, ALL('Product'[Brand]), [Total Sales])
VAR OtherSales = 
    CALCULATE(
        [Total Sales], 
        KEEPFILTERS(EXCEPT(ALL('Product'[Brand]), TopBrands))
    )
RETURN
SWITCH( TRUE(),
    CurrentBrand = "Others", OtherSales,
    CONTAINS(TopBrands, 'Product'[Brand], CurrentBrand), [Total Sales],
    BLANK()
)

```


---

### Which one should you use?

| If you need to... | Use Pattern... |
| --- | --- |
| Track customer loyalty | **New vs. Returning** |
| Check warehouse stock levels | **Last Non-Blank** |
| Clean up messy "Top 50" charts | **Dynamic Ranking** |

