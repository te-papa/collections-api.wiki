This page records decisions made when designing the Te Papa Collections
API metadata schema (in the
[Collections API Object Model](Collections-API-Object-Model)).

The Te Papa catalogue describes a wide variety of resources so the Collections
API's metadata schema combines objects and fields from a number of different
schema into an [Application Profile](https://en.wikipedia.org/wiki/Application_profile).
The schema design process requires juggling conformance with Te Papa's own
[API data design guidelines](https://github.com/te-papa/collections-api/blob/gh-pages/TPAPI-data-design-guidelines.md)
and these multiple schema - which often requires some interpretation and
compromise.

# Darwin Core (DwC)

The [Darwin Core](http://rs.tdwg.org/dwc/) schema is used for natural sciences
collection items (for example, animal or plant specimens).
Conforming with Darwin Core means that data about these collections can be
easily included in virtual herbariums and other biodiversity registers.

The Collections API uses the richer 'RDF' version of Darwin Core (using JSON-LD),
which will then be 'dumbed-down' to 'Simple Darwin Code'.

## Outstanding issues

The [Darwin Core RDF Guide](http://rs.tdwg.org/dwc/terms/guides/rdf/) discusses
the process of converting Simple Darwin Core data into RDF.
Some aspects are not fully described yet, so Te Papa will be discussing them with
the Biodiversity Information Standards task group:

* Best practice for connecting containers together
* Dereferencing of the DwC IRI namespace
* The overlapping scope of the Occurence and Specimen types
* Conflicting usage of Taxon fields in the Identification object.

## Darwin Core conformance

### Container objects

Te Papa's
[API data design guidelines](https://github.com/te-papa/collections-api/blob/gh-pages/TPAPI-data-design-guidelines.md)
aims to keep the field structure as flat as possible, however Darwin Core
requires fields to be grouped together within containers.  

The DwC containers used are: identification events, collection events,
locations, taxon, and media. There is no container for the occurrence as it is
assumed that it is the base for the record.

Interim container fields (in Te Papa's namespace) are used until best practice
emerges.

### Object types

The following type data is provided:

* RDF type field containing the DwC basis of record: `dwc:PreservedSpecimen` or `dwc:FossilSpecimen`
* Dublin Core type field containing the DCMI type: `dcmitype:PhysicalObject`
* No convenience (text-only) fields are provided

Darwin Core RDF best practice is for both the Darwin Core and generic Dublin Core
types to be provided in RDF type fields. However, this conflicts with the core
attributes in Te Papa's
[API data design guidelines](https://github.com/te-papa/collections-api/blob/gh-pages/TPAPI-data-design-guidelines.md)
(where there is only one RDF type due to the constraints of JSON usability).
So the DCMI type is provided in a Dublin Core type field instead.

Note that a small number of specimens showing as 'PreservedSpecimen' may actually
be fossils, but we are unable to separate them out currently.

### Geo

Often specimens have multiple locations recorded for where they were collected.
A primary point is provided in `dwc:decimalLatitude` and `dwc:decimalLongitude`,
which is a centroid (average) of the multiple source points.
All the source points are also provided in a separate 'mapping' container.

Note that the accuracy of geographic points varies.
Recent readings might use GPS-based recording, whereas older readings may be from
map co-ordinates that were later automatically converted to latitude/longitude.
When there are multiple source points, these may be from multiple separate
collection events, or just a single event location that has been converted
automatically multiple times.

Some points are withheld for commercial reasons - this is stated in the
`dwc:informationWithheld` field (where appropriate).

### Other conformances

* Usage of the [DwC IRI namespace](http://rs.tdwg.org/dwc/terms/guides/rdf/#2.5_Terms_in_the_dwciri:_namespace)
for RDF predicates when the RDF triple's object is an object IRI
(note that this reduces RDF usability until the DwC IRI namespace is
dereferenceable)

* Preference of HTTP IRIs over non-HTTP IRIs as resource identifiers, to provide
more compatibility with Linked Data guidelines

* Usage of institution and collection codes from the
[Global Register of Biodiversity Repositories](http://grbio.org/) and from
Te Papa's own internal collection names

* Textual convenience fields are populated to improve searchability in the API,
including: continent, country, stateProvince

* Media files are connected using `dwc:associatedMedia` rather than `foaf:depiction`
because currently it is not possible to separate images that depict the item
from other images

* The dates that the catalogue record was created or modified is currently
excluded from the DwC mapping.
