# Connect two slicers

[Written walkthrough with screenshots](https://odetma.github.io/dynamic-slicers.html?utm_source=github&utm_medium=referral&utm_campaign=github_to_site&utm_content=example_dynamic-slicers) · [Video](https://www.youtube.com/watch?v=by7OjEeAp34&t=159s)

## Create a field parameter using Modeling > New parameter > Fields. Adapt the generated expression to your Date columns

~~~text
Period = {  ("Year", NAMEOF('Date'[Year]), 0),  ("Quarter", NAMEOF('Date'[Quarter]), 1),  ("Year-Month", NAMEOF('Date'[Year-Month]), 2)}
~~~


## Test with [sample sales](sales.csv)

Import the CSV in Power BI Desktop. North has two orders totaling 125. South has one order totaling 80. The full total is 235.
For the time parameter, use a date table related to OrderDate. Select Year and then Quarter and check that the second slicer changes its list.
