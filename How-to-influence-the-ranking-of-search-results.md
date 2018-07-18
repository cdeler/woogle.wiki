###  1. If we have a page rating in a document, then we can sort documents based on "page_rank" and "_score".
Example: <br>
`GET /wiki/page/_search?pretty -d` <br>
`{`<br>
  `"size": 1,`<br>
  `"_source": ["title", "page_rank"],`<br>
  `"sort": [{"page_rank": "desc"}, {"_score": "desc"}]`<br>
`}`<br>

### 2. We can prioritize each of the fields.
Example:<br>
`GET /blog2/post/_search?pretty -d`<br>
`{`<br>
  `"query": {`<br>
    `"simple_query_string": {`<br>
      `"query": "Australia",`<br>
      `"fields": [`<br>
        `"title^2",`<br>
        `"content^1",`<br>
      `]`<br>
    `}`<br>
  `}`<br>
`}`<br>
In this example, the "title" field has priority 2, which affects the ranking of results.

