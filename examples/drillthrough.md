# Compare drillthrough with an on-page table

[Written walkthrough with screenshots](https://odetma.github.io/drillthrough.html?utm_source=github&utm_medium=referral&utm_campaign=github_to_site&utm_content=example_drillthrough) · [Video](https://www.youtube.com/watch?v=Ur4IF45YUMM&t=74s)


## Test with [sample sales](sales.csv)

Import the CSV in Power BI Desktop. North has two orders totaling 125. South has one order totaling 80. The full total is 235.

1. Plot Region against Sum of Sales. Add Region to the drillthrough filters on a new page and show OrderID, Product and Sales in a table.
2. Add a drillthrough button on the first page with the detail page as its destination. Select North and use Ctrl+click in Desktop. Check for orders 1 and 2 only.
3. For the alternative, put the table beside the chart. Select the chart and use Edit interactions to filter the table. Select South and verify that only order 3 remains.
