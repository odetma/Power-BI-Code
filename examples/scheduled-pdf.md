# Schedule PDF exports

[Written walkthrough with screenshots](https://odetma.github.io/scheduled-pdf.html?utm_source=github&utm_medium=referral&utm_campaign=github_to_site&utm_content=example_scheduled-pdf) · [Video](https://www.youtube.com/watch?v=9y1CZDR0PkY&t=563s)

## Generate a file name

~~~text
concat('Sales-',formatDateTime(utcNow(),'yyyy-MM-dd-HHmmss'),'.pdf')
~~~

## Example SharePoint site

~~~text
https://contoso.sharepoint.com/sites/Sales
~~~

## Example document library path

~~~text
/Shared Documents/Reports
~~~

## Two internal page names

~~~text
[{"pageName":"OverviewPageID"},{"pageName":"ExceptionsPageID"}]
~~~

## Example report filter

~~~text
DimProduct/Class in ('H','L')
~~~
