On this page
* [Basic searching](#basic)
* [Basic query syntax](#syntax)
* [Filtering](#filtering)
* [Faceting](#faceting)

<a name="basic"></a>
# Basic searching

Specify your query terms in the `q` query string parameter.
You can run a search against a single API endpoint
or use the `/search` endpoint for a wide search.

* [`/taxon/?q=kiwi`](https://data.tepapa.govt.nz/collection/taxon/?q=kiwi)
* [`/search/?q=kiwi`](https://data.tepapa.govt.nz/collection/search/?q=kiwi)

```json
GET https://data.tepapa.govt.nz/collection/search/?q=kiwi&size=1

{
  "results": [
    {
      "id": "1514",
      "type": "Category",
      "title": "kahu kiwi",
      "creditLine": "Matauranga Māori Thesaurus",
      "prefLabel": "kahu kiwi",
      "scopeNote": "Kiwi feather cloak",
      "pid": "tepapa:collection/category/1514",
      "iri": "http://tepapa.govt.nz/collection/category/1514",
      "href": "https://data.tepapa.govt.nz/collection/category/1514",
      "_meta": {
        "created": "2011-10-31T05:08:15.000+0000",
        "modified": "2012-05-24T04:29:49.000+0000",
        "qualityScore": 1
      },
      "_api": {
          "score": 18.588493
      }
    }
  ],
  "_metadata": {
    "resultset": {
      "count": 1999,
      "from": 0,
      "size": 1
    }
  }
}
```

<a name="syntax"></a>
# Basic query syntax

| Query type | Example
| --- | ---
| Keyword | `q=kiwi`
| Phrase | `q="new plymouth"`
| Any word | `q=batch crib`
| All words | `q=batch AND crib`
| Wildcards | `q=aptery*`
| Range | `q=id:[400 TO 500]`
|  | `q=_meta.created:>2016-03`
| Field search | `q=title:crib`
|  | `q=prefLabel:"new plymouth"`
|  | `q=title:(john AND smith)`
| Limit by field search | `q=kiwi AND collection:TaongaMāori`

For more details on searching see Collections Online's [search tips](https://collections.tepapa.govt.nz/searchtips)

For the full syntax available see the
[Elastic query string syntax guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html#query-string-syntax).

<a name="filtering"></a>
# Filtering

### Simple filtering with AND

Simple filtering is supported within the basic search query by using the boolean `AND` operator to add your filter.

```
/object?q=kiwi AND collection:TaongaMāori
/search?q=kiwi AND (type:Place OR type:Organisation)
```

However, this is only possible with a few root-level fields such as: `type`, `collection`, `species`

### Rich filtering with a complex POST query

The Collections API accepts more complex query statements in the body of a POST request.
See more details on making a [POST search request](https://data.tepapa.govt.nz/docs/resource_SearchResource.html#resource_SearchResource_search_POST) 
containing a [ApiSearchRequest query data format](https://data.tepapa.govt.nz/docs/json_ApiSearchRequest.html) query.

This allows you to filter on facetable fields and nested fields (which isn't possibly in simple filtering with the AND boolean operator).
See below for details on [facetable fields](#faceting).

```json
POST https://data.tepapa.govt.nz/collection/search
Content-Type: application/json

{
  "query" : "kiwi",
  "filters": [ 
   {
    "field": "production.facetCreatedDate.decadeOfCentury",
    "keyword": "1970s"
   }
 ]
}
```

Response for the filtered query:
```json
{
  "results": [
  {
    "id": 376710,

    "type": "Object",

    "title": "LP Record \"Haka and Poi: Maori Concert Parties of Queen Victoria and St. Stephen's Schools\"",
    "production": [
      {
        "title": "Queen Victoria and St. Stephen's Schools; musician; 1974",
        "createdDate": "1974-01-01",
        "verbatimCreatedDate": "1974"
        "facetCreatedDate": {
          "century": "20th century",
          "dayOfWeek": "Tuesday",
          "decadeOfCentury": "1970s",
          "era": "Common Era (CE)",
          "monthOfYear": "January",
          "temporal": "1974-01-01",
          "verbatim": "01 Jan 1974 / 31 Dec 1974",
          "year": "1974"
      }
    ]
  },
  ...
  ],
  "_metadata": { ... }
}
```

<a name="faceting"></a>
# Faceting

Faceting dyanmically groups the data in a field into categories (or "terms"). It summarises all the values that exist in a field to show the most common values.
Often this is used as a first step, to show the possible entry points for 'drilling down' further into the query results, and then one of those values is selected to actually filter the query by.

You can see faceting in action in a [Collections Online website search](https://collections.tepapa.govt.nz/search/kiwi/results).
The search results page automatically includes facets for the type and collection field - showing common values found, and how many there are of each.

```
Type:
Object (732)
Specimen (1225)
Topic (56)
Publication (9)
```

### Faceted query

In addition to performing basic queries, the [advanced search interface](https://data.tepapa.govt.nz/docs/resource_SearchResource.html#resource_SearchResource_search_POST)
allows you to perform a faceted search. The faceting implementation utilises [Elasticsearch Term aggregations](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket-terms-aggregation.html)
under the hood.

Specify the faceted fields, along with the number of results you want to receive for each facet, in the facets parameter of the search request:

```json
POST https://data.tepapa.govt.nz/collection/search
Content-Type: application/json

{
  "query" : "James Cook",
  "facets": [ {
    "field": "production.facetCreatedDate.decadeOfCentury",
    "size": 3
  }, {
    "field": "production.spatial.title",
    "size": 3
  } ]
}
```

The response contains the top 3 values for the requested facets along with the number of matching documents in the `facets` field.
NB: Facet values are returned in alphabetical order, not by count numbers.

```json
{
  "results": [ ... ],
  "facets": {
    "production.facetCreatedDate.decadeOfCentury": {
      "1940s": 11751,
      "1960s": 12736,
      "1970s": 11751
    },
    "production.spatial.title.verbatim": {
      "New Zealand": 71945,
      "North Island (New Zealand)": 5171,
      "United Kingdom": 6031
    }
  },
  "_metadata": { ... }
}
```

#### Notes on faceted queries

Only some fields are facetable. Faceting only makes sense on fields that have a small finite number of distinct values. If you request a facet on an unfacetable field, for example a long text field, an error is returned instead:

```json
{
  "status": 422,
  "developerMessage": "An exception occurred: Field at 'productionUsedTechnique.scopeNote' is not facetable - type is not facetable: text",
  [..]
}
```

The name of the facet returned may not exactly match the name you requested.  
If a requested field is not facetable then the API may select a suitable sub-field to return. 
In the example above, the faceting request for `production.spatial.title` returned a facet for `production.spatial.title.verbatim` due to the internal field mappings that are used.

### Filtering by facet

To retrieve the records that match you chosen facet value, run a new POST query containing a `filter`. 

See [Filtering](#filtering) above for an example.