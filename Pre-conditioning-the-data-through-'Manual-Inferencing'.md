# !!! This page is out no longer up to date 

This page is no longer being updated. We will leave it here for reference, but the INSERT queries below are all now implemented in code, so for the 'actual' queries that are used to create the cache you should look at the code.

The queries are now located in the directory `/docker/cache/pre-condition-files`


# Historical Content
## Inversing basic sfWithin and sfContains

### sfWithin
```
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

INSERT { GRAPH <http://linked.data.gov.au/dataset/cache_inference> {
    ?y geo:sfContains ?x .
} }
WHERE {
   ?x geo:sfWithin ?y .
   FILTER NOT EXISTS { ?y geo:sfContains ?x } # not actually needed - duplicates aren't instantiated in a triple store
   FILTER NOT EXISTS { ?y geo:sfEquals ?x }
   FILTER NOT EXISTS { ?y owl:sameAs ?x }
   FILTER ( !sameTerm(?y, ?x) )
}
```

### sfContains
```
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

INSERT { GRAPH <http://linked.data.gov.au/dataset/cache_inference> {
    ?y geo:sfWithin ?x .
} }
WHERE {
   ?x geo:sfContains ?y .
   FILTER NOT EXISTS { ?y geo:sfWithin ?x } # can be omitted
   FILTER NOT EXISTS { ?y geo:sfEquals ?x }
   FILTER NOT EXISTS { ?y owl:sameAs ?x }
   FILTER ( !sameTerm(?y, ?x) )
}
```

## Inversing reified triples in a linkset

### sfContains to sfWithin
```
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX ipo: <http://purl.org/dc/terms/isPartOf> 
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX hgm: <http://linked.data.gov.au/def/loci/hadGenerationMethod>

INSERT { GRAPH <http://linked.data.gov.au/dataset/cache_inference> {
   _:b ipo: ?ls ;
       rdf:subject ?y ;
       rdf:predicate geo:sfWithin ;
       rdf:object ?x .
   _:b hgm: ?gm .
} }
WHERE {
   ?st ipo: ?ls . 
   ?st rdf:subject ?x .
   ?st rdf:predicate geo:sfContains .
   ?st rdf:object ?y .
    OPTIONAL {
        ?st hgm: ?gm .
    }
   FILTER NOT EXISTS {     
    ?s2 ipo: ?ls . 
    ?s2 rdf:subject ?y .
    ?s2 rdf:predicate geo:sfWithin .
    ?s2 rdf:object ?x 
   }
   FILTER NOT EXISTS { ?y geo:sfEquals ?x }
   FILTER NOT EXISTS { ?y owl:sameAs ?x }
   FILTER ( !sameTerm(?y, ?x) )
}
```

### sfWithin to sfContains
```
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX ipo: <http://purl.org/dc/terms/isPartOf> 
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX hgm: <http://linked.data.gov.au/def/loci/hadGenerationMethod>

INSERT { GRAPH <http://linked.data.gov.au/dataset/cache_inference> {
   _:b ipo: ?ls ;
       rdf:subject ?y ;
       rdf:predicate geo:sfContains ;
       rdf:object ?x .
   _:b hgm: ?gm .
} }
WHERE {
   ?st ipo: ?ls . 
   ?st rdf:subject ?x .
   ?st rdf:predicate geo:sfWithin .
   ?st rdf:object ?y .
    OPTIONAL {
        ?st hgm: ?gm .
    }
   FILTER NOT EXISTS {     
    ?s2 ipo: ?ls . 
    ?s2 rdf:subject ?y .
    ?s2 rdf:predicate geo:sfContains .
    ?s2 rdf:object ?x 
   }
   FILTER NOT EXISTS { ?y geo:sfEquals ?x }
   FILTER NOT EXISTS { ?y owl:sameAs ?x }
   FILTER ( !sameTerm(?y, ?x) )
}
```

### Invert reflexive transitiveSfOverlap
```
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX ipo: <http://purl.org/dc/terms/isPartOf> 
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX hgm: <http://linked.data.gov.au/def/loci/hadGenerationMethod>
PREFIX geox: <http://linked.data.gov.au/def/geox#>

INSERT { GRAPH <http://linked.data.gov.au/dataset/cache_inference> {
   _:b ipo: ?ls ;
       rdf:subject ?y ;
       rdf:predicate geox:transitiveSfOverlap ;
       rdf:object ?x .
   _:b hgm: ?gm .
} }
WHERE {
   ?st ipo: ?ls . 
   ?st rdf:subject ?x .
   ?st rdf:predicate geox:transitiveSfOverlap .
   ?st rdf:object ?y .
    OPTIONAL {
        ?st hgm: ?gm .
    }
   FILTER NOT EXISTS {     
    ?s2 ipo: ?ls . 
    ?s2 rdf:subject ?y .
    ?s2 rdf:predicate geox:transitiveSfOverlap .
    ?s2 rdf:object ?x 
   }
   FILTER NOT EXISTS { ?y geo:sfEquals ?x }
   FILTER NOT EXISTS { ?y owl:sameAs ?x }
   FILTER ( !sameTerm(?y, ?x) )
}
```

