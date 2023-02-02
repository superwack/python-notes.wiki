## FORMATTING STRINGS

> price = 7.5
> with_tax = price * 1.09
> print(price,with_tax)

#### this gives you more decimals than needed, since it should be in USD.
#### to fix,

> print("Base Price: ${:.2f}. With Tax: ${:.2f}".format(price,with_tax))

#### This formatting expression is used to format values. .2f means we
#### will convert to float number up to 2 decimals.

{:>3.2f}

#### This means this will be indented to the right for 3 spaces and go 2 decimals