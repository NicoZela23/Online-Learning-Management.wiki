Git flow involves isolating work into different types of Git branches
The idea behind Gitflow is to provide an organized structure for working on different features, versions, and bug fixes within a project.

***


## Git Flow Workflow

**Main** → Primary: This branch contains the production-ready code that can be released. It can be tagged at various commits to indicate different versions or releases of the code. _It should only contain stable versions of the software that have been released or are ready to be released._
(Also called `master` in some projects)

***

**Develop** → Development: This branch contains pre-production code with newly developed features that are being tested. _It is where all new features are integrated. Generally considered the "live" development branch._

***

**Support** → Support:

**Feature** → Feature/Function: Used when adding new features to your code. _Develop new features or functions for the project._

**example**

`feature/new-feature` -> from `develop` -> merge into `develop`

***

**Release** → Release: Used when preparing new production releases. The work done in release branches involves final touches and minor bug fixes specific to the new code release. _Make final adjustments, tests, and minor corrections before the official release._

**example**

`release/x.y.z` -> from `develop` -> merge into `master` and `develop`

***
**Hotfix** → Hotfix: Used to quickly address necessary changes in your main branch. The base of the hotfix branch should be your main branch, and it should be merged back into both the main and development branches. _Created from the `master` branch when a critical error needs to be fixed in production._

**example**

`hotfix/x.y.z+1` -> from `master` -> merge into `master` and `develop`

***
Other conventional branch prefixes:
* **bugfix** → Bug Fix:

**example**

`bugfix/header-styling`

* **docs** → Documentation: Used for writing, updating, or correcting documentation:

**example**

`docs/api-endpoints`

**Examples:**

1. `feature/T-456-user-authentication`

2. `bugfix/T-789-fix-header-styling`

3. `hotfix/T-321-security-patch`

4. `release/v2.0.1`

5. `docs/T-654-update-readme`