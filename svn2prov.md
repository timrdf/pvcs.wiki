* [[git2prov]]
* **svn2prov**
* [[hg2prov]]

### Implementation

As of June 2014, [svn2prov.xsl](https://github.com/timrdf/pvcs/blob/master/src/xsl/svn2prov.xsl) replaces [the one](https://github.com/tetherless-world/opendap/blob/master/data/source/opendap-org/opendap/src/grddl.xsl) created for the [opendap += PROV Pingback project](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#analyzing-the-svn-repository), which was created circa Jan 2014 to turn https://scm.opendap.org/svn/ into PROV-O.

* Description of the [SVN Log XML](https://github.com/tetherless-world/opendap/wiki/SVN-Log-XML) that the XSL has to wrangle.

### Usage

[svn2prov.xsl](https://github.com/timrdf/pvcs/blob/master/src/xsl/svn2prov.xsl) accepts an optional parameter "svn" (`<xsl:param name="svn" select="''"/>`), which is the web URL base for the repository and the root of the files mentioned in the log. [svn2prov.sh](https://github.com/timrdf/pvcs/blob/master/bin/svn2prov.sh#L22) attempts to determine the repository root and provides it to svn2prov.xsl if it is available.

For example, `svn=https://scm.opendap.org/svn` for [what we did for OPeNDAP](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#analyzing-the-svn-repository).

#### Examples 

##### OPeNDAP SVN Repository

See [opendap += PROV Pingback project](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#analyzing-the-svn-repository) for a walk through.

##### Prizms GitHub Repository via SVN

```
saxon.sh svn2prov.xsl xml ttl -v \
   cr-base-uri=http://provenanceweb.org \
   cr-source-id=github-com-timrdf cr-dataset-id=prizms cr-version-id=svn \
   -in svn.xml > svn.xml.ttl
```

##### Internal SVN repo

```
svn=https://scm.opendap.org/svn
saxon.sh ../../src/svn2prov.xsl xml ttl -w -od manual -v svn=$svn `cr-sdv.sh --attribute-value` -in source/my-svn-log.xml
```

### What is next

* [[git2prov]]
* **svn2prov**
* [[hg2prov]]