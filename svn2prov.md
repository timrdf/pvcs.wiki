* [[git2prov]]
* svn2prov
* [[hg2prov]]

### Implementation

The [opendap += PROV Pingback project](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#analyzing-the-svn-repository) walks through how to convert SVN's XML dump of https://scm.opendap.org/svn/ into PROV-O using [this XSL](https://github.com/tetherless-world/opendap/blob/master/data/source/opendap-org/opendap/src/grddl.xsl).

* Description of the [SVN Log XML](https://github.com/tetherless-world/opendap/wiki/SVN-Log-XML)
* https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#analyzing-the-svn-repository

#### Examples 

##### OPeNDAP SVN Repository


##### Prizms GitHub Repository via SVN

```
saxon.sh svn2prov.xsl xml ttl -v \
   cr-base-uri=http://provenanceweb.org \
   cr-source-id=github-com-timrdf cr-dataset-id=prizms cr-version-id=svn \
   -in svn.xml > svn.xml.ttl
```