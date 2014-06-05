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

## Rework

