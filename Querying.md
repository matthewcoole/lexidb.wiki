# Querying

## Basic Usage
A `POST` request can be made to the endpoint [http://localhost:1189/mycorpus/query](http://localhost:1189/mycorpus/query). The body of the request should be in the form of a JSON query;

```http request
POST /mycorpus/query
```
```json
{
  "query": {
    "tokens": "{\"pos\": \"JJ\"}"
  }
}
```

This will query the `tokens` table and the `pos` (part-of-speech) column for the value `JJ`.

## Query Types
The form of your results can be stipulated in the `result` object. 
### KWIC
Queries will default to return a KWIC type (keyword-in-context) if no `result` object is present. You can still add a result object for kwic queries, this allows you to specify certain options;
```json
{
  "query": {
    "tokens":"{\"pos\": \"JJ\"}"
  },
  "result": {
    "type": "kwic",
    "context": 5
  }
}
```

### List
A frequency list can be generated using the `list` type. A frequency list for the entire corpus can be found by searching for all tokens e.g. `.*`.
```json
{
  "query": {
    "tokens": "{\"token\": \".*\"}"
  },
  "result": {
    "type": "list",
    "context": 0,
    "groupby": "token"
  }
}
```
Note here we stipulate a context of `0` because we only want to count what the search returns and not anything in the surrounding context.

### NGrams
The `ngram` type returns a set of ngrams where `n` is specified in the `result` object;
```json
{
  "query": {
    "tokens": "{\"token\": \"test\"}"
  },
  "result": {
    "type": "ngram",
    "context": 2,
    "groupby": "token",
    "n": 3
  }
}
```
In this case trigrams of the token "test" are retrieved. The trigrams are built from `2` tokens before to `2` tokens after as stipulated by the `context`. The results are grouped by `token` (it is also possible to build ngrams of POS tags etc. using `groupby`).

### Collocation
Two types of collocation search are available; log-likelihood (`col-ll`) and mutual information (`col-mi`). 
```json
{
  "query": {
    "tokens": "{\"token\":\"test\"}"
  },
  "result": {
    "type": "col-ll",
    "context": 1
  }
}
```
This will return a stats frame similar to list results with a count of the words within a `context` of the token `test` (i.e. one word either side), a count of the word's occurrences within the corpus and a collocation metric calculation (in this example log-likelihood). 
```json
"collocates": [
  {"key":"to","value":{"count":117,"# in corpus":215929,"log likelihood":325.7806461751461}}, 
  {"key":"the","value":{"count":137,"# in corpus":378891,"log likelihood":287.7263882160187}},
  ...
]
```