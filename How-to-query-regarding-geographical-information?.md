For example, calculate the distance between two places.
### 1. A Mathematical Method
* Example RDF:
```
@prefix ex: <http://example.org/places#> .
@prefix geo: <http://www.w3.org/2003/01/geo/wgs84_pos#> .

ex:Place1 a geo:SpatialThing ;
          geo:lat "40.712776"^^xsd:float ;  # 纽约 (New York)
          geo:long "-74.005974"^^xsd:float .

ex:Place2 a geo:SpatialThing ;
          geo:lat "34.052235"^^xsd:float ;  # 洛杉矶 (Los Angeles)
          geo:long "-118.243683"^^xsd:float .
```
* SPARQL for Virtuoso:
```
PREFIX ex: <http://example.org/places#> 
PREFIX geo: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geof: <http://www.opengis.net/def/function/geosparql/>
PREFIX unit: <http://www.opengis.net/def/uom/OGC/1.0/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?distance
WHERE {
  ex:Place1 geo:lat ?lat1 ;
            geo:long ?long1 .
  ex:Place2 geo:lat ?lat2 ;
            geo:long ?long2 .

  BIND(xsd:float(?lat1) AS ?lat1f)
  BIND(xsd:float(?long1) AS ?long1f)
  BIND(xsd:float(?lat2) AS ?lat2f)
  BIND(xsd:float(?long2) AS ?long2f)

  BIND(?lat1f * (3.141592653589793 / 180) AS ?lat1Rad)
  BIND(?long1f * (3.141592653589793 / 180) AS ?long1Rad)
  BIND(?lat2f * (3.141592653589793 / 180) AS ?lat2Rad)
  BIND(?long2f * (3.141592653589793 / 180) AS ?long2Rad)

  BIND(?lat2Rad - ?lat1Rad AS ?dLat)
  BIND(?long2Rad - ?long1Rad AS ?dLon)

  BIND(bif:sin(?dLat / 2) * bif:sin(?dLat / 2) AS ?aPart1)
  BIND(bif:cos(?lat1Rad) * bif:cos(?lat2Rad) AS ?aPart2)
  BIND(bif:sin(?dLon / 2) * bif:sin(?dLon / 2) AS ?aPart3)

  BIND(?aPart1 + ?aPart2 * ?aPart3 AS ?a)
  BIND(2 * bif:atan2(bif:sqrt(?a), bif:sqrt(1 - ?a)) AS ?c)
  BIND(6371000 * ?c AS ?distance) # Earth's radius in meters
}
```
* After execution, the result is: 3935745.6136397374794 meters.

### 2. Using `bif:st_distance` function
* Example RDF:
```
@prefix ex: <http://example.org/places#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix geo: <http://www.opengis.net/ont/geosparql#> .

ex:New_York a geo:Feature ;
    rdfs:label "New York" #(纽约);
    geo:geometry "POINT(-74.005974 40.712776)"^^geo:wktLiteral .

ex:Los_Angeles a geo:Feature ;
    rdfs:label "Los Angeles" #(洛杉矶) ;
    geo:geometry "POINT(-118.243683 34.052235)"^^geo:wktLiteral . 
```
* SPARQL for Virtuoso:
```
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
SELECT ?geo1 ?geo2 (bif:st_distance(?geo1, ?geo2)) 
WHERE {
     ?s1 rdfs:label "New York" ; 
geo:geometry ?geo1 .
     ?s2 rdfs:label "Los Angeles" ; 
geo:geometry ?geo2 .
}
```
* After execution, the result is: 3933.5437028006244873 kilometers.