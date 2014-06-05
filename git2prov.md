* git2prov
* [[svn2prov]]
* [[hg2prov]]

### Implementation

#### git2provConverter.js

http://git2prov.org (project is [on GitHub](https://github.com/mmlab/Git2PROV))

[git2provConverter.js](https://github.com/mmlab/Git2PROV/blob/master/lib/git2provConverter.js) uses [PROV-JSON](http://www.w3.org/Submission/prov-json/) as its native representation.


Find all files in the repository [git2provConverter.js#75](https://github.com/mmlab/Git2PROV/blob/master/lib/git2provConverter.js#L75):

```
git --no-pager log --pretty=format: --name-only --diff-filter=A
```

Find characteristics of a given file [git2provConverter.js#107](https://github.com/mmlab/Git2PROV/blob/master/lib/git2provConverter.js#L107):

```
  var commitHash = options['shortHashes']?"%h":"%H";
  var parentHash = options['shortHashes']?"%p":"%P";
  ...
  // Next, do a git log for each file to find out about all commits, authors, 
  // the commit parents, and the modification type

  // This will output the following: Commit hash, Parent hash(es), Author name, 
  // Author date, Committer name, Committer date, Subject, name-status

  // This translates to: activity (commit), derivations, agent (author), 
  // starttime, agent (committer), endtime, prov:label (Commit message)
  git --no-pager log --date=iso --name-status --pretty=format: \
    ...currentEntity+','+commitHash+','+parentHash+',%an,%ad,%cn,%cd,%s...
```

## Rework

