These set of guidelines are set to make sure that the git process is followed for long-term codebase maintainability. The sections discussed are,

1. Git flow
2. Branch name convention
3. Commit convention
4. Releasing and tagging

# Git Flow

We use an adapted version Git flow to meet our needs in the development process. Git flow in it’s core is meant for large scale codebases with many integrated teams. So the boiler down variant is as follows,

* The project codebase will have 2 active branchesmaster / main
Branch that will contain the code that is released to the client’s purview. This can be staging or production servers

dev / develop
Branch that collects on-going development efforts. This will generally be deployed to our internal staging servers

Branches will fall under one of the below categories,

Feature

Work in progress

Bugfix

Hotfix
Check Branch naming conventions for more information

You should not directly merge code into dev. Always create a PR from the feature branch to dev and the TL will review

All bugfix, hotfix, and wip branches should be closed (deleted in origin) after merging

Project owner can create PR to merge dev to master. Each such PR would corresponds to a minor or major release

When the master is ready, a release tag need to be attached to signify the release version