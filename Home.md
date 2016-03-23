* [[Modeling VCS with PROV]]
* Implementations
    * [[git2prov]]
    * [[svn2prov]]
    * [[hg2prov]]
    * [junit2earl](https://github.com/timrdf/pvcs/blob/master/src/xsl/junit2earl.xsl)
* Related work:
    * http://www.secold.org/home crawls open source code available on the Internet. Then, it applys source code analysis techniques in different levels (e.g. syntax) over the source code, and extracts facts. It assignes derefrencable unique IDs (i.e. URI) to each extracted resource. All facts are saved into a triple store. The result is available publicy as a Linked Data endpoint. Version Control: It connects to public version control repositories. Then, it extracts version control information like developers' contribution and commits etc. The result is connected to Source Code facts.