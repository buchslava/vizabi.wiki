Vizabi reads data files in **JSON** and **CSV** formats. Here is a list of Vizabi data readers with their descriptions:

## Vizabi JSON Readers:
### Local JSON Reader
Local JSON Reader reads JSON flat fake response that are according to Waffle server’s response. It also performs post-processing such as filtering geo and other *where* clauses. You can find it in ```src/readers/local-json.js```.
### Slow Local JSON Reader
Slow local JSON reader reads flat data file for pop-by-age tool specifically. This is because of specific needs that pop by age tool has. You can find it in ```src/readers/slow-json.js```.
### Meta Data Reader
Reads unsupported meta data JSON files based on a flat JSON format. You can find it in ```src/readers/meta-json.js```.
