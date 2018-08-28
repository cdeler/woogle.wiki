Launching:
`docker-compose -f docker-compose.yml build/up/down`


***

### GET request: <br>
Example (request will return json objects):
`http://127.0.0.1:5000/?index=wiki&doc_type=page&search='Australia'&search_mode=(short/normal/id)`

### POST request: <br>
Example (request will return json objects):
`http://127.0.0.1:5000/reindex`<br>
{<br>
       	"index": "wiki",<br>
	"doc_type": "page",<br>
	"id": 31,<br>
	"body": {"pageid": 31, "title": "title_test", "url": "example_url", "content": "test", "page_rank": 0.0}<br>
}<br>
### DELETE request: <br>
Example (request will return json objects):
`http://127.0.0.1:5000/?index=wiki&doc_type=page&id=id `

***



**If you run RESTful api and elasticsearch** separately on the local machine,<br>
then use the following settings:
[rest_api]<br>
host = 127.0.0.1<br>
port = 5000

[elasticsearch]<br>
host = 127.0.0.1<br>
port = 9200<br>


**If you run the docker containers** then use the following settings:<br>
[rest_api]<br>
host = 0.0.0.0<br>
port = 5000<br>

[elasticsearch]<br>
host = elasticsearch<br>
port = 9200<br>

***

**P.S**: At the moment with each deployment of the micro-service, a data schema and 20 objects for testing are loaded into the ElasticSearch  <br> <br>
**P.S(2)**: The next update will add features:<br>
1. add to the elastic mapping or not
2. add test json-objects to the elastic
3. delete current settings and mapping
