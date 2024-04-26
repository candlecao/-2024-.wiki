What I did:<br>
review almost all the work done by Von<br>
(Go) on to review the other two databases: SimssaDB & MusicBrainz, the schemas, and did some further reconciliation
> schema.org

further operation (with)... did some further research on Virtuoso, like query among different databases
interviewed a trainee whose name Yueqiao
> his interest in mainly composition, performance with music tech<br>
> his motive is for his master's degree, possibly skipping to above<br>
> not quite familiar with python or noSQL, linked data
 
sum up questions:...about specific and process
did some health insurance, banking issues, bought some clothes 

***

Topic: Only with ontology can you execute SPARQL query in virtuoso; even we have different ontologies, which doesn't matter, we can still use ChatGPT between our virtuoso database and the users to facilitate Music Info Retrieval.<br> 
We have been doing the ontology stuff all along, for example, an @context associated file is an ontology vocabulary.

***

**Questions Since Apr 22:**
1. I Checked the reconciled CantusDB, found the "finalis" field only matches an entity(Q) rather than a property(P). Please see: 
"finalis": "wd:Q4484726" from the @context of json. Then why not also complement the entity ID of finalis?!
2. The questions in Von's handed-over templates shared by Ich. ("[Data Processing and Reconciliation](chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https://linkedmusic.ca/pdfs/Data%20Procession%20and%20Reconciliation%20-%20Hong%20Van%20Pham.pdf)" etc.)
3. Do you have some successful instance(s) that is mapping a schema into an ontology?
4. Von: How to install "rdb2rdf" as a package to virtuoso(or is that indispensable)?
> Have you ever successfully uploaded an intact SQL DB to Virtuoso?
>> If have, ...

> about the process regarding musicBrainz
5. Some r already using Schema.org. For them, shall we still reconcile with wiki?
6. Why seemingly can I not get the right csv data after importing json-ld to open refine?
> For instance, importing the initial_compact.jsonld.<br>
>> the first layer of it: @types--MusicRelease<br>

> How to import a suite of Json-ld files smoothly into openRefine?<br>
>> The suite consists of two, one of which is the @context.<br>

7. Could you please give a general introduction of the handed-over files from Von?
> especially about MusicBrainz
>> I used one for uploading to Virtuoso. That one is from path jsonld/re-expansion_approach/restructure.json.

8. For those entities&attributes not able to be reconciled with WikiData or other Ontologies such as schema.org, we can't query via SPARQL. How would we deal with those?
> 1. We have to redefine the IRI for them, **so ontology is needed, and actually you have been doing that!**<br>
>> eg: The property cantus_id is given the url <https://cantusdatabase.org/about/id-numbers>.
> 2. But those datas(neither reconciled nor redefined) r already dumped into Virtuoso. How could we find them!?<br>--to be solved by Junjun
>> eg: simssadb:<br> 
>>> "sacred_or_secular", "file_type"...
>>> "files": redefined by <https://db.simssa.ca/files/>, but why in an in direct way?!:
>>>> "files": "simssadb_file" <- "simssadb_file": "https://db.simssa.ca/files/"<br>

>> eg: musicBrainz:<br>
>>> "trackNumber"

9. In WikiData, is P31(wdt:instance of) equivalent of rdf:instanceOf(?); is P279(wdt:subclass of) equivalent of rdfs:subClassOf?<br>
10. R2RML to be learned?
11. Has MusicBrainz since originally mapped with Schema.org?

(IIIF)


Questions: 
1. how can I reconcile with the property other than the property values?<br>
2. how to get other class of Cantus?(for json-ld reason)<br>
> if i have a lot of classes(entities)(1.chants 2.sources) to reconcile in a DB, it would be hard?! If it is only one spreadsheet, that would be easy
> should I need to know the python coding about transfering a csv to json-ld?
>> to program codes to output json-ld is taking a roundabout course cuz virtuoso can do that<br>
3. how to install a package called at the beginning<br>
rdb2rdf
4. R2RML; about Von
5. staging virtuoso
6. who is most proficient in SQL’d database, and the query lan？
col.
7. What is Lea's tel./tax **r**eduction

