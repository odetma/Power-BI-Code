# Filter a PDF export

[Written walkthrough with screenshots](https://odetma.github.io/filtered-pdf.html?utm_source=github&utm_medium=referral&utm_campaign=github_to_site&utm_content=example_filtered-pdf) · [Video](https://www.youtube.com/watch?v=miMgZwirkWI&t=380s)

## Example output for a text field

~~~text
Geography/Region in ('North','South')
~~~

## Numeric equality

~~~text
Geography/TerritoryID eq 7
~~~

## Date range with an exclusive upper bound

~~~text
Sales/OrderDate ge 2026-01-01 and Sales/OrderDate lt 2026-02-01
~~~

## Append one escaped text value to ValueList inside the loop

~~~text
concat('''', replace(string(outputs('SelectedValue')), '''', ''''''), ''',')
~~~

## Check for an empty list and stop if true

~~~text
empty(variables('ValueList'))
~~~

## Remove the trailing comma only after checking the list

~~~text
substring(variables('ValueList'), 0, sub(length(variables('ValueList')), 1))
~~~

SelectedValue is a Compose action holding the current selection. Use a sequential loop when appending to a shared string. Insert the trimmed list between the parentheses of the in filter. Keep RLS separate from report filtering.

## Test with [sample sales](sales.csv)

Import the CSV in Power BI Desktop. North has two orders totaling 125. South has one order totaling 80. The full total is 235.
With a Region field from the sample table, selecting North and South together should give 205. West must be absent.
