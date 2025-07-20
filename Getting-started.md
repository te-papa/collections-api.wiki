On this page
* [About Te Papa's collections](#about)
* [Basic API usage](#usage)
  * [Requests](#requests) - [API endpoints](#endpoints), [API keys](#apikeys)
  * [Responses](#responses) - [Data formats](#formats), [Data objects](#objects), [Rate limiting](#ratelimiting)
* [Searching](#searching)
  * [Basic query syntax](#syntax)
  * [Version 1 search limitations](#version1)
  * [Pagination](#pagination)
  * [Scrolling for large result sets](#scrolling)

<a name="about"></a>
# About Te Papa's collections

The Collections API gives your system access to over 800,000 items in the
[Museum of New Zealand Te Papa Tongarewa catalogue](http://collections.tepapa.govt.nz/).
Over 150,000 items have images attached (a total of over 200,000 images - including over 100,000 images which may be freely downloaded).

Te Papa collects items that have [iconic value to Aotearoa New Zealand](https://www.tepapa.govt.nz/about/collections):
* Arts
* Taonga Māori (cultural treasures)
* Pacific
* New Zealand heritage
* Natural history

The catalogue contains rich metadata (descriptions) about each item, for example what a painting depicts or where a specimen was collected from.

To find out more about the data coverage, image availability, copyright, etc.
see [About Collections Online](https://www.tepapa.govt.nz/discover-collections/collections-online/about-collections-online)
(the Collections Online catalogue is built using this Collections API).

<a name="usage"></a>
# Basic API usage

You need a free authentication key to use the Collections API - either a one-hour guest key (from the [API browser](https://data.tepapa.govt.nz/docs/apibrowser.html)), or [register](https://data.tepapa.govt.nz/docs/register.html) to get your own permanent key.

The best place to start is with the `/object` endpoint - all the images and entities branch out from there. For example:

`https://data.tepapa.govt.nz/collection/object/?q=kiwi`

Try out our [API Browser](https://data.tepapa.govt.nz/docs/apibrowser.html) to view the live data and to help you design common API request IRIs.

Note: It is not possible to access the API directly in your web browser without manipulating the request headers it sends.
Two popular software alternatives are [Postman](https://www.getpostman.com/) and [curl](https://curl.haxx.se/).

<a name="requests"></a>
## Requests

The Collections API is based on [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) principles:
data resources are accessed via standard HTTP requests in UTF-8 format to an API endpoint.

The following REST verbs are used:
* GET - for retrieving resources
* POST - for sending complex retrieval requests

<a name="endpoints"></a>
### API endpoints

This is a summary of the endpoints. For full details, parameters, error codes, etc. see the [API reference documentation](https://data.tepapa.govt.nz/docs/).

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

Structural resources
* [`/group`](https://data.tepapa.govt.nz/collection/group) - a set of things grouped together by Te Papa staff 

Search
* [`/search`](https://data.tepapa.govt.nz/collection/search) - search across all the above resources (each resource can also be searched directly)
* [`/scroll`](https://data.tepapa.govt.nz/collection/scroll) - a special search for retrieving large sets of records

<a name="apikeys"></a>
### API keys

To get a permanent API key: please read our [Collections API Terms and Conditions (pdf)](https://www.tepapa.govt.nz/sites/default/files/collections_api_terms_of_use.pdf), then [Register for a Collections API Key](https://data.tepapa.govt.nz/docs/register.html).

To get a one-hour guest key for prototyping: call the API without authentication and the response will contain a guest key for you to use.

```json
GET https://data.tepapa.govt.nz/collection/object

{
  "error":"Unauthorized",
  "guestToken":"1234567890"
}
```

When you receive your API key (guest or permanent), you must use it in the header of every request.

Guest key (Authorization and Bearer)
```
GET https://data.tepapa.govt.nz/collection/object
Authorization: Bearer 1234567890
Accept: application/json
```

Permanent key (x-api-key)
```
GET https://data.tepapa.govt.nz/collection/object
x-api-key: ABCDEFG
Accept: application/json
```

See below for details on Rate Limiting of your API requests.

<a name="responses"></a>
## Responses

<a name="formats"></a>
### Data formats

Each API endpoint provides one data format:

JSON
* Default data format
* Optionally use HTTP request header: `Accept: application/json`

The `/object` endpoint provides an additional data format:

JSON-LD
* A special version of JSON for Linked Data - read about the
[Collections API Linked Data](Collections-API-Object-Model#linkeddata)
* Use HTTP request header: `Accept: application/ld+json`
* (Note that JSON-LD is currently experimental)

<a name="objects"></a>
### Data objects

These are the main data object types, for full details see the [Object Model](Collections-API-Object-Model).

Collection resources
* [`Object`](Collections-API-Object-Model#object) - collection object
* [`Specimen`](Collections-API-Object-Model#specimen) - collection specimen
* [`Topic`](Collections-API-Object-Model#topic) - Te Papa document describing a topic
* [`MediaObject`](Collections-API-Object-Model#media)

Related entities
* [`Person`](Collections-API-Object-Model#person)
* [`Organisation`](Collections-API-Object-Model#organisation)
* [`Collaboration`](Collections-API-Object-Model#collaboration)
* [`Place`](Collections-API-Object-Model#place)
* [`Publication`](Collections-API-Object-Model#publication) - external publication
* [`FieldCollection`](Collections-API-Object-Model#fieldcollection)

Related concepts
* [`Taxon`](Collections-API-Object-Model#taxon) - Linnaean biological classification
* [`Category`](Collections-API-Object-Model#category)

Structural types
* [`Group`](Collections-API-Object-Model#group)

![Object model diagram](images/tepapa-collections-object-model.png)

All objects contain a `type` and `title` field, so these are a useful place to start during your prototyping. Later you might choose specific fields depending on the type.

A quick way to search across both collection objects and specimens at once is to query:
`kiwi AND additionalType:PhysicalObject`

Nested objects (for example the `Person` who painted this `Object`) contain a few, selected data fields, but to see the full nested objects you will need to request each of them from the API separately.

For example, the nested artist `Person` record (inside the "Northland panels" artwork `Object` record below)
contains the name and dates to assist basic searching, and an `href` field containing the link to the full record in the API:

```json
GET https://data.tepapa.govt.nz/collection/object/38664

{
    "id": 38664,
    "type": "Object",
    "collection": "Art",
    "identifier": "1978-0009-1/A-H to H-H",
    "title": "Northland panels",
    "production": [
        {
            "type": "Production",
            "title": "Colin McCahon; artist; 1958; Auckland",
            "contributor": {
                "id": 1502,
                "type": "Person",
                "title": "Colin McCahon",
                "verbatimBirthDate": "1 August 1919",
                "verbatimDeathDate": "27 May 1987",
                "pid": "tepapa:collection/agent/1502",
                "iri": "http://tepapa.govt.nz/collection/agent/1502",
                "href": "https://data.tepapa.govt.nz/collection/agent/1502"
            },
            "createdDate": "1958",
            "role": "artist",
        }
    ],
}
```

Following the `href` link retrieves the full record with all of its data fields:

```json
GET https://data.tepapa.govt.nz/collection/agent/1502

{
    "id": 1502,
    "type": "Person",
    "title": "Colin McCahon",
    "birthPlace": "Timaru",
    "verbatimBirthDate": "1 August 1919",
    "deathPlace": "Auckland",
    "verbatimDeathDate": "27 May 1987",
    "ethnicity": [
        "New Zealand European"
    ],
    "nationality": [
        "New Zealander"
    ],
    "familyName": "McCahon",
    "givenName": "Colin",
    "gender": "Male",
    "related": [
        {
            "type": "WebPage",
            "title": "Wikidata",
            "contentUrl": "https://www.wikidata.org/wiki/Q5145349",
            "iri": "https://www.wikidata.org/wiki/Q5145349"
        }
    ],
    "identifiers": [
        {
            "type": "Identifier",
            "identifier": "Q5145349",
            "title": "Wikidata",
        }
    ],
    "pid": "tepapa:collection/agent/1502",
    "iri": "http://tepapa.govt.nz/collection/agent/1502",
    "href": "https://data.tepapa.govt.nz/collection/agent/1502"
}
```

<a name="ratelimiting"></a>
## Rate limiting

Your permanent API key is usable in small to medium applications - up to 10 requests per second.
Contact us if you need higher performance.

If you get a response status code 429 it means you have sent too many requests - it resets automatically once your requests are below the rate limit again.

<a name="searching"></a>
# Searching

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
| Limit by field search | `q=kiwi AND collection:TaongaMāori`

For more details on searching see:
* Syntax examples - [Collections Online's search tips](https://collections.tepapa.govt.nz/searchtips)
* Advanced searching - [API search strategies](Search-strategies)
* The full syntax available - [Elastic query string syntax guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html#query-string-syntax).

<a name="version1"></a>
## Version 1 search limitations

* Field search is not possible against nested fields, for example
[`collection:Art`](https://data.tepapa.govt.nz/collection/search/?q=collection:Art)
is possible, but not `production:mccahon` or `production.contributor.title:mccahon`
(however all nested text is searchable in general searches)
* Some fields require the exact case,  for example
[`collection:Art`](https://data.tepapa.govt.nz/collection/search/?q=collection:Art)
is fine, but not `collection:art`.

<a name="pagination"></a>
## Pagination

You can retrieve large result sets in chunks by making multiple requests to retrieve
each 'page'. Use the `from` and `size` query string parameters
(or their aliases `offset` and `limit`).

* [`/search/?q=kiwi&from=0&size=10`](https://data.tepapa.govt.nz/collection/search/?q=kiwi&from=0&size=10) - page 1
* [`/search/?q=kiwi&from=10&size=10`](https://data.tepapa.govt.nz/collection/search/?q=kiwi&from=10&size=10) - page 2

Note that `from` starts from `0`. The default page size is 100 and the maximum is 10,000.

<a name="scrolling"></a>
## Scrolling for large result sets

Standard search queries (above) have a fixed maximum limit of 50,000 results -
this means you can page through the first 50,000 but never retrieve the 50,001st result.
We have added this limit so that we can keep the API platform more stable under heavy usage.

To page through large result sets use a `_scroll` endpoint instead:
* First, POST your scroll query and specify how many minutes to keep the 'scroll' alive (how long it will take you to consume all the results - the default is 1 minute) You need to ensure redirects are disabled for this request, or you'll get a `403 Forbidden` error.
* The API response contains a 303 status code and a link to your temporary 'scroll' in the response's `Location` header. It also contains the first page of your results.
* Each scroll page contains (up to) 1,000 records. We recommend using this page size or smaller for the best performance.

```json
POST https://data.tepapa.govt.nz/collection/search/_scroll/?q=kiwi&duration=2

Status: 303
Location: /scroll/DnF1ZXJ5k...m83bzNuRVE=?duration=2
{
  "results": [
    {
    }
  ],
  "_metadata": {
    "resultset": {
      "count": 1999,
      "from": 0,
      "size": 1000
    }
  }
}
```

* Make multiple GET requests against that location to gradually consume all your results (until you receive a 204 'No Content' status code).

```json
GET https://data.tepapa.govt.nz/collection/scroll/DnF1ZXJ5k...m83bzNuRVE=?duration=2

Status: 303
Location: /scroll/DnF1ZXJ5k...m83bzNuRVE?duration=2
{
  "results": [
    {
    }
  ],
  "_metadata": {
    "resultset": {
      "count": 1999,
      "from": 1000,
      "size": 1000
    }
  }
}

GET https://data.tepapa.govt.nz/collection/scroll/DnF1ZXJ5k...m83bzNuRVE=?duration=2

Status: 204
```

Scroll documentation:
* [Scroll POST search](https://data.tepapa.govt.nz/docs/resource_SearchResource.html#resource_SearchResource_scrolledSearch_POST)
* [Scroll GET resource](https://data.tepapa.govt.nz/docs/resource_ScrollResource.html)

### Image credits

* [Jockey jacket (replica)](https://collections.tepapa.govt.nz/object/269714), 1994, Cambridge, by NZ Racing Wear Ltd. Gift of the Wellington Racing Club, Inc., 1997. [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). Te Papa (GH006334/1)
* [Horse, Equus caballus](https://collections.tepapa.govt.nz/object/70426), collected 5 April 1932, Menlo Park, California, United States of America. Gift of DJ Davis and HR Telford, 1932. [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). Te Papa (LM000760)
* [NZ Racing Wear Ltd logo](http://www.nzracingwear.co.nz/), retrieved January 2016
* [Phar Lap](https://collections.tepapa.govt.nz/object/360900), 1920s, maker unknown. Te Papa (O.009451)
* [Timaru](https://www.flickr.com/photos/itravelnz/7343306872/), itravelnz, 1974. [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). Flickr.
