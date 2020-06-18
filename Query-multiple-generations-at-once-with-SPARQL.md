the symbol * will fetch multiple generations

```SPARQL
SELECT ?item ?itemLabel ?linkTo {
  wd:Q42196 wdt:P171* ?item
  OPTIONAL { ?item wdt:P171 ?linkTo }
  SERVICE wikibase:label {bd:serviceParam wikibase:language "en" }
}```