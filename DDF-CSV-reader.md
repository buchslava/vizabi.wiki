#1. Geo query (with total caching)

1. get `Dimensions`
2. get `Geo data` by `Geo category`

#2. Measures query (with total caching)

1. get `Geo data` #1
2. get `Index data`
3. get `Measures data` in accordance with the `Query` and `Geo category` (as hashes)
4. fill responce with `Measures data` for all time period (1800-2105)

#3. Geo time query

1. Execute 1-3 from #2
2. fill responce with `Measures data` filtered by expected time (year)
