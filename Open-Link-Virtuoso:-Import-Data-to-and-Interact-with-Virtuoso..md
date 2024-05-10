# A. Import Data to Virtuoso(3 roads)
## 1）Before:<br>
RDB(relational database)-> flattened CSV-> reconciliation from WikiData-> **json-ld**-> Virtuoso<br>
## 2）Now:<br>
**bypass** "json-ld": from one flattened CSV to Virtuoso **directly!**<br>

## 1. Directly to Virtuoso via R2RML
needs package: https://github.com/candlecao/Virtuoso<br>
### 1.0 example: https://github.com/candlecao/Virtuoso
[reconciled_cantus_01102024_updated_simplified_samples.csv](https://github.com/candlecao/Virtuoso/blob/main/reconciled_cantus_01102024_updated_simplified_samples.csv)
* Database/Import/Upload file<br>
...Create Table & Import Data:<br>
_The data is imported in table [CSV.DBA.reconciled_cantus_01102024_updated_simplified_samples_csv](http://localhost:8890/conductor/import_csv.vspx#)._<br>
* if you want to delete:<br>
Database/SQL Database Objects/**CSV**<br>
* if you want to convert CSV to RDF:<br>
Linked Data/Views/
> Base URL http://localhost:8890/CSV<br>
> Generate via Wizard<br>
> automatically yields an ID property<br>
> Prepare to Execute->Execute<br>
SPARQL Query:[http://localhost:8890/CSV#](http://localhost:8890/describe/?uri=http%3A%2F%2Flocalhost%3A8890%2FCSV%23)<br>
`select * where{?s ?p ?o}`
* to see where the Graph is stored:
Linked Data/Graphs
### 1.1 comments:<br>
>(1) virtuoso-specific<br>
>(2) involves "R2RML" language(triples)--W3C Standard<br>
>> RDB to RDF Mapping Language<br>
>> https://www.w3.org/TR/r2rml/<br>

>(3) involves ontology<br>
>> reuses ontology<br>
>> yields ontology:[http://localhost:8890/schemas/CSV#](http://localhost:8890/schemas/CSV#)<br>

### 1.2. unaccomplished and substitute: <br>
URIs are not customized yet; undistinguished properties: Some URIs are taken wrongly as strings rather than another "object". 
* substitue:<br>
> From terminal into SQL, use R2RML: Please see "cantus_simplified_samples**.sql**". At present, we can only query via terminal or ISQL interface.
>> `SPARQL SELECT * FROM <http://example.com/> WHERE {?s ?p ?o .};` 
## 2. Use an intended package called "RDFLib" with python
[rdflib 7.0.0](https://rdflib.readthedocs.io/en/stable/)<br>
### 2.0 example:<br>
Python file: csv2rdf_by_RDFLib.py<br>
It imports a class called Graph(from rdflib module) and with a ".add" method of that, **composite a turtle(a serialized RDF) document**:<br>
> test.ttl<br>

Then upload from Linked Data/Quad Store Upload<br>
Named Graph IRI: http://localhost:8890/DAV/YueQiao_makes_triples<br>
### 2.1 other comments:<br>
--It progressed (compared to Van's coding).
> goes without .owl<br>
> as for genre, needs a conditional judgement<br>

## 3. With ChatGpt's reading .owl file then automatic yielding python codes
### 3.0 example:<br>
request text:<br>
askGPT_aboutConversion_csvToRdf.txt<br>
> `wdt:P136 rdf:type owl:ObjectProperty ;`<br>
> `         rdfs:domain cantusDB:chant ;`<br>
> `         rdfs:label "genre_ObjectProperty" .`<br>
> `cantusDB:sources rdf:type owl:ObjectProperty ;`<br>
> `                 rdfs:domain cantusDB:chant ;`<br>
> `                 rdfs:label "src_link" .`<br>
> `schema:genre rdf:type owl:DatatypeProperty ;`<br>
> `             rdfs:domain cantusDB:chant ;`<br>
> `             rdfs:label "genre_DatatypeProperty" .`<br>
> `wdt:P1922 rdf:type owl:DatatypeProperty ;`<br>
> `          rdfs:domain cantusDB:chant ;`<br>
> `          rdfs:label "incipit" .`<br>
...
it fed back "testGpt.ttl"<br>
Named Graph IRI: http://localhost:8890/DAV/Jun<br>
### 3.1 attention:<br>
Should we distinguish between objectProperty and DatatypeProperty?!
--An issue on github: which is the best way?<br>
Some people don't recommend Method "1.".
* All roads lead to Rome.
***

# B. Interact with Virtuoso
* a brief impression from Virtuoso: RDB vs. LinkedData
* Any attribute/field should be mapped to an URI to represent property before it can be retrieved with SPARQL.<br>
--To conclude from A. we map with the help either from R2RML or from RDFLib or from .owl...
* Named Graph: A graph as apposed to a RDB has a URI.<br>
> Linked Data/Graphs/Graphs
## 1. Query (with SPARQL)
### 1.0 faceted search (with Key Word)<br>
http://localhost:8890/fct/<br>
> eg: search "genre"<br>

### 1.1 SPARQL Interface<br>
Linked Data/SPARQL
### 1.2 [SPARQL Endpoint](http://localhost:8890/sparql/)<br>
`select distinct ?Concept where {[] a ?Concept} LIMIT 100`<br>
--to check how many classes in a knowledge base. eg: http://localhost:8890/DAV/YueQiao_makes_triples
> --to explore the latent ontology layout in a knowledge base
### 1.3 ISQL<br>
>> `SPARQL SELECT * FROM <http://example.com/> WHERE {?s ?p ?o .};`
### 1.4 Terminal<br>
...
## 2. Query different databases in virtuoso
### 2.0 Query among CantusDB and SimssaDB and ...<br>
* Linked Data/Graphs/Graphs: urn:simssadb urn:cantusdb<br>
* ask GPT: 
_As @prefix wdt: http://www.wikidata.org/prop/direct/ is known, I have two Graphs in open link virtuoso, named respectively “urn:simssadb”, “urn:cantusdb”. How can I look for all the triples with the Property wdt:P136 in both of the two Graphs. Please give the SPARQL codes._<br>
* reply:<br>
`PREFIX wdt: <http://www.wikidata.org/prop/direct/>`<br>
`SELECT * `<br>
`WHERE {`<br>
`  {`<br>
`    GRAPH <urn:simssadb> {`<br>
`      ?s wdt:P136 ?o .`<br>
`    }`<br>
`  }`<br>
`  UNION`<br>
`  {`<br>
`    GRAPH <urn:cantusdb> {`<br>
`      ?s wdt:P136 ?o .`<br>
`    }`<br>
`  }`<br>
`}`<br>
## 3. Export Data
### 3.1 use CONSTRUCT of SPARQL
`CONSTRUCT {?s ?p ?o}`<br>
`FROM <http://localhost:8890/DAV/YueQiao_makes_triples>`<br>
`WHERE {?s ?p ?o}`<br>
——had better run it in [SPARQL Endpoint](http://localhost:8890/sparql/) rather than the SPARQL interface.
### 3.2 use virtuoso-specific language through ISQL
1. CREATE PROCEDURE dump_one_graph
> dump_one_graph(将virtuoso中的Named Graph以ttl的格式导出来).txt<br>

2. dump_one_graph ('<URI of the Named Graph>', './Yueqiao_dataset_exported_', 1000000000);
--The second underscore is for dividing the file when it's too big.<br>
Then it exports as ".ttl.graph" and ".ttl.gz".
# 4. Other Thinking and Future to Do
## 4.0. Sponge
## 4.1. Need we use ontology on earth?
### 4.1.1 Indeed, linkedData can only rely on RDF rather than Ontology--RDFs or Owl.<br>
### 4.1.2 --Reaching a Consensus：yet may we see it in another way--When RDF data groups are created, the ontology takes form objectively?
> We are not working on creating an ontology, but the mapping between a CSV(or RDB) and RDF should just go through assertion for URIs for classes, instances, properties. <br>
### 4.1.3 Does Wikidata have an ontology on earth?
eg:genre->Data type: Item vs. incipit->Data type: Monolingual text
### 4.1.4 We are still using schema.org etc.<br>
## 4.2. An ontology could be a very complex network.
> see [DBpedia](http://www.usources.cn/webvowl/#iri=http://www.usources.cn/ont/ontology/visont?g=http://ont.library.sh.cn/graph/dbpedia-owl)
## 4.3. ...

Thank you for your time, and appreciate support from Ichiro, Yueqiao, and everybody!
***

Question:
0. Get familiar with MusicBrainz and look into that how the datas are obtained.<br>
1. How to make an interface to input the base ontology so as to resolve the "URIs are not customized yet" question?<br>
We can upload foaf successfully.<br>
2. How to feed a lot of owl statements to big language model?<br>
3. Python & VSC training with the PPT<br>
4. Could you please send me the "solomn"(Ich)?<br>