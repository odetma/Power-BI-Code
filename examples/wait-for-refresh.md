# Wait for a refresh

[Written walkthrough with screenshots](https://odetma.github.io/wait-for-refresh.html?utm_source=github&utm_medium=referral&utm_campaign=github_to_site&utm_content=example_wait-for-refresh) · [Video](https://www.youtube.com/watch?v=HyOwZ1EJiCQ&t=110s)

## Power Query formula for RefreshInfo

~~~text
= #table(type table [At = datetime], {{DateTime.LocalNow()}})
~~~

## DAX measure

~~~text
Last Refresh = MAX(RefreshInfo[At])
~~~

## Query before and after requesting refresh

~~~text
EVALUATE ROW("Stamp", [Last Refresh])
~~~

## Illustrative result

~~~text
[{"[Stamp]":"2026-12-15T08:30:00"}]
~~~

## Read the first baseline row

~~~text
first(body('BaselineRows'))?['[Stamp]']
~~~

## Read the latest row

~~~text
first(body('LatestRows'))?['[Stamp]']
~~~

## Compare timestamps after checking for blank values

~~~text
less(ticks(variables('Previous')), ticks(variables('Current')))
~~~
