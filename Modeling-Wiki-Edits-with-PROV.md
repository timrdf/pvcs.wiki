### What is first

* The modeling used here will follow the patterns established for [[Modeling VCS with PROV]].

### Related Work

* https://github.com/provbench/Wikipedia-PROV is an existing benchmark about wikipedia.
* Several related [repositories by Paolo Missier](https://github.com/PaoloMissier?tab=repositories), he points to https://github.com/PaoloMissier/wikipedia-provenance that lets users control two params for the crawl (depth of revision and depth of "user hops").
    ** [ReadUserContribXML](https://github.com/PaoloMissier/wikipedia-provenance/blob/master/src/core/ReadUserContribXML.java#L38) reads user contributions.
* Matthew Gamble extended Paolo Missier's wiki2prov to export PROV-O. His code trace to get there from the command line: 
[commandline.Wiki2prov](https://github.com/matthewgamble/wikipedia-provenance/blob/master/src/commandline/Wiki2prov.java#L131) -> [ReadXML.queryRDFByArticle](https://github.com/matthewgamble/wikipedia-provenance/blob/master/src/testInte/ReadXML.java#L82) -> [ReadPageXML.startWithPage]() -> [ReadPageXML.readXML](https://github.com/matthewgamble/wikipedia-provenance/blob/master/src/testInte/ReadPageXML.java#L76) -> [CreateProv.getData](https://github.com/matthewgamble/wikipedia-provenance/blob/master/src/testInte/CreateProv.java#L136)

### Let's get to it

https://github.com/timrdf/wikipedia is a dummy GitHub repo to [simulate the first five edits](https://github.com/timrdf/wikipedia/commits/master) of http://en.wikipedia.org/wiki/Siena_College, which begins at [revision 1189733](http://en.wikipedia.org/w/index.php?title=Siena_College&direction=prev&oldid=1189733).

The [first file commit](https://github.com/timrdf/wikipedia/commit/b6ad316c2145477c9c8fb3d26242477e67b020e1) is modeled by [[svn2prov]] as the following:

```
<http://localhost/commit/2>
   #pvcs:Commit;
   a prov:Activity;
   prov:wasAttributedTo <http://localhostid/developer/tim.l>;
   prov:endedAtTime "2014-06-18T16:57:38.000000Z"^^xsd:dateTime;
   prov:wasInformedBy <http://localhost/commit/1>;
   prov:generated <http://localhost/revision/2/trunk/21216874.txt>;
   rdfs:comment """revision 1189709 at 2003-07-24T17:47:22Z
""";
.

<http://localhost/revision/2/trunk/21216874.txt>
   a prv:Immutable, nif:String, prov:Entity;
   schema:version "2";
   #prov:value __contents of the file__
   #pvcs:hasHash [ nfo:hashAlgorithm, nfo:hashValue ];
   prov:specializationOf <http://localhost/trunk/21216874.txt>;
.
<http://localhost/trunk/21216874.txt>
   #a pvcs:Mutable;
   a  nfo:FileDataObject, prov:Entity;
   nfo:fileName                                        "/trunk/21216874.txt";
   prv:serializedBy <https://github.com/timrdf/wikipedia/trunk/21216874.txt>;
   nfo:fileURL      <https://github.com/timrdf/wikipedia/trunk/21216874.txt>;
.
```
### What is next

* Implementation at [[mw2prov]].