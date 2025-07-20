The Te Papa Collections API lets your system access the data in [Collections Online](http://collections.tepapa.govt.nz/) - the catalogue (with images) of objects and specimens held in the collections of the [Museum of New Zealand Te Papa Tongarewa](https://www.tepapa.govt.nz/). We released Version 1 of the Collections API in August 2018. 

Find out how to use the API: [Getting started](Getting-started)

Contact us: We would love to hear what you are working on and any feedback/suggestions you have - collections.api@tepapa.govt.nz

## Change notice - field changes and additions (COMPLETE!)
_21 July 2025_

### Sensitive data protection
The field `restrictLocalityData` has been replaced with two Darwin Core fields:
* [informationWithheld](http://rs.tdwg.org/dwc/terms/informationWithheld), with the value "Precise location information not given for threatened species"
* [dataGeneralizations](http://rs.tdwg.org/dwc/terms/dataGeneralizations), with the value "Coordinates and precise locality data removed"

`restrictLocalityData` had the value `True` if specific details of a specimen's collection had to be restricted to ensure the safety of threatened species. Coordinates and precise locality were also removed from several fields.

This change keeps those alterations in place, but more clearly identifies what has been done to the record, and in the future these fields will also be used to describe any other changes to record data.

Example:
```
{...
    "title": "Alborn skink, Oligosoma albornense Melzer et al., 2019",
    "basisOfRecord": "PreservedSpecimen",
    "informationWithheld": "Precise location information not given for threatened species",
    "dataGeneralizations": "Coordinates and precise locality data removed",
...}
```

### Person identifiers
`Agent` records now have an extra section containing identifiers for that person, organisation or collaboration in other authority systems.

The field `identifiers` contains a list of dictionaries, each containing the following:
* `type`, with the value "Identifier"
* `identifier`, with the value of the authority's ID
* `title`, with the value of the name of the authority

Many of these records already have the section `references`, which contains links to relevant web pages (including authority urls like Wikidata, ORCiD, and IPNI), but this section provides a clean ID value, as well as any identifiers that don't have a valid or stable url to point to.

Example:
```
{...
    "related": {
        "type": "WebPage",
        "title": "Wikidata",
        "contentUrl": "https://www.wikidata.org/wiki/Q1234567",
        "iri": "https://www.wikidata.org/wiki/Q1234567"
    },
    ...
    "identifiers": {
        "type": "Identifier",
        "identifier": "Q1234567",
        "title": "Wikidata"
    }
...}
```