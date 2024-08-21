Let’s use a well-known item with qualifiers and references to ensure we get results. We’ll query for the population of Germany (Q183) with qualifiers for the point in time and the reference URL.
```
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX p: <http://www.wikidata.org/prop/>
PREFIX ps: <http://www.wikidata.org/prop/statement/>
PREFIX pq: <http://www.wikidata.org/prop/qualifier/>
PREFIX pr: <http://www.wikidata.org/prop/reference/>
PREFIX prov: <http://www.w3.org/ns/prov#>

SELECT ?population ?pointInTime ?referenceUrl
WHERE {
  wd:Q183 p:P1082 ?statement .       # Germany (Q183) and its population statement
  ?statement ps:P1082 ?population .  # The population value
  OPTIONAL { ?statement pq:P585 ?pointInTime . }  # The point in time as a qualifier
  OPTIONAL {
    ?statement prov:wasDerivedFrom ?referenceNode .
    ?referenceNode pr:P854 ?referenceUrl .  # The reference URL
  }
}
LIMIT 10
```

### Explanation
#### 1. PREFIX: Defines common prefixes used in the query.
> wd: for Wikidata entities.<br>
> wdt: for direct properties in Wikidata.<br>
> p: for properties in the context of statements.<br>
> ps: for the main value of a statement.<br>
> pq: for qualifiers.<br>
> pr: for references.<br>
> prov: for provenance information.<br>

#### 2. SELECT ?population ?pointInTime ?referenceUrl: Specifies the variables to retrieve.
> ?population: The population value.<br>
> ?pointInTime: The point in time as a qualifier.<br>
> ?referenceUrl: The reference URL.<br>

#### 3. WHERE: Specifies the pattern to match in the data.
> wd:Q183 p:P1082 ?statement .: Finds the statement about the population of Germany (Q183).<br>
> ?statement ps:P1082 ?population .: Retrieves the population value from the statement.<br>
> OPTIONAL { ?statement pq:P585 ?pointInTime . }: Optionally retrieves the point in time as a qualifier.<br>
> OPTIONAL { ?statement prov:wasDerivedFrom ?referenceNode . ?referenceNode pr:P854 ?referenceUrl . }: Optionally retrieves the reference URL.<br>

### The Query Result
![image](https://github.com/user-attachments/assets/360b034f-b2b5-4ac5-83e2-c46245d42e1c)
