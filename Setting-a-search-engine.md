## Mapping: scheme documents
Mapping is the process of defining how a document, and the fields it contains, are stored and indexed.<br>
ElasticSearch allows you to dynamically determine the data types for fields, but to avoid any surprises, we create a data schema. <br>
In our project, the index has a name "wiki", and the type has a name "page". <br> <br>
The data schema looks like this:

`"mappings": {` <br>
 &nbsp;   `"page": {` <br>
 &nbsp; &nbsp;   `"properties": {`<br>
 &nbsp; &nbsp;  &nbsp;     `"pageid": { "type": "integer" },`<br>
 &nbsp; &nbsp;  &nbsp;      `"title": { "type": "text" },`<br>
 &nbsp; &nbsp;  &nbsp;     `"content": { "type": "text" },`<br>
 &nbsp; &nbsp;  &nbsp;     `"url": { "type": "keyword" },`<br>
 &nbsp; &nbsp;  &nbsp;     `"stash":  { "type": "object", "dynamic":  true }`<br>
  &nbsp; &nbsp;    `}`<br>
 &nbsp;   `}`<br>
  `}`<br>

## The next step is to configure the index:
We must first set the number of replicas and shards <br>
**Shards** is an instance of Apache Lucene. An index is a set of one or more shards. Due to what Elasticsearch can store information that exceeds the capacity of one server. Elasticsearch uses Apache Lucene to index and process requests.
<br>
**Replica** - in Elasticsearch there are two types of fragments - master and replica. Master - it happens as a record and it's the main reading. Replica - this is an exact copy of the master from it you can only read. In the event that the master breaks down, the replica becomes a master. <br>
We use 4 shards and 2 replicas:<br>
`"index" : {`<br>
  &nbsp;&nbsp;          `"number_of_shards" : 4, `<br>
  &nbsp;&nbsp;          `"number_of_replicas" : 2`<br>
  &nbsp;&nbsp;        `}`<br>
 <br>
## The next step is to configure the analyzers<br>
I will not dwell on an explanation of the principle of work. <br>
On the [website](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis.html) there is documentation. <br>
The analyzer tuning code is shown below: <br>
`"analysis": {`<br>
          `"filter": {`<br>
 &nbsp;            `"russian_stop": {`<br>
 &nbsp; &nbsp;              `"type":       "stop",`<br>
&nbsp; &nbsp;               `"stopwords":  "_russian_" `<br>
 &nbsp;            `},`<br>
&nbsp;             `"russian_keywords": {`<br>
&nbsp; &nbsp;               `"type":       "keyword_marker",`<br>
&nbsp; &nbsp;               `"keywords":   ["статья"] `<br>
&nbsp;             `},`<br>
 &nbsp;            `"russian_stemmer": {`<br>
 &nbsp; &nbsp;              `"type":       "stemmer",`<br>
 &nbsp; &nbsp;              `"language":   "russian"`<br>
  &nbsp;           `},`<br>
  &nbsp;           `"english_stop": {`<br>
  &nbsp; &nbsp;             `"type":       "stop",`<br>
 &nbsp; &nbsp;              `"stopwords":  "_english_" `<br>
  &nbsp;            `},`<br>
  &nbsp;           `"english_keywords": {`<br>
  &nbsp; &nbsp;             `"type":       "keyword_marker",`<br>
  &nbsp; &nbsp;             `"keywords":   ["page"] `<br>
  &nbsp;           `},`<br>
  &nbsp;           `"english_stemmer": {`<br>
  &nbsp; &nbsp;             `"type":       "stemmer",`<br>
  &nbsp; &nbsp;             `"language":   "english"`<br>
  &nbsp;           `},`<br>
  &nbsp;           `"english_possessive_stemmer": {`<br>
  &nbsp; &nbsp;             `"type":       "stemmer",`<br>
  &nbsp; &nbsp;            `"language":   "possessive_english"`<br>
  &nbsp;           `}`<br>
  &nbsp;         `},`<br>
  &nbsp;         `"analyzer": {`<br>
  &nbsp; &nbsp;           `"russian": {`<br>
  &nbsp; &nbsp;             `"tokenizer":  "standard",`<br>
  &nbsp; &nbsp;             `"filter": [`<br>
  &nbsp; &nbsp; &nbsp;               `"lowercase",`<br>
  &nbsp; &nbsp; &nbsp;               `"russian_stop",`<br>
  &nbsp; &nbsp; &nbsp;               `"russian_keywords",`<br>
  &nbsp; &nbsp; &nbsp;               `"russian_stemmer"`<br>
  &nbsp; &nbsp;             `]`<br>
  &nbsp;           `},`<br>
  &nbsp; &nbsp;           `"english": {`<br>
  &nbsp; &nbsp;             `"tokenizer":  "standard",`<br>
  &nbsp; &nbsp;             `"filter": [`<br>
  &nbsp; &nbsp; &nbsp;               `"english_possessive_stemmer",`<br>
  &nbsp; &nbsp; &nbsp;               `"lowercase",`<br>
  &nbsp; &nbsp; &nbsp;               `"english_stop",`<br>
  &nbsp; &nbsp; &nbsp;               `"english_keywords",`<br>
  &nbsp; &nbsp; &nbsp;               `"english_stemmer"`<br>
  &nbsp; &nbsp;             `]`<br>
   &nbsp;          `}`<br>
          `}`<br>


## The search query looks like this: <br>
`GET /wiki/page/_search`<br>
`{`<br>
&nbsp;   `"query": {`<br>
&nbsp; &nbsp;     `"simple_query_string": {`<br>
&nbsp; &nbsp; &nbsp;       `"query": "Australia",`<br>
&nbsp; &nbsp; &nbsp;       `"fields": ["title^2", "content"]`<br>
&nbsp; &nbsp;     `}`<br>
&nbsp;   `}, `<br>
&nbsp;   `"size": 20,`<br>
&nbsp;   `"_source": ["title", "pageid"],`<br>
&nbsp;   `"sort": [{"_score": "desc"}]`<br>
`}`<br>
In the search query, we use full-text search with changing the priority of fields.<br>
in the field "title" the search is performed according to the complete correspondence

## Information sources: <br>
* ElasticSearch: a Complete Guide (Learning Path), Published on January 2017, Author: Bharvi Dixit & Rafal Kuc

