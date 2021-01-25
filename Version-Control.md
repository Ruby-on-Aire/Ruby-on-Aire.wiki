Project managed on [GitHub](https://github.com/Ruby-on-Aire);
[Semantic Versioning](https://semver.org/) based on [GitFlow](https://gitversion.net/docs/git-branching-strategies/gitflow-examples). 

### Semantic versioning rule summary (see the complete rules [here](https://semver.org)):
1. Official release version numbers consist of three integers separated by dots: `<major>.<minor>.<patch>`
1. Minor release numbers change when a suite of new features is added without breaking existing usage interfaces.
1. Major release numbers change (and minor release goes to zero) when a change is made that could affect existing interfaces.
1. Patch release numbers record critical bug fixes (hotfixes) to already-released code. 
1. Pre-release code is identified by a full version number followed by a hyphen and a further description. 
This usually begins with `-alpha-` for features under development and `-beta-` for features being tested for the next official release.
1. Working builds can also have a build tag appended after a "+" sign.

### Branch naming and usage rules:
1. **main**: The only commits on the **main** branch are official major or minor releases. 
They are tagged with their version numbers in the form "v*x*.*y*.0".
The patch level on all main branch commits is always zero.
2. **support**: A branch named **support-*x*.*y*** is always created from the commit on the main branch tagged "v*x*.*y*.0".
Commits to the **support** branches are always patch releases of the corresponding minor release, 
and are tagged "v*x*.*y*.*z*", where *z* is increased by one for each commit on the **support** branch.
3. **develop**: The **develop** branch tracks all development that has been pushed to the shared repository.
This is the default branch for developers to pull code from. 
Important commits on the **develop** branch are tagged in the form "v*x*.*y*.*z*-alpha-*n*", where "v*x*.*y*.*z*"
comes from the last release merged into the **develop** branch.
4. **release**: A branch named **release-*x*.*y*** created from the **develop** branch 
once it includes the features destined for the next release (i.e. *x*.*y*.0). 
The commits on the **release** branches are for bug fixes and are tagged "v*x*.*y*.0-beta-*n*". 
Once the **release** branch is fully tested, it is released by merging it into **main**
(and also back into **develop**). After that, the **release** branch can be deleted.
5. **hotfix**: A branch named **hotfix-**\<description\> can be created from a **support** branch 
to fix a bug that cannot wait for the next release. The **hotfix** branch should be created from the
earliest **support** branch to which it applies. It can then be merged into later **support** branches, 
to the **release** branch, and to the **develop** branch if necessary.
6. "feature" branches are created from the **develop** branch in order to implement new features for future release.
Feature branches can have any name that does not conflict with one of the standard names.
They usually live in a developer's workspace, although they can be shared by several developers.
Features branches are merged into develop (usually via a pull request) before being added to a **release** branch.
7. **pull-**\<feature\> branches are created to manage requests to pull features into the **develop** branch.

