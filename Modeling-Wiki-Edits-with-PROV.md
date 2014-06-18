### What is first

* The modeling used here will follow the patterns established for [[Modeling VCS with PROV]].

### Related Work

Matthew Gamble extended Paolo Missier's wiki2prov to export PROV-O. His code trace to get there from the command line: 
[commandline.Wiki2prov](https://github.com/matthewgamble/wikipedia-provenance/blob/master/src/commandline/Wiki2prov.java#L131) -> [ReadXML.queryRDFByArticle](https://github.com/matthewgamble/wikipedia-provenance/blob/master/src/testInte/ReadXML.java#L82) -> [ReadPageXML.startWithPage]() -> [ReadPageXML.readXML](https://github.com/matthewgamble/wikipedia-provenance/blob/master/src/testInte/ReadPageXML.java#L76) -> [CreateProv.getData](https://github.com/matthewgamble/wikipedia-provenance/blob/master/src/testInte/CreateProv.java#L136)

### Let's get to it

https://github.com/timrdf/wikipedia is a dummy GitHub repo to [simulate the first five edits](https://github.com/timrdf/wikipedia/commits/master) of http://en.wikipedia.org/wiki/Siena_College, which begins at [revision 1189733](http://en.wikipedia.org/w/index.php?title=Siena_College&direction=prev&oldid=1189733).

### What is next