## 4. Pro. Ich.
### 4.1 What I did in the past
#### 4.1.1 Virtuoso
I spent most time on virtuoso:
> I can upload, dump, query.<br> 
> Map:**Relational database To Graph Data(Linked Data)**, and basically convert the schema to ontology correctly.<br>
> As to the converting tech, I may have to know another language: R2RML(RDB to RDF Mapping Language)<br>
Amazing: a real time mapping between relational database and RDF database: you add data to relational database, it automatically synchronized, you can query with SPARQL<br>
A Retrospection of/Strategy:...

#### 4.1.2 OpenRefine
I did a little further practice with "chant" items of CantusDB, and checked the reconciled version on git hub; found (out) quite some mistakes in fields like Genre and Mode:<br>
Mode->Solution:(with Anna): make a relation with mode and tonality, that is about dc:relation, (the work or Simple Knowledge Organization System)<br>
> Wiki data is more of a "word-entry dictionary" rather than a "concept" dictionary, which might make it less professional in terms of musicology<br>
>> WikiData is a mess!? Some of the properties have even no domain and range.<br>
Anyway, I find it a little embarrassing to go on with reconciliation task--thinking over it

#### 4.1.2 In my leisured time: I, was an external editor, reviewed an article commissioned by a magazine called _Digital Humanities_ in my home country. The article is about some Chinese music's linked data.
#### 4.1.3 Two interviews
1. One of my domestic tutors about some advice about linked data<br>
2. An engineer: consulted with him about the use the vision recgocnizaiton of chatGPT 4.0. I used it a little. When you r learning... interface screenshot<br>

***

### Daily Life and Questions:
I was ...<br>
occupied by many other things: health insurance...<br> 
I got another email about<br>
I hadn't realized... until a few days ago.2 emails: how can I have a zoom meeting or some other privilege/discount with the emails?
#### 4.1.2. Further "onboarding study"
##### 4.1.2.2 review the terminal operation
##### 4.1.2.3 Django, get further familiarized to that. My purpose: just to read not to grasp the skills of that.
#### 4.1.3  Further understanding/playing with CantusDB
Regarding to get fully familiar with the schema of CantusDB, I make a parallel comparison among Django models, the model instructions of our git hub web pages and the webpages of CantusDB. 
### 4.2 Questions: how to get the data in format of csv and so on? Do we have an api where we can download datas freely so as to study the data reconciliation freely?
Dockers.
### 4.3 Next week's plan
I will shift to Virtuoso Stuff, because I have known that Open refine and Json-ld might just be temporary/transitional method/formats. Sponge in Virtuoso may better facilitate the work flow.


***


After all, i want to use Django to better master the schema of all the databases to be transferred to RDF, and in order to grow a seasoned digital product manager, especially..."2.""3."

6. Invited into/having appointed a (my domestic) experiment group about ontologies-automatic-mapping 
### 4.2 **To recite your/our assignment/task and a general summary of TODO**
#### 4.2.1 Know the schema of each database
#### 4.2.2 Reconcile(entity-mapping-ish): supply/make up our databases with the properties from Wiki
#### 4.2.3 Transfer to RDF and store into Virtuoso
Do u know "federal query" or share with me
#### 4.2.4 ...
would u know _Open Linked Data Cloud_ which could skip ontology?
### 4.3 Questions
#### 4.3.0 Data Reconciliation
……To make sure of detailed task: 
* Find the "wiki ID"(@id, just IRI/URI) for classes, properties to correspond to each "entity"(including class, property, that is thing that have an IRI) of our database(s)
> Eg.: If there r no specific class from wiki data to correspond to a class of ours, then we can substitute with the parent class of the aimed class; so it is with the property's case
>> IF there is no class/property at all!, we have to define--that is the work about ontology
* Find a "wiki ID" which begins with "Q"(?) corresponding to each instance(item) of ours;
> Like Bach, Mozart, Beethoven, who r so prominent that could absolute be found with a Q-prefixed ID in wiki data
* If an instance(item) can not be found in wiki data, we just try to make sure of the class it belongs to
* In the future, we can do contribution to wiki data, which is taking over that, hereby arousing a question:
##### 4.3.0.1
about "incipit": "wdt:P1922",--I want to ask again, thank u!
#### 4.3.1 Can i know the schemas of all the databases we have soon, especially via visualization?
> Junjun: Visualization of triples counts-with respect to no matter rdf or ontologies<br>
> Jacab: Django to be learned before i get to know--is that worthy of much time primarily?
#### 4.3.2 _A lot of obstacles on computing tech_
##### 4.3.2.1 who is most proficient in Open Refine?
#### 4.3.3 Is that enough for me to only care about the new CantusDB?
> some comparison between the old and the new; mentioning the API to export json data: https://github.com/DDMAL/CantusDB
#### 4.3.4 As to Current Pipeline(p.10) of "[Openlink Virtuoso for LinkedMusic](chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https://linkedmusic.ca/pdfs/Virtuoso%20-%20LinkedMusic%20Project.pdf)", the Flattening is:
using csv files corresponding to different entities(2-dimensional tables) in a RDB?
#### 4.3.5 Where is Wikidata API? Is that [Wikidata:REST API](https://www.wikidata.org/wiki/Wikidata:REST_API)?
You talked about "Wikidata Reconciliation API".--Professor Ichiro told me that don't worry about this question now.
### 4.4 Request
2. Social I N not ready?--Ready(April 11)
3. VR
5. I want to begin the reconciliation for cantusDB if that is essentially finalized; who could be responsible to give me the data?
6. Von(? not sure of her name)--can i find her personally?
> In cantusdb.jsonld, there is a snippet '"database": "cantusdb:",'--what does the last ":" mean?<br>
7. Docker: need help
##### 4.4.1 Did u intentionally assign Jacob to tech-assist me?
Who in our lab is most professional in preliminary knowledge of database tech, whom i want to refer to for help?

