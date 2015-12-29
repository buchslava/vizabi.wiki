##1. Geo query (with total caching)

1. get `Dimensions`
2. get `Geo data` by `Geo category`

##2. Measures query with time period (with total caching)

1. get `Geo data` #1
2. get `Index data`
3. get `Measures data` in accordance with the `Query` and `Geo category` (as hashes)
4. fill response with `Measures data` for time period

##3. Measures query with fixed time

1. Execute 1-3 from #2
2. fill response with `Measures data` filtered by expected time (year)