## Adding ASGS inferences
### isStatisticalAreaLevel1Of - isStatisticalAreaLevel4Of, and isStateOrTerritoryOf
```
PREFIX asgs: <http://linked.data.gov.au/def/asgs#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
INSERT {
    GRAPH <http://linked.data.gov.au/dataset/cache_inference> {
        ?s geo:sfContains ?o .
        ?o geo:sfWithin ?s .
        _:b1 rdf:subject ?s ;
             rdf:predicate geo:sfContains ;
             rdf:object ?o .
        _:b2 rdf:subject ?o ;
             rdf:predicate geo:sfWithin ;
             rdf:object ?s .
    }
}
WHERE { 
	?s asgs:isStatisticalAreaLevel1Of ?o .
}
```

```
PREFIX asgs: <http://linked.data.gov.au/def/asgs#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
INSERT {
    GRAPH <http://linked.data.gov.au/dataset/cache_inference> {
        ?s geo:sfContains ?o .
        ?o geo:sfWithin ?s .
        _:b1 rdf:subject ?s ;
             rdf:predicate geo:sfContains ;
             rdf:object ?o .
        _:b2 rdf:subject ?o ;
             rdf:predicate geo:sfWithin ;
             rdf:object ?s .
    }
}
WHERE { 
	?s asgs:isStatisticalAreaLevel2Of ?o .
}
```

```
PREFIX asgs: <http://linked.data.gov.au/def/asgs#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
INSERT {
    GRAPH <http://linked.data.gov.au/dataset/cache_inference> {
        ?s geo:sfContains ?o .
        ?o geo:sfWithin ?s .
        _:b1 rdf:subject ?s ;
             rdf:predicate geo:sfContains ;
             rdf:object ?o .
        _:b2 rdf:subject ?o ;
             rdf:predicate geo:sfWithin ;
             rdf:object ?s .
    }
}
WHERE { 
	?s asgs:isStatisticalAreaLevel3Of ?o .
}
```

```
PREFIX asgs: <http://linked.data.gov.au/def/asgs#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
INSERT {
    GRAPH <http://linked.data.gov.au/dataset/cache_inference> {
        ?s geo:sfContains ?o .
        ?o geo:sfWithin ?s .
        _:b1 rdf:subject ?s ;
             rdf:predicate geo:sfContains ;
             rdf:object ?o .
        _:b2 rdf:subject ?o ;
             rdf:predicate geo:sfWithin ;
             rdf:object ?s .
    }
}
WHERE { 
	?s asgs:isStatisticalAreaLevel4Of ?o .
}
```

```
PREFIX asgs: <http://linked.data.gov.au/def/asgs#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
INSERT {
    GRAPH <http://linked.data.gov.au/dataset/cache_inference> {
        ?s geo:sfContains ?o .
        ?o geo:sfWithin ?s .
        _:b1 rdf:subject ?s ;
             rdf:predicate geo:sfContains ;
             rdf:object ?o .
        _:b2 rdf:subject ?o ;
             rdf:predicate geo:sfWithin ;
             rdf:object ?s .
    }
}
WHERE { 
    ?s asgs:isStateOrTerritoryOf ?o .
}
```

> Shane: The above might be able to be replaced with a single query (untested), see below
```
PREFIX asgs: <http://linked.data.gov.au/def/asgs#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX w1: <http://linked.data.gov.au/def/asgs#isStatisticalAreaLevel1Of>
PREFIX w2: <http://linked.data.gov.au/def/asgs#isStatisticalAreaLevel2Of>
PREFIX w3: <http://linked.data.gov.au/def/asgs#isStatisticalAreaLevel3Of>
PREFIX w4: <http://linked.data.gov.au/def/asgs#isStatisticalAreaLevel4Of>
PREFIX w5: <http://linked.data.gov.au/def/asgs#isStateOrTerritoryOf>

INSERT {
    GRAPH <http://linked.data.gov.au/dataset/cache_inference> {
        ?s geo:sfContains ?o .
        ?o geo:sfWithin ?s .
        _:b1 rdf:subject ?s ;
             rdf:predicate geo:sfContains ;
             rdf:object ?o .
        _:b2 rdf:subject ?o ;
             rdf:predicate geo:sfWithin ;
             rdf:object ?s .
    }
}
WHERE { 
	?s w1:|w2:|w3:|w4:|w5: ?o .
}
```


### Not really inferencing, but add this too:
```
@prefix dcat: <http://www.w3.org/ns/dcat#> .

<http://linked.data.gov.au/dataset/gnaf> a dcat:Dataset .
<http://linked.data.gov.au/dataset/gnaf-2016-05> a dcat:Dataset .
<http://linked.data.gov.au/dataset/geofabric> a dcat:Dataset .
<http://linked.data.gov.au/dataset/asgs2016> a dcat:Dataset .
<http://linked.data.gov.au/dataset/asgs2011> a dcat:Dataset .
```