***

# Hi Professor Ich, please don't have to read below:
## 1. Hanwen Zhang 张瀚文
### 1.1 How to install a package called rdb2rdf? 
According to hint of [OpenLink Virtuoso Walkthrough / Tutorial](https://www.youtube.com/watch?v=A8gVp1Wjmso), the user should install it.
### 1.2 Can u make examples of "Sponge"?(referring to context of Openlink Virtuoso for LinkedMusic, Hong Van Pham, Hanwen Zhang; [Openlink Vir for LinkedM](https://linkedmusic.ca/pdfs/Virtuoso%20-%20LinkedMusic%20Project.pdf))
### 1.3 Could u please demonstrate--how to retrieve & convert data into JSON-LD format with respect to [linkedmusic-datalake](https://github.com/DDMAL/linkedmusic-datalake)
### 1.4 _We have a staging Virtuoso instance running at [http://virtuoso.staging.simssa.ca/](http://virtuoso.staging.simssa.ca/). A McGill VPN is needed._ 
### 1.5 (Hi, guys. )Is there some tools & programing that help convert Json(-ld) to RDF
> Maybe rdfLB?<br>
> I can not log on above website<br>
### 1.6 About Future TODOs [TODOs](https://github.com/DDMAL/linkedmusic-datalake/wiki/Future-TODOs:)
How to understand the 1."nstead of having to flatten..."<br>
Where to see "See more on what I did with SIMSSADB"<br>
### 1.7 Von是如何实现属性的映射的？
***
How to usually operate on virtuoso as installed?
## 2. Jacob
### 2.0 Can u export the data of cantusDB to me as early?
### 2.1 Shall we start with(Could u please introduce) a case to showcase the use of github like [virtuoso-opensource](https://github.com/openlink/virtuoso-opensource)
### 2.2 (Apr 6) Can i take over the project files(engineering files) of CantusDB?
> So as to go through it with Django
### 2.3 Is https://arbutus.cloud.computecanada.ca/auth/login/?next=/project/containers/container/cantusdb/database%2520dumps for dumping cantus database?
### 2.4 PostgreSQL
Can it have the visualization of Schemas
## 3. Kyrie
### 3.1 As to [https://wikidata.reconci.link/](https://wikidata.reconci.link/), how to use the following URL in OpenRefine: [https://wikidata.reconci.link/en/api](https://wikidata.reconci.link/en/api).
### 3.2 How to import a json-ld into an OpenRefine?
i encountered some problems when i tried to get from URI [https://raw.githubusercontent.com/DDMAL/linkedmusic-datalake/main/cantusdb/jsonld/compact.jsonld](https://raw.githubusercontent.com/DDMAL/linkedmusic-datalake/main/cantusdb/jsonld/compact.jsonld) to ..., it prompted "...problem encountered loading a remote context"
### 3.3 Sth. that doesn't work
Create project/This Computer/Choose Files--the button doesn't respond as clicked
### 3.4 Reconcile/Facets/Best candidate's types
--explain specifically?