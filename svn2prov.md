* [[git2prov]]
* svn2prov
* [[hg2prov]]

### Implementation

As of June 2014, [svn2prov.xsl](https://github.com/timrdf/prizms/blob/master/src/xsl/svn2prov.xsl) replaces [the one](https://github.com/tetherless-world/opendap/blob/master/data/source/opendap-org/opendap/src/grddl.xsl) created for the [opendap += PROV Pingback project](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#analyzing-the-svn-repository) circa Jan 2014, which was created to turning https://scm.opendap.org/svn/ 's XML dump into PROV-O.

* Description of the [SVN Log XML](https://github.com/tetherless-world/opendap/wiki/SVN-Log-XML) that the XSL has to wrangle.

#### Examples 

##### OPeNDAP SVN Repository


##### Prizms GitHub Repository via SVN

```
saxon.sh svn2prov.xsl xml ttl -v \
   cr-base-uri=http://provenanceweb.org \
   cr-source-id=github-com-timrdf cr-dataset-id=prizms cr-version-id=svn \
   -in svn.xml > svn.xml.ttl
```