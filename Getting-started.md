# Te Papa collections

The Collections API gives your system access to over 800,000 items in the
[Museum of New Zealand Te Papa Tongarewa catalogue](http://collections.tepapa.govt.nz/).
Over 130,000 items have images attached (a total of over 180,000 images - including over 60,000 images which may be freely downloaded).

Te Papa collects items that have [iconic value to Aotearoa New Zealand](https://www.tepapa.govt.nz/about/collections):
* Arts
* Taonga Māori (cultural treasures)
* Pacific
* New Zealand heritage
* Natural history

The catalogue contains rich metadata (descriptions) about each item, for example what a painting depicts or where a specimen was collected from.

# Basic API usage

(Note that this API is a prototype only available internally to Te Papa staff.)

You can use the API directly in your application or web browser without authentication:

https://data.tepapa.govt.nz/collection/search/?q=kiwi

If your browser asks you to save a file, you may need to install an extension 
so you can view the API response directly in your browser, for example JSONView for 
[Chrome](https://chrome.google.com/webstore/detail/jsonview/chklaanhfefbnpoihckbnefhakgolnmc?hl=en) |
[Firefox](https://addons.mozilla.org/en-US/firefox/addon/jsonview/) |
[Safari](https://extensions.apple.com/details/?id=com.acrogenesis.jsonview-56Q494QF3L).

## Requests

The Collections API is based on [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) principles:
data resources are accessed via standard HTTP requests in UTF-8 format to an API endpoint.

The following REST verbs are used:
* GET - for retrieving resources
* POST - for sending complex retrieval requests

### API endpoints

Collection resources
* [`/object`](https://data.tepapa.govt.nz/collection/object) - the catalogue (cultural heritage items and biodiversity specimens)
* [`/topic`](https://data.tepapa.govt.nz/collection/topic) - Te Papa documents describing a topic
* [`/media`](https://data.tepapa.govt.nz/collection/media) - images of collection items

Related entity resources
* [`/agent`](https://data.tepapa.govt.nz/collection/agent) - people and organisations associated with collection items
* [`/place`](https://data.tepapa.govt.nz/collection/place) - locations associated with collection items
* [`/document`](https://data.tepapa.govt.nz/collection/document) - publications associated with collection items
* [`/fieldcollection`](https://data.tepapa.govt.nz/collection/fieldcollection) - the event when a specimen was collected out in the field

Related concept resources
* [`/taxon`](https://data.tepapa.govt.nz/collection/taxon) - a Linnaean biological classification used for specimens in the Te Papa collections
* [`/category`](https://data.tepapa.govt.nz/collection/category) - an abstract topic or subject that an item is about

Search
* [`/search`](https://data.tepapa.govt.nz/collection/search) - search across all the above resources (each resource can also be searched directly)
* [`/scroll`](https://data.tepapa.govt.nz/collection/scroll) - a special search for retrieving large sets of records

## Responses

### Data formats

Each API endpoint provides two data formats:

JSON
* Default data format
* Use HTTP request header: `Accept: application/json`

JSON-LD
* A special version of JSON for Linked Data, read about the
[Collections API Linked Data](Collections-API-Object-Model#linkeddata)
* Use HTTP request header: `Accept: application/ld+json`
* (Note that JSON-LD is currently only available for the /object endpoint)

### Data objects

These are the main data object types. All objects contain some basic fields:
`id` `type` `title`

Nested objects (for example the `Person` who painted this `PhysicalObject`)
may also contain some extra fields, but to see the full nested objects
you will need to request each of them from the API separately.

Collection resources
* [`Object`](Collections-API-Object-Model#object) - collection object
* [`Specimen`](Collections-API-Object-Model#specimen) - collection specimen
* [`Topic`](Collections-API-Object-Model#topic) - Te Papa document describing a topic
* [`Image`](Collections-API-Object-Model#image)

Related entities
* [`Person`](Collections-API-Object-Model#person)
* [`Organisation`](Collections-API-Object-Model#organisation)
* [`Place`](Collections-API-Object-Model#place)
* [`Publication`](Collections-API-Object-Model#publication) - external publication
* [`FieldCollection`](Collections-API-Object-Model#fieldcollection)

Related concepts
* [`Taxon`](Collections-API-Object-Model#taxon) - Linnaean biological classification
* [`Category`](Collections-API-Object-Model#category)

For full details on the object types see the [Object Model](Collections-API-Object-Model).

## Rate limiting

The API is usable without authentication in small to medium applications - up to 10 requests per second.
Contact us if you need higher performance.

If you get a status code 429 it means you have sent too many requests.
Look in the response's HTTP headers for your current rate limit and how many requests you have remaining in the current second.

```
X-RateLimit-Limit-second: 10
X-RateLimit-Remaining-second: 9
```

# Searching

Specify your query terms in the `q` query string parameter.
You can run a search against a single API endpoint
or use the `/search` endpoint for a wide search.

* [`/taxon/?q=kiwi`](https://data.tepapa.govt.nz/collection/taxon/?q=kiwi)
* [`/search/?q=kiwi`](https://data.tepapa.govt.nz/collection/search/?q=kiwi)

```json
{
  "results": [
    {
      "id": "1514",
      "type": "Category",
      "title": "kahu kiwi [MMT]",
      "creditLine": "Matauranga Maori Thesaurus",
      "prefLabel": "kahu kiwi",
      "scopeNote": "Kiwi feather cloak",
      "_meta": {
        "created": "2011-10-31T05:08:15.000+0000",
        "modified": "2012-05-24T04:29:49.000+0000"
      }
    }
  ],
  "_metadata": {
    "resultset": {
      "count": 216,
      "from": 0,
      "size": 1
    }
  }
}
```

## Prototype search limitations

* Field search is not possible against nested fields, for example
[`collection:Art`](https://data.tepapa.govt.nz/collection/search/?q=collection:Art)
is possible, but not `production:mccahon` or `production.contributor.title:mccahon`
(however all nested text is searchable in general searches)
* Some fields require the exact case,  for example
[`collection:Art`](https://data.tepapa.govt.nz/collection/search/?q=collection:Art)
is fine, but not `collection:art`.

## Basic query syntax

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
| Limit by field search | `q=kiwi AND collection:TaongaMaori`

For the full syntax see the
[Elastic query string syntax guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html#query-string-syntax).

## Pagination

You can retrieve large results in chunks by making multiple requests to retrieve
each 'page'. Use the `from` and `size` query string parameters
(or their aliases `offset` and `limit`).

* [`/search/?q=kiwi&from=0&size=10`](https://data.tepapa.govt.nz/collection/search/?q=kiwi&from=0&size=10) - page 1
* [`/search/?q=kiwi&from=10&size=10`](https://data.tepapa.govt.nz/collection/search/?q=kiwi&from=10&size=10) - page 2

Note that `from` starts from `0`. The default page size is 100 and the maximum is 10,000.

## Scrolling for large result sets

Standard search queries (above) have a fixed maximum limit of 50,000 results -
this means you can page through the first 50,000 but never retrieve the 50,001st result.
We have added this limit so that we can keep the API platform more stable under heavy usage.

To page through large result sets use a `_scroll` endpoint instead:
* You POST your scroll query and specify how many minutes to keep the 'scroll' alive
(how long it will take you to consume all the results - the default is 1 minute)
* The API response contains a 303 status code and a link to your temporary 'scroll' in the response's `Location` header
* Make multiple GET requests against that location to gradually consume all your results (until you receive a 204 'No Content' status code).
