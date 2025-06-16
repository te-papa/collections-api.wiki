The Te Papa Collections API lets your system access the data in [Collections Online](http://collections.tepapa.govt.nz/) - the catalogue (with images) of objects and specimens held in the collections of the [Museum of New Zealand Te Papa Tongarewa](https://www.tepapa.govt.nz/). We released Version 1 of the Collections API in August 2018. 

Find out how to use the API: [Getting started](Getting-started)

Contact us: We would love to hear what you are working on and any feedback/suggestions you have - collections.api@tepapa.govt.nz

## Change notice - new fields, rightsHolder and accessRights (COMPLETE!)
_16 June 2025_

Two Dublin Core fields have been added to all API records.
* [rightsHolder](http://purl.org/dc/terms/rightsHolder) – the name of the entity that owns the record data
* [accessRights](http://purl.org/dc/terms/accessRights) – information about the access rights that apply to the record data (not images), commonly given as a url

These fields sit at the top level of each record, and have standard values:
* "rightsHolder": "Museum of New Zealand Te Papa Tongarewa"
* "accessRights": "https://www.tepapa.govt.nz/api-terms-of-use"

Example:
```
{...
    "iri": http://tepapa.govt.nz/collection/object/369467,
    "href": https://data.tepapa.govt.nz/collection/object/369467",
    "rightsHolder": "Museum of New Zealand Te Papa Tongarewa",
    "accessRights": https://www.tepapa.govt.nz/api-terms-of-use",
    "_meta": {
        "created": "1999-01-11T06:04:32Z",
        "modified": "2025-02-25T01:02:43Z",
        "qualityScore": 5.2916665
    }
}
```

This change does not affect any existing fields.