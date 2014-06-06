* [[git2prov]]
* [[svn2prov]]
* **hg2prov**

### Implementation

Related:
* http://stackoverflow.com/questions/3000095/how-to-list-all-files-in-a-repository-in-mercurial-hg
* http://stackoverflow.com/questions/7791903/how-can-i-list-a-series-of-revisions-using-hg-log

Options:
* `hg manifest [-r REV]` Print  a  list  of  version controlled files for the given revision.
    * `--all`  list files from all revisions
    * `--debug` print file revision hashes
    * ` -v` print file permissions, symlink and executable bits
* `hg locate [OPTION]... [PATTERN]...` Print files under Mercurial control in the working directory whose names match the given patterns.
    * `--rev` search the repository as it is in REV
* `hg log [OPTION]... [FILE]` Print the revision history of the specified files or the entire project.
    * `--verbose` the list of changed files and full commit message are shown.
* `hg help templates` Mercurial allows you to [customize output of commands](http://hgbook.red-bean.com/read/customizing-the-output-of-mercurial.html) through templates. You can either pass in a template from the command line, via the `--template` option, or select an existing template-style (`--style`).

### File characteristics

#### Suiting git2prov

To suit the original [[git2prov]] implementation, which has characteristics:

```
   # commit hash
   # | parent hash
   # | |
   # | |   author name
   # | |   |   author date
   # | |   |---|
   # | |   |   |   committer name
   # | |   |---|   |   committer date
   # | |   |   |   |---|
   # | |   |---|   |   |   subject (i.e. commit msg)
   # | |   |---|   |---|   |
    "%H,%P,%an,%ad,%cn,%cd,\"%s\"," -- "$file"
```

The "keywords" in mercurial (`hg help templates`) that align:

```
    node          String. The changeset identification hash, as a 40
                  hexadecimal digit string.
```

### Examples

#### Bootstrapping the model

https://dvcs.w3.org/hg/prov is the mercurial repository that the PROV-WG used to manage its Recommendation and Note documents.

```
$ hg clone https://dvcs.w3.org/hg/prov && cd prov && ls
bestpractices
dc-note
diagrams
dictionary
examples
links
model
namespace
ontology
overview
paq
presentations
primer
provenance
reports
semantics
testcases
xml
```

The local clone of https://dvcs.w3.org/hg/prov can be found from [hg paths default](http://stackoverflow.com/questions/17688274/mercurial-repository-url-equivalent-of-svn-info).

`hg log` reports file `ontology/ProvenanceOntology.owl` in changeset/rev `6412` with node `600c6fd1fdb4291ed8a156cf0be05581780ce966`, whose web page is at https://dvcs.w3.org/hg/prov/file/600c6fd1fdb4/ontology/ProvenanceOntology.owl ([first 12 characters](http://stackoverflow.com/questions/8928224/trying-to-retrieve-first-5-characters-from-string-in-bash-error): `600c6fd1fdb4`).

```
<https://dvcs.w3.org/hg/prov/file/600c6fd1fdb4/ontology/ProvenanceOntology.owl>
   prov:specializationOf <https://dvcs.w3.org/hg/prov/file/tip/ontology/ProvenanceOntology.owl>;
   prv:serializedBy      <https://dvcs.w3.org/hg/prov/raw-file/600c6fd1fdb4/ontology/ProvenanceOntology.owl>
.
```

For the full modeling, see [hg2prov.sh](https://github.com/timrdf/pvcs/blob/master/bin/hg2prov.sh#L82).


#### When did prov:invalidatedAtTime arrive in PROV-WG's ProvenanceOntology.owl?

##### Step 1) hg2prov https://dvcs.w3.org/hg/prov 
First, we load the full hg2prov of https://dvcs.w3.org/hg/prov into http://provenanceweb.org/sparql and query for the dumps of all versions of [ProvenanceOntology.owl](<https://dvcs.w3.org/hg/prov/file/tip/ontology/ProvenanceOntology.owl) and the times they were committed:

```
prefix prv:  <http://purl.org/net/provenance/ns#>
prefix nif:  <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#>
prefix prov: <http://www.w3.org/ns/prov#>
prefix nfo:  <http://www.semanticdesktop.org/ontologies/nfo/#>
prefix owl:  <http://www.w3.org/2002/07/owl#>

select distinct ?time ?hg_file
where {
  graph <http://example.org/TEMP/provenanceweb.org/source/w3-org-2011-prov/dataset/mercurial-repository> {
    ?commit a prov:Activity;
      prov:endedAtTime ?time;
      prov:generated ?revision
    .
    ?revision
      a prv:Immutable, nif:String, prov:Entity;
      prv:serializedBy ?hg_file;
      prov:specializationOf [
        a nfo:FileDataObject, prov:Entity;
        prov:alternateOf <https://dvcs.w3.org/hg/prov/file/tip/ontology/ProvenanceOntology.owl>;
      ]
    .
  }
}
order by ?time
```

##### Step 2) pvload each version into http://provenanceweb.org/sparql

Then, we load each dump into http://provenanceweb.org/sparql with [pvload.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-pvload.sh), e.g.:

```
pvload.sh https://dvcs.w3.org/hg/prov/raw-file/3a2127f3da8b/ontology/ProvenanceOntology.owl --separate-provenance
```

Knowing that we pvloaded [version 3a2127f3da8b](https://dvcs.w3.org/hg/prov/raw-file/3a2127f3da8b/ontology/ProvenanceOntology.owl) into http://provenanceweb.org/sparql, we can find which graph name it ended in:

```
prefix owl:  <http://www.w3.org/2002/07/owl#>
prefix prov: <http://www.w3.org/ns/prov#>
prefix cogs: <http://vocab.deri.ie/cogs#>
prefix sd:   <http://www.w3.org/ns/sparql-service-description#>
prefix nfo:  <http://www.semanticdesktop.org/ontologies/nfo/#>

select distinct ?hg_file
where {
  [] a cogs:Loading, prov:Activity;
     prov:used ?hg_file,
               [ a nfo:FileDataObject; prov:wasQuotedFrom ?hg_file ],
               ?abstractNG;
     prov:generated ?snapshotNG
  .
  ?abstractNG a sd:NamedGraph; sd:name ?hg_file .
  ?snapshotNG a sd:NamedGraph; prov:specializationOf ?abstract .

  graph ?hg_file { 
     prov:invalidatedAtTime a owl:DatatypeProperty
  }
}   
```

##### Step 3) Query!

Finally, after all of the dumps are loaded into http://provenanceweb.org/sparql, we can query across the PROV-O recorded by both hg2prov and pvload to find all versions of [ProvenanceOntology.owl](<https://dvcs.w3.org/hg/prov/file/tip/ontology/ProvenanceOntology.owl) that define prov:invalidatedAtTime, sorted by the mercurial commit date. We can do this by literally combining the `where` clauses of the previous two queries (since we used `?hg_file` in both).

```
prefix owl:  <http://www.w3.org/2002/07/owl#>
prefix nfo:  <http://www.semanticdesktop.org/ontologies/nfo/#>
prefix prov: <http://www.w3.org/ns/prov#>
prefix prv:  <http://purl.org/net/provenance/ns#>
prefix nif:  <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#>
prefix cogs: <http://vocab.deri.ie/cogs#>

select distinct ?time ?hg_file
where {
  graph <http://example.org/TEMP/provenanceweb.org/source/w3-org-2011-prov/dataset/mercurial-repository> {
    ?commit a prov:Activity;
      prov:endedAtTime ?time;
      prov:generated ?revision
    .
    ?revision
      a prv:Immutable, nif:String, prov:Entity;
      prv:serializedBy ?hg_file;
      prov:specializationOf [
        a nfo:FileDataObject, prov:Entity;
        prov:alternateOf <https://dvcs.w3.org/hg/prov/file/tip/ontology/ProvenanceOntology.owl>;
      ]
    .
  }
  [] a cogs:Loading, prov:Activity;
     prov:used ?hg_file,
               [ a nfo:FileDataObject; prov:wasQuotedFrom ?hg_file ],
               ?abstractNG;
     prov:generated ?snapshotNG
  .
  ?abstractNG a sd:NamedGraph; sd:name ?hg_file .
  ?snapshotNG a sd:NamedGraph; prov:specializationOf ?abstract .

  graph ?hg_file { 
     prov:invalidatedAtTime a owl:DatatypeProperty
  }
}
order by ?time
```

##### 4) Query!, with Longer timeline

If we make the portion about prov:invalidatedAtTime being defined `optional`, we can see how many commits the ontology went through before the property was defined.

```
prefix owl:  <http://www.w3.org/2002/07/owl#>
prefix nfo:  <http://www.semanticdesktop.org/ontologies/nfo/#>
prefix prov: <http://www.w3.org/ns/prov#>
prefix prv:  <http://purl.org/net/provenance/ns#>
prefix nif:  <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#>
prefix cogs: <http://vocab.deri.ie/cogs#>

select distinct ?time ?hg_file ?defined
where {
  graph <http://example.org/TEMP/provenanceweb.org/source/w3-org-2011-prov/dataset/mercurial-repository> {
    ?commit a prov:Activity;
      prov:endedAtTime ?time;
      prov:generated ?revision
    .
    ?revision
      a prv:Immutable, nif:String, prov:Entity;
      prv:serializedBy ?hg_file;
      prov:specializationOf [
        a nfo:FileDataObject, prov:Entity;
        prov:alternateOf <https://dvcs.w3.org/hg/prov/file/tip/ontology/ProvenanceOntology.owl>;
      ]
    .
  }
  [] a cogs:Loading, prov:Activity;
     prov:used ?hg_file,
               [ a nfo:FileDataObject; prov:wasQuotedFrom ?hg_file ],
               ?abstractNG;
     prov:generated ?snapshotNG
  .
  ?abstractNG a sd:NamedGraph; sd:name ?hg_file .
  ?snapshotNG a sd:NamedGraph; prov:specializationOf ?abstract .

  optional {
    graph ?hg_file { 
      prov:invalidatedAtTime a owl:DatatypeProperty; a ?defined .
      filter(?defined = owl:DatatypeProperty)
    }
  }
}
order by ?time
```

### What is next

* [[git2prov]]
* [[svn2prov]]
* **hg2prov**