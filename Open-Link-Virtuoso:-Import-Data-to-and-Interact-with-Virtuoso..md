# 1. Import Data to Virtuoso
1）Before:<br>
RDB(relational database)-> flattened CSV-> reconciliation from WikiData-> json-ld-> Virtuoso<br>
2）Now:<br>
**bypass** "json-ld", from one flattened CSV to Virtuoso directly!<br>

## 1. Directly to Virtuoso via R2RML
0. example: https://github.com/candlecao/Virtuoso
[reconciled_cantus_01102024_updated_simplified_samples.csv](https://github.com/candlecao/Virtuoso/blob/main/reconciled_cantus_01102024_updated_simplified_samples.csv)
* Database/Import<br>
Create Table & Import Data:<br>
_The data is imported in table [CSV.DBA.reconciled_cantus_01102024_updated_simplified_samples_csv](http://localhost:8890/conductor/import_csv.vspx#)._<br>
* if you want to delete:<br>
Database/External Data Sources/**CSV**<br>
Linked Data/Views/
> Base URL http://localhost:8890/CSV<br>
> Generate via Wizard<br>
> automatically yields an ID property<br>
> Prepare to Execute->Execute<br>
SPARQL Query:[http://localhost:8890/CSV#](http://localhost:8890/describe/?uri=http%3A%2F%2Flocalhost%3A8890%2FCSV%23)<br>
select * where{
?s ?p ?o}
* to see where the Graph is stored:
Linked Data/Graphs

1. virtuoso-specific<br>
2. involves "R2RML" language(triples)--W3C Standard<br>
> R2RML: RDB to RDF Mapping Language<br>
> https://www.w3.org/TR/r2rml/<br>

3. involves ontology<br>
> reuses ontology<br>
> yields ontology<br>
4. needs package: https://github.com/candlecao/Virtuoso
5. unaccomplished: URIs are not customized yet; undistinguished properties: Some URIs are taken wrongly as strings rather than another "object". 

## 2. Use an intended package called "RDFLib" with python
rdflib 7.0.0:<br>
[rdflib 7.0.0](https://rdflib.readthedocs.io/en/stable/)
2.0 example:<br>
Python file: csv2rdf_by_RDFLib.py<br>
It imports a class called Graph(from rdflib module) and with a ".add" method of that, composite a turtle(a serialized RDF) document.<br>
Named Graph IRI: http://localhost:8890/DAV/YueQiao_makes_triples<br>
2.1 other comments:
--It progressed (compared to Van's coding).
> goes without .owl<br>
> as for genre, needs a conditional judgement<br>

## 3. With ChatGpt's reading .owl file then automatic yielding python codes
3.0 example:<br>
request text:<br>
> askGPT_aboutConversion_csvToRdf.txt<br>
> @prefix : <http://www.semanticweb.org/LinkedMusic/ontologies//> .<br>
> @prefix owl: <http://www.w3.org/2002/07/owl#> .<br>
> @prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .<br>
> @prefix wdt: <http://www.wikidata.org/prop/direct/> .<br>
> @prefix xml: <http://www.w3.org/XML/1998/namespace> .<br>
> @prefix xsd: <http://www.w3.org/2001/XMLSchema#> .<br>
> @prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .<br>
> @prefix schema: <http://schema.org/> .<br>
> @prefix cantusDB: <https://cantusdatabase.org/> .<br>
> @base <http://www.semanticweb.org/LinkedMusic/ontologies//> .<br>
> <http://www.semanticweb.org/LinkedMusic/ontologies/> rdf:type owl:Ontology .<br>
> wdt:P136 rdf:type owl:ObjectProperty ;<br>
>          rdfs:domain cantusDB:chant ;<br>
>          rdfs:label "genre_ObjectProperty" .<br>
> cantusDB:sources rdf:type owl:ObjectProperty ;<br>
>                  rdfs:domain cantusDB:chant ;<br>
>                  rdfs:label "src_link" .<br>
> schema:genre rdf:type owl:DatatypeProperty ;<br>
>              rdfs:domain cantusDB:chant ;<br>
>              rdfs:label "genre_DatatypeProperty" .<br>
> wdt:P1922 rdf:type owl:DatatypeProperty ;<br>
>           rdfs:domain cantusDB:chant ;<br>
>           rdfs:label "incipit" .<br>
> cantusDB:chant rdf:type owl:Class ;<br>
>                rdfs:label "Chant" .<br>
> cantusDB:source rdf:type owl:Class ;<br>
>                 rdfs:label "Source" .<br>
Named Graph IRI: http://localhost:8890/DAV/Jun<br>
3.1 attention:<br>

--An issue on github: which is the best way?
Some people recommend "2.".

# 2. Interact with Virtuoso
Any attribute should be mapped to an URI before it can be retrieved with SPARQL.
Named Graph
## 1. Query (with SPARQL)
> Key Word
> SPARQL Endpoint
> Interface/ISQL
> Terminal

## 2. Query different databases in virtuoso

# 3. Other Thinking and Future to Do
## 1. Need we use ontology on earth?
Indeed, linkedData can only rely on RDF rather than Ontology--RDFs or Owl.<br>
我和Ich达成的认识的一致：However, may we see it in another way--When a RDF data groups is created, the ontology exists objectively?
> We are not working on creating an ontology, but the mapping between a CSV(or RDB) and RDF should just go through assertion for URIs for classes, instances, properties. 
## 2. Sponge
## 3. Why not: from schema to ontology?

***

Question:
How to make an interface to input the base ontology so as to resolve the "URIs are not customized yet" question?
How to feed a lot of owl statements to big language model?
Python & VSC training with the PPT
Could you please send me the "solomn"(Ich)?