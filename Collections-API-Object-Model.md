## Overview

The Te Papa Collections API endpoints return collection resources (artefacts and specimens),
related entities (people, places, etc.), and related concepts (subjects,
techniques, taxon, etc.).

Each API endpoint provides two data formats:
* [JSON](https://en.wikipedia.org/wiki/JSON) - `application/json`
* [JSON-LD](https://en.wikipedia.org/wiki/JSON-LD) - `application/ld+json` (see the [Linked Data](#linkeddata) section below).

### Data objects

Collection resources
* [Collection object](#object)
* [Collection specimen](#specimen)
* [Topic](#topic) (Te Papa document describing a topic)
* [Image](#image)

Related entities
* [Person](#person)
* [Organisation](#organisation)
* [Place](#place)
* [Publication](#publication) (external document)

Related concepts
* [Taxon](#taxon) (Linnaean biological classification)
* [Category](#category)

Other structural object types
* Collection event

<a name="collectionarea"></a>
### Collection areas

Each collection object or specimen is in 1 of 22 collection areas.
The area name appears in the `section` field of each collection
record.

These area names can be used to limit the scope of search queries,
for example `?q=auckland AND collection:PacificCultures`

Object collection areas
* CollectedArchives
* MuseumArchives
* Art
* History
* PacificCultures
* Philatelic
* Photography
* TaongaMaori
* RareBooks

Specimen collection areas
* Archaeozoology
* Birds
* Fish
* FossilVertebrates
* Geology
* Crustacea
* Molluscs
* MarineInvertebrates
* MarineMammals
* LandMammals
* Plants
* ReptilesandAmphibians
* Insects


### Common fields

All resource, entity, and concept records contain the following fields.

Field   | Type   | Description | Example | LD IRI
---   | ---    | --- | --- | ---
id    | int    | Persistent internal ID (unique within each endpoint)| `12345` | -
type  | string | The object type | `Specimen` | rdfs:type
title | string | The object label (may be repeated in other fields) | `Wellington waterfront` | dc:title
\_meta | object | Metadata about the record itself | `{created: "1994-02-16T06:51:26Z"}` | -

Search results contain the following fields.

Field   | Type   | Description | Example
---   | ---    | --- | ---
results | array of object | The set of objects found | `[ {...}, {...} ]`
\_metadata | object | Metadata about the resultset itself | `{resultset: {count:52556, from:0, size:100} }`

<a name="linkeddata"></a>
### Linked Data, JSON-LD, and IRIs

The API endpoints provide standard JSON data for Web use and JSON-LD for
[Linked Data](https://en.wikipedia.org/wiki/Linked_data) use.

The JSON-LD data that the API returns is identical to the standard JSON but
contains an extra `@context` field file that translates the JSON into
[Resource Description Format](https://en.wikipedia.org/wiki/Resource_Description_Framework)
data.

Linked Data uses [IRIs](https://en.wikipedia.org/wiki/Internationalized_Resource_Identifier)
(URIs) to uniquely identify fields and values.
The IRI namespaces that the API uses are:
* [tp](http://collections.tepapa.govt.nz/) - Te Papa
* [rdfs](http://www.w3.org/2000/01/rdf-schema#) - RDF Schema
* [owl](http://www.w3.org/2002/07/owl#) - Web Ontology Language
* [dc](http://purl.org/dc/terms/) - Dublin Core
* [foaf](http://xmlns.com/foaf/0.1/) - Friend of a Friend
* [skos](http://www.w3.org/2004/02/skos/core#) - Simple Knowledge Organization System
* [xsd](http://www.w3.org/2001/XMLSchema#) - XML Schema
* [schema](http://schema.org/) - Schema.org
* [vcard](http://www.w3.org/2006/vcard/ns#) - vCard (electronic business card)
* [geo](http://www.w3.org/2003/01/geo/wgs84_pos#) - Basic Geo Vocabulary
* [dwc](http://rs.tdwg.org/dwc/iri/) - Darwin Core
* [crm](http://www.cidoc-crm.org/cidoc-crm/) - CIDOC Conceptual Reference Model
* [edm](http://www.europeana.eu/schemas/edm/) - Europeana Data Model
* [aat](http://vocab.getty.edu/aat/) - Art and Architecture Thesaurus (Getty)
* [tgn](http://vocab.getty.edu/tgn/) - Thesaurus of Geographic Names (Getty)
* [tgm](http://id.loc.gov/vocabulary/graphicMaterials/) - Thesaurus for Graphic Materials (Library of Congress)
* [cc](https://creativecommons.org/ns#) - Creative Commons

<a name="object"></a>
## Collection object

Endpoint: `/object`
Type value: `Object`
Type IRI: `crm:E19_Physical_Object`

An artefact of cultural value to Aotearoa New Zealand that was selected and
added to Te Papa's collections. May be physical, digital, or biological.

Each collection object is in 1 of 9 [collection areas](#collectionarea).
The area name appears in the `collection` field of each collection
record.

```json
{
  "id": "38664",
  "type": "Object",
  "title": "Northland panels",
  "identifier": "1978-0009-1\/A-H to H-H",
  "depicts": [
    {
      "id": "425849",
      "type": "Category",
      "title": "Landscape paintings [LCSH TGM I]",
      "prefLabel": "Landscape paintings"
    },
    {
      "id": "425061",
      "type": "Category",
      "title": "Hills [LCSH TGM I]",
      "prefLabel": "Hills"
    },
    {
      "id": "422252",
      "type": "Category",
      "title": "Clouds [LCSH TGM I]",
      "prefLabel": "Clouds"
    },
    {
      "id": "429012",
      "type": "Category",
      "title": "Roads [LCSH TGM I]",
      "prefLabel": "Roads",
      "scopeNote": "For thoroughfares outside of cities, towns, and villages. Search under STREETS for thoroughfares in cities, towns, and villages."
    },
    {
      "id": "424278",
      "type": "Category",
      "title": "Forests [LCSH TGM I]",
      "prefLabel": "Forests"
    },
    {
      "id": "421093",
      "type": "Category",
      "title": "Birds [LCSH TGM I]",
      "prefLabel": "Birds"
    },
    {
      "id": "2238534",
      "type": "Place",
      "title": "Northland (New Zealand) [TGN]",
      "nation": [
        "New Zealand"
      ],
      "prefLabel": "Northland"
    }
  ],
  "hasRepresentation": [
    {
      "id": "15219",
      "type": "ImageObject",
      "title": "McCahon, Colin \"Northland Panels\" 1978-0009-1\/A-H to H-H",
      "contentSize": "44093304",
      "fileFormat": "image\/tiff",
      "height": "2132",
      "thumbnail": "http:\/\/collections.tepapa.govt.nz\/APICollection\/media\/15219\/640\/640",
      "width": "6890"
    },
    {
      "id": "15219",
      "type": "ImageObject",
      "title": "McCahon, Colin \"Northland Panels\" 1978-0009-1\/A-H to H-H",
      "contentSize": "44093304",
      "fileFormat": "image\/tiff",
      "height": "2132",
      "thumbnail": "http:\/\/collections.tepapa.govt.nz\/APICollection\/media\/15219\/640\/640",
      "width": "6890"
    }
  ],
  "influencedBy": [
    {
      "id": "303161",
      "type": "Category",
      "title": "Abstract Expressionist [AAT]",
      "prefLabel": "Abstract Expressionist",
      "scopeNote": "Refers to the movement in American painting, centered mainly in New York, that flourished in the 1940s and 1950s. Incorporating theories of Surrealism, Synthetic Cubism, and Neo-Plasticism, styles ranged from spontaneous, gestural compositions that paid attention to the qualities of the painting materials and stood as records of the painting process, to contemplative, near monochromatic works featuring large areas of color."
    }
  ],
  "isMadeOf": [
    {
      "id": "305229",
      "type": "Category",
      "title": "oil-modified alkyd [AAT]",
      "prefLabel": "oil-modified alkyd"
    },
    {
      "id": "305198",
      "type": "Category",
      "title": "canvas [AAT]",
      "prefLabel": "canvas",
      "scopeNote": "Use for closely woven textile made in various weights, usually of flax, hemp, jute, or cotton, used especially for sails, tarpaulins, awnings, upholstery, and as a support for oil painting. Also used for a latticelike mesh made of similar material, used as a needlepoint foundation."
    }
  ],
  "isMadeOfSummary": "alkyd on unstretched canvas",
  "isReferredToBy": [
    {
      "id": "946",
      "type": "Topic",
      "title": "McCahon\u0092s Northland Panels",
      "purpose": [
        "General Collection Narrative"
      ]
    },
    {
      "id": "947",
      "type": "Topic",
      "title": "Biography of Colin McCahon",
      "purpose": [
        "General Collection Narrative"
      ]
    },
    {
      "id": "2923",
      "type": "Topic",
      "title": "Tales from Te Papa Episode 64: Painter's Nightmare",
      "purpose": [
        "General Collection Narrative"
      ]
    },
    {
      "id": "3800",
      "type": "Publication",
      "title": "Art at Te Papa",
      "publicationDate": [
        "2011"
      ],
      "purpose": [
        "Publication"
      ]
    },
    {
      "id": "38",
      "type": "Topic",
      "title": "Toi Te Papa exhibition"
    }
  ],
  "isTypeOf": [
    {
      "id": "306281",
      "type": "Category",
      "title": "paintings [AAT]",
      "prefLabel": "paintings",
      "scopeNote": "Use for unique works in which images are formed primarily by the direct application of pigments suspended in oil, water, egg yolk, molten wax, or other liquid, arranged in masses of color, onto a generally two-dimensional surface."
    }
  ],
  "observedDimension": [
    {
      "type": "Measurement",
      "title": "Overall: 5638mm (width), 1779mm (height)",
      "note": "Transcribed from the original NAG catalogue card",
      "extentType": "Overall",
      "height": 1779,
      "unitText": "mm",
      "width": 5638
    }
  ],
  "production": [
    {
      "contributor": {
        "id": "1502",
        "type": "Person",
        "title": "Colin McCahon",
        "birthDate": "1 August 1919",
        "deathDate": "27 May 1987",
        "name": "Colin McCahon",
        "nationality": [
          "New Zealander"
        ]
      },
      "created": "1958-1958",
      "role": "artist",
      "spatial": {
        "id": "2792610",
        "type": "Place",
        "title": "Auckland (New Zealand) [TGN]",
        "nation": [
          "New Zealand"
        ],
        "prefLabel": "Auckland",
        "scopeNote": "Largest city & former capital (replaced by Wellington); principal port; monuments include City Art Gallery, War Memorial Museum (houses large collection of Maori artifacts); has largest concentration Maoris in nation, & large Polynesian population."
      }
    }
  ],
  "productionUsedTechnique": [
    {
      "id": "322968",
      "type": "Category",
      "title": "painting [AAT]",
      "prefLabel": "painting",
      "scopeNote": "The art and practice of applying pigments suspended in water, oil, egg yolk, molten wax, or other liquid to a surface to create an expressive or communicative image. For the application of paint primarily to protect a surface or add a general color, use \"painting (coating).\""
    }
  ],
  "collection": "Art",
  "collectionLabel": "Art",
  "_meta": {
    "created": "1996-06-27T07:58:19.000+0000",
    "modified": "2015-09-07T04:47:39.000+0000"
  }
}
```

<a name="specimen"></a>
## Collection specimen

Endpoint: `/object`
Type value: `Specimen`
Type IRI: `crm:E20_Biological_Object`

A biological object of value to Aotearoa New Zealand selected and added to the
Te Papa collections.

Note that there may be a very large number of specimens for the same species.
This makes it possible to study the species' distribution across the country over time.

Each specimen is in 1 of 11 [collection areas](#collectionarea).
The area name appears in the `collection` field of each specimen record.

```json
{
  "id": "1264558",
  "type": "Specimen",
  "title": "Fairy Prion, Pachyptila turtur",
  "identifier": "OR.029446",
  "basisOfRecord": "PreservedSpecimen",
  "evidenceFor": {
    "atEvent": {
      "id": "238051",
      "type": "FieldCollection",
      "title": "I Debski; 16 Jul 2011; Pekapeka Beach, Manawatu",
      "atLocation": {
        "country": "New Zealand",
        "locality": "Pekapeka Beach, Manawatu",
        "title": "Pekapeka Beach, Manawatu",
        "type": "Location"
      },
      "eventDate": "2011-07-16",
      "verbatimEventDate": "16 Jul 2011"
    },
    "title": "Fairy Prion, Pachyptila turtur at: Pekapeka Beach, Manawatu, 16 Jul 2011",
    "type": "Occurrence"
  },
  "identification": {
    "type": "Identification",
    "title": "Fairy Prion, Pachyptila turtur, 18 Aug 2011",
    "dateIdentified": "2011-08-18",
    "identifiedBy": {
      "id": "5058",
      "title": "Alan Tennyson",
      "type": "Person"
    },
    "qualifiedName": "Pachyptila turtur",
    "toTaxon": {
      "id": "10352",
      "type": "Taxon",
      "title": "Fairy Prion, Pachyptila turtur",
      "higherClassification": "Animalia | Chordata | Aves | Procellariiformes | Procellariidae | Pachyptila | turtur",
      "rank": "Species",
      "scientificName": "Pachyptila turtur",
      "species": "turtur",
      "vernacularName": [
      {
        "title": "Fairy Prion",
        "type": "VernacularName"
      },
      {
        "title": "Titi Wainui",
        "type": "VernacularName"
      },
      {
        "title": "Petrel",
        "type": "VernacularName"
      }
      ]
    }
  },
  "isReferencedBy": [
    {
      "id": "3817",
      "type": "Publication",
      "title": "The great prion wreck of 2011",
      "publicationDate": [
        " Aug 2012"
      ],
      "purpose": [
        "Publication"
      ]
    }
  ],
  "collection": "Birds",
  "_meta": {
    "created": "2012-02-06T23:20:36.000+0000",
    "modified": "2015-10-12T03:23:48.000+0000"
  }
}
```

<a name="topic"></a>
## Topic

Endpoint: `/topic`
Type value: `Topic`
Type IRI: `tp:Topic`

A narrative or description written by Te Papa staff about a featured topic
relevant to the Te Papa collections.

The `narrative` field contains the full narrative content with HTML markup.
A short version appears in the `narrativeSummary` field (without markup).
Related objects and topics appear in the fields: relatedObjects and relatedTopics.
Other fields indicate subjects that the topic is relevant to: materials,
parties, periodStyle, place, and subject.

```json
{
  "id": "946",
  "type": "Topic",
  "title": "McCahon's Northland Panels",
  "category": [
    "Art"
  ],
  "materials": [
    {
      "creditLine": "Art & Architecture Thesaurus",
      "id": "309781",
      "prefLabel": "house paint",
      "scopeNote": "Paint designed for outdoors, having high-grade pigment in linseed oil with a small amount of thinner and drier, or in a synthetic resin.",
      "title": "house paint [AAT]",
      "type": "Category"
    }
  ],
  "narrative": "<P>The <EM>Northland Panels</EM> consists of eight separate pieces of unstretched, unframed, hanging canvas, each one depicting a scene of rural Northland. The pieces are: <BR>1) <EM>Black and White</EM><BR>2) <EM>Red Clay Landscape</EM><BR>3) <EM>Manuka and Red Clay Landscape</EM>&nbsp; <BR>4) <EM>Rain&nbsp;</EM> <BR>5) <EM>A landscape with too few lovers</EM> <BR>6) <EM>Tui&nbsp;</EM> <BR>7) <EM>Landscape with White Road</EM>&nbsp; <BR>8) <EM>It can be dark here</EM></P>\n<P>The <EM>Northland Panels</EM> were painted after McCahon returned from an extensive tour of the United States. While there he visited over sixty art galleries, met curators and artists, and saw a number of large-scale abstract paintings by various contemporary American artists. These artists included Abstract Expressionists Jackson Pollock, Mark Rothko, Willem De Kooning and a number of artists working in the San Francisco Bay area.</P>\n<P>The work of the Abstract Expressionists inspired McCahon to paint on a larger scale \u00c2\u2013 with a looser, more expressive style.&nbsp;&nbsp;</P>\n<P>McCahon was fascinated by very large paintings, such as Jackson Pollock's <EM>Autumn Rhythm</EM> and Picasso's <EM>Guernica</EM>, which McCahon described as 'one of the few really splendid works' (1). It was after seeing these large works that McCahon realised the 'importance of pictures for people to walk past' (2).</P>\n<P>After his arrival back home in Titirangi, McCahon painted the <EM>Northland Panels</EM> in a single August afternoon, using house paint. However, further changes and alterations were carried out over subsequent weeks, and the work was not actually signed and dated until November that year.</P>\n<P>The <EM>Northland Panels</EM> were partly a response to the enclosure McCahon felt on his return to New Zealand.&nbsp; 'We went home to the bush of Titirangi.&nbsp; It was cold and dripping and shut in\u00c2\u2026. I fled north in memory and painted the <EM>Northland Panels</EM>.&nbsp; I was just bursting for the wide open spaces.' (3). On his imaginary 'journey' to Northland, McCahon envisaged a landscape which he remembered as being 'uniquely New Zealand' but which also had an affinity with parts of America which had overwhelmed him with their expansiveness.&nbsp;&nbsp; </P>\n<P>The size of the <EM>Northland Panels</EM> reflects McCahon's reaction to vast American landscapes.&nbsp; He had travelled to the Salt Lakes in Utah and had been awed by the incredible size of some American cities that were 'taller by far than kauri trees'. (4). The scale of the <EM>Northland Panels</EM> means the viewer is forced to walk past the panels in order to view them, creating a sense of 'walking through' the landscape.</P>\n<P>McCahon often uses written words in his paintings in order to communicate more directly with the viewer. The words 'Rain' and 'Tui, Tui, Tui' in the <EM>Northland Panels</EM> imply sounds and smells \u00c2\u2013 as well as sights. McCahon believed we should be sensitive to 'life' in a seemingly empty landscape, and treasure it. We don't see the tui in the panel 'Tui', but the word is 'heard' coming from the bush, so we know it is there.&nbsp; <BR>&nbsp;</P>\n<P>The landscape McCahon depicts is ordinary \u00c2\u2013 'snap shots' of Northland rather than glamorous tourist scenes like Mitre Peak or Milford Sound. McCahon believed that New Zealanders take the ordinary New Zealand landscape too much for granted, thereby endangering it with their indifference. 'McCahon is saying that it is a mistake to equate the landscape with \u00c2\u201cscenery\u00c2\u201d as tourist organizations do\u00c2\u2026 His concern is for a land so taken for granted that it is never truly seen for what it is.' (5).</P>\n<P>The <EM>Northland Panels</EM>, one of McCahon's major works, represents a turning point in his style. In this work we witness his continuing concern for the New Zealand landscape \u00c2\u2013 deepened by the experience of leaving, seeing new cultural and natural worlds, and then returning with a fresh outlook.</P>\n<P><STRONG>References </STRONG><BR>(1)&nbsp;Brown, Gordon H. (1993). <EM>Colin McCahon: artist</EM>. Auckland: Reed. <BR>&nbsp;Revised edition. p 88.</P>\n<P>(2)&nbsp;Brown. (1993). p 93.</P>\n<P>(3-4)&nbsp;Brown. (1993). p 95.</P>\n<P>(5)&nbsp;Brown, Gordon H. (1984). <EM>Colin McCahon: artist</EM>. Wellington: Reed. p. 96.</P>\n<P><EM>Text originally published in Tai Awatea, Te Papa's onfloor multimedia database (1998).</EM></P>",
  "narrativeSummary": "The Northland Panels consists of eight separate pieces of unstretched, unframed, hanging canvas, each one depicting a scene of rural Northland.",
  "parties": [
    {
      "id": "1502",
      "title": "Colin McCahon",
      "type": "Person"
    },
    {
      "id": "34641",
      "title": "Jackson Pollock",
      "type": "Person"
    },
    {
      "id": "1810",
      "title": "Pablo Picasso",
      "type": "Person"
    }
  ],
  "periodStyle": [
    {
      "creditLine": "Art & Architecture Thesaurus",
      "id": "303161",
      "prefLabel": "Abstract Expressionist",
      "scopeNote": "Refers to the movement in American painting, centered mainly in New York, that flourished in the 1940s and 1950s. Incorporating theories of Surrealism, Synthetic Cubism, and Neo-Plasticism, styles ranged from spontaneous, gestural compositions that paid attention to the qualities of the painting materials and stood as records of the painting process, to contemplative, near monochromatic works featuring large areas of color.",
      "title": "Abstract Expressionist [AAT]",
      "type": "Category"
    }
  ],
  "place": [
    {
      "creditLine": "Thesaurus of Geographic Names",
      "id": "2238534",
      "prefLabel": "Northland",
      "title": "Northland (New Zealand) [TGN]",
      "type": "Place"
    },
    {
      "creditLine": "Thesaurus of Geographic Names",
      "id": "2078690",
      "prefLabel": "United States",
      "scopeNote": "Settled 40,000 years ago by ancestors of Amerindians; diverse cultures developed; Spanish, French, British & others settled here from 16th cen., native cultures were largely destroyed; nation expanded westward through 19th cen.; had Civil War in 1860s; official language is English, though a sizable minority speaks Spanish, & various other languages are also spoken.",
      "title": "United States [TGN]",
      "type": "Place"
    },
    {
      "creditLine": "Thesaurus of Geographic Names",
      "id": "2753827",
      "prefLabel": "San Francisco Bay",
      "title": "San Francisco Bay (United States) [TGN]",
      "type": "Place"
    },
    {
      "creditLine": "Thesaurus of Geographic Names",
      "id": "2795093",
      "prefLabel": "Utah",
      "scopeNote": "Inhabited by 10,000 BC; Anasazi culture arrived from SW ca. AD 400; Shoshoni (including Southern Paiute, Gosiute & Ute) lived here when Spanish arrived 16-18th cen.; European-Americans arrived in 19th cen.; went USA in 1848 after the Mexican War.",
      "title": "Utah (United States) [TGN]",
      "type": "Place"
    }
  ],
  "purpose": [
    "General Collection Narrative"
  ],
  "relatedObjects": [
    {
      "id": "38664",
      "collection": "Art",
      "title": "Northland panels",
      "type": "PhysicalObject"
    }
  ],
  "relatedTopics": [
    {
      "id": "949",
      "purpose": [
        "General Collection Narrative"
      ],
      "title": "Biography of Jackson Pollock",
      "type": "Topic"
    },
    {
      "id": "950",
      "purpose": [
        "General Collection Narrative"
      ],
      "title": "Biography of Pablo Ruiz Picasso",
      "type": "Topic"
    },
    {
      "id": "947",
      "purpose": [
        "General Collection Narrative"
      ],
      "title": "Biography of Colin McCahon",
      "type": "Topic"
    }
  ],
  "subject": [
    {
      "creditLine": "Library of Congress Thesaurus for Graphic Materials I",
      "id": "420034",
      "prefLabel": "Abstract paintings",
      "title": "Abstract paintings [LCSH TGM I]",
      "type": "Category"
    }
  ],
  "topic": {
    "id": "908",
    "purpose": [
      "General Collection Narrative"
    ],
    "title": "Parade (Te Papa exhibition - 14 February 1998 to May 2001)",
    "type": "Topic"
  },
  "_meta": {
    "created": "2009-01-25T22:41:34.000+0000",
    "modified": "2009-07-15T21:34:07.000+0000"
  },
}
```

<a name="image"></a>
## Image

Endpoint: `/media`
Type value: `ImageObject`
Type IRI: `schema:ImageObject`

An image for viewing a collection resource.
Note that some collection resources do not have images.

There may be multiple image objects attached to one collection resource,
e.g. showing different angles.

Each image *object* has multiple image *files* attached,
e.g. thumbnail, preview, etc.

```json
{
  "id": "15219",
  "type": "ImageObject",
  "title": "McCahon, Colin \"Northland Panels\" 1978-0009-1/A-H to H-H",
  "sections": [
    "Art"
  ],
  "_meta": {
    "created": "2005-06-03T04:11:42.000+0000",
    "modified": "2009-07-09T06:20:50.000+0000"
  }
}
```

<a name="person"></a>
## Person

Endpoint: `/agent`
Type value: `Person`
Type IRI: `foaf:Person`

A human being associated with Te Papa collection resources.

```json
{
  "id": "1502",
  "type": "Person",
  "title": "Colin McCahon",
  "birthDate": "1 August 1919",
  "birthPlace": "Timaru",
  "deathDate": "27 May 1987",
  "deathPlace": "Auckland",
  "ethnicity": [
    "New Zealand European"
  ],
  "familyName": "McCahon",
  "gender": "Male",
  "givenName": "Colin",
  "isReferencedBy": [
    {
      "id": "946",
      "purpose": [
        "General Collection Narrative"
      ],
      "title": "McCahon's Northland Panels",
      "type": "Topic"
    },
    {
      "id": "947",
      "purpose": [
        "General Collection Narrative"
      ],
      "title": "Biography of Colin McCahon",
      "type": "Topic"
    },
    {
      "id": "950",
      "purpose": [
        "General Collection Narrative"
      ],
      "title": "Biography of Pablo Ruiz Picasso",
      "type": "Topic"
    },
    {
      "id": "949",
      "purpose": [
        "General Collection Narrative"
      ],
      "title": "Biography of Jackson Pollock",
      "type": "Topic"
    },
    {
      "id": "1475",
      "purpose": [
        "General Collection Narrative"
      ],
      "title": "New Zealand Painting Collection",
      "type": "Topic"
    },
    {
      "id": "1510",
      "purpose": [
        "General Collection Narrative"
      ],
      "title": "New Zealand watercolours and drawings",
      "type": "Topic"
    },
    {
      "id": "2164",
      "purpose": [
        "General Collection Narrative"
      ],
      "title": "Tales from Te Papa Episode 10: Angel of the Annunciation by Colin McCahon",
      "type": "Topic"
    },
    {
      "id": "3810",
      "purpose": [
        "General Collection Narrative"
      ],
      "title": "Colin McCahon: Four paintings",
      "type": "Topic"
    }
  ],
  "nationality": [
    "New Zealander"
  ],
  "sameAs": [
    "http://www.dnzb.govt.nz/dnzb/default.asp?Find_Quick.asp?PersonEssay=5M4",
    "http://www.getty.edu/vow/ULANFullDisplay?find=McCahon%2C+Colin&role=&nation=&prev_page=1&subjectid=500002821",
    "http://www.nzetc.org/tm/scholarly/name-208525.html",
    "http://en.wikipedia.org/wiki/Colin_mccahon",
    "http://www.mccahon.co.nz/",
    "http://viaf.org/viaf/42782200/"
  ],
  "_meta": {
    "created": "2005-05-31T03:43:26.000+0000",
    "modified": "2015-05-28T01:48:39.000+0000"
  }
}
```

<a name="organisation"></a>
## Organisation

Endpoint: `/agent`
Type value: `Organisation`
Type IRI: `foaf:Organization`
(note American spelling in IRI)

An organised group of people associated with Te Papa collection resources,
for example: companies, organisations, clubs, societies, etc.

```json
{
  "id": "33017",
  "type": "Organisation",
  "title": "Catholic Publishing Company",
  "associatedParties": [
    {
      "id": "1502",
      "title": "Colin McCahon",
      "type": "Person"
    }
  ],
  "_meta": {
    "created": "2008-03-10T01:28:05.000+0000",
    "modified": "2014-05-16T04:00:18.000+0000"
  }
}
```

<a name="place"></a>
## Place

Endpoint: `/place`
Type value: `Place`
Type IRI: `crm:E53_Place`

A location in space associated with Te Papa collection resources.

Place names are taken from the [Getty Thesaurus of Geographic Names](http://www.getty.edu/research/tools/vocabularies/tgn/)
(with New Zealand extensions).

```json
{
  "id": "2238534",
  "type": "Place",
  "title": "Northland (New Zealand) [TGN]",
  "broaderTerms": [
    {
      "id": "2001413",
      "type": "Place",
      "title": "North Island (New Zealand) [TGN]",
      "creditLine": "Thesaurus of Geographic Names",
      "prefLabel": "North Island",
      "scopeNote": "Northernmost of two principal islands of New Zealand, separated from South Island by Cook Strait; smaller but more densely populated than South Island; Maoris live mainly on North Island."
    }
  ],
  "creditLine": "Thesaurus of Geographic Names",
  "geoLocation": {
    "lat": -35,
    "lon": 174
  },
  "nation": [
    "New Zealand"
  ],
  "placeType": "81165/region",
  "prefLabel": "Northland",
  "_meta": {
    "created": "2008-01-24T06:33:39.000+0000",
    "modified": "2010-07-30T03:48:23.000+0000"
  }
}
```

<a name="publication"></a>
## Publication

Endpoint: `/document`
Type value: `Publication`
Type IRI: `foaf:Document`

A formally published document associated with Te Papa collection resources.
Note that these are external documents that are *not* part of the
Te Papa collections.

```json
{
  "id": "3817",
  "type": "Publication",
  "title": "The great prion wreck of 2011",
  "authors": [
    {
      "id": "16337",
      "title": "Dr Colin Miskelly",
      "type": "Person"
    },
    {
      "id": "16011",
      "title": "Graeme Taylor",
      "type": "Person"
    },
    {
      "id": "5058",
      "title": "Alan Tennyson",
      "type": "Person"
    }
  ],
  "category": [
    "Birds"
  ],
  "narrative": "<P>An estimated quarter of a million prions (Procellariidae:Pachyptila spp) died during a severe storm that affected much of New Zealand during July 2011. Starved prions of all 6 species were recovered dead, although 80% were broad-billed prions (P. vittata). Densities of dead birds on some beaches on the west coast of the North Island exceeded 1000 birds km-1.<\/P>\n<P>The 2011 prion wreck was by far the largest seabird mortality event ever recorded in New Zealand. The largest previous prion wreck recorded was about 15,000 birds in 2002. The largest previous wreck of broad-billed prions was 1385 birds in 1961. <\/P>\n<P>Download the poster for more information<\/P>",
  "parties": [
    {
      "id": "2900",
      "title": "Museum of New Zealand Te Papa Tongarewa",
      "type": "Organisation"
    },
    {
      "id": "47103",
      "title": "Department of Conservation",
      "type": "Organisation"
    }
  ],
  "place": [
    {
      "creditLine": "Thesaurus of Geographic Names",
      "id": "2001815",
      "prefLabel": "Chatham Islands",
      "scopeNote": "Two islands located in S Pacific Ocean; charted by Europeans in 1791.",
      "title": "Chatham Islands (New Zealand) [TGN]",
      "type": "Place"
    }
  ],
  "publicationDate": [
    " Aug 2012"
  ],
  "publicationType": [
    "Poster"
  ],
  "purpose": [
    "Publication"
  ],
  "relatedObjects": [
    {
      "id": "498619",
      "collection": "Birds",
      "type": "Specimen"
    },
    {
      "id": "1264558",
      "collection": "Birds",
      "type": "Specimen"
    }
  ],
  "subject": [
    {
      "creditLine": "Library of Congress Thesaurus for Graphic Materials I",
      "id": "430282",
      "prefLabel": "Storms",
      "scopeNote": "Includes the event and any resulting damage.",
      "title": "Storms [LCSH TGM I]",
      "type": "Category"
    },
    {
      "creditLine": "Library of Congress Thesaurus for Graphic Materials I",
      "id": "421093",
      "prefLabel": "Birds",
      "title": "Birds [LCSH TGM I]",
      "type": "Category"
    }
  ],
  "taxonomy": [
    {
      "id": "5823",
      "type": "Taxon"
    }
  ],
  "_meta": {
    "created": "2012-08-23T01:40:36.000+0000",
    "modified": "2013-09-11T02:09:03.000+0000"
  }
}
```

<a name="taxon"></a>
## Taxonomy

Endpoint: `/taxon`
Type value: `Taxon`
Type IRI: `tp:Taxon`

A [Linnaean biological classification](https://en.wikipedia.org/wiki/Linnaean_taxonomy)
used for specimens in the Te Papa collections.

The classification level appears in the `taxonRank` field.
The classification hierarchy levels appear in the fields:
kingdom, phylum, class, order, family, genus, species, and subspecies.

```json
{
  "id": "10352",
  "title": "Fairy Prion, Pachyptila turtur",
  "type": "Taxon",
  "basisOfRecord": "Taxon",
  "broaderRank": {
    "id": "5823",
    "type": "Taxon",
    "title": "Prion, Pachyptila",
    "commonName": [
      "Prion",
      "Petrel"
    ],
    "prefLabel": "Pachyptila",
    "scientificName": "Pachyptila"
  },
  "class": "Aves",
  "family": "Procellariidae",
  "genus": "Pachyptila",
  "kingdom": "Animalia",
  "nomenclaturalCode": "ICZN",
  "order": "Procellariiformes",
  "phylum": "Chordata",
  "prefLabel": "Pachyptila turtur",
  "scientificName": "Pachyptila turtur",
  "species": "turtur",
  "taxonRank": "Species",
  "_meta": {
    "created": "2005-05-31T05:33:21.000+0000",
    "modified": "2011-06-29T21:49:45.000+0000"
  },
}
```

<a name="category"></a>
## Category

Endpoint: `/category`
Type value: `Category`
Type IRI: `skos:Concept`

An abstract topic or subject that a thing is about.

Categories are terms taken from [controlled vocabularies](https://en.wikipedia.org/wiki/Controlled_vocabulary).
The standardised term appears in the `prefLabel` field;
equivalent alternative and common terms appear in the `altLabel` field.
Related terms appear in the `broaderTerms` and `narrowerTerms` fields.

The controlled vocabularies used (with New Zealand extensions) are:
* [Art and Architecture Thesaurus](http://www.getty.edu/research/tools/vocabularies/aat/)
* [Thesaurus for Graphic Materials](http://id.loc.gov/vocabulary/graphicMaterials)
* [Statistical standard for ethnicity](http://www.stats.govt.nz/methods/classifications-and-standards/classification-related-stats-standards/ethnicity)
* Iwi (Ministry for Culture and Heritage)
* Matauranga Maori Thesaurus (Te Papa)
* Taonga Maori Development Periods (Te Papa)

```json
{
  "id": "305",
  "type": "Category",
  "title": "kete [MMT]",
  "broaderTerms": [
    {
      "id": "318423",
      "type": "Category",
      "title": "bags [AAT]",
      "creditLine": "Art & Architecture Thesaurus",
      "prefLabel": "bags",
      "scopeNote": "Containers or receptacles of leather, cloth, paper, or other flexible material capable of being closed at the mouth."
    },
    {
      "id": "746",
      "type": "Category",
      "title": "Matauranga Maori Thesaurus [MMT]",
      "creditLine": "Matauranga Maori Thesaurus",
      "prefLabel": "Matauranga Maori Thesaurus"
    }
  ],
  "creditLine": "Matauranga Maori Thesaurus",
  "prefLabel": "kete",
  "_meta": {
    "created": "2008-08-25T00:05:27.000+0000",
    "modified": "2014-01-27T03:03:14.000+0000"
  }
}
```
