Once you have decided to contribute to the DD4T code, please read this carefully.

# Development Workflow
We are using Gitflow. To learn about this workflow, please read up [here](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).

## Feature Process
* We are developing from the develop branch. 
* Releasing is done from master (Currently [Thijs Borst](https://github.com/ThijsBorst) is responsible for the Releases)
* If you are working on a new feature, please use feature branches created from the develop branch. If you are done, create a pull request to the develop branch (Note that the default is the master branch). 
* If you have forked the code, please send your Pull Requests for new features to our develop branch, they will not be accepted otherwise (Note that the default is the master branch). 
* AppVeyor will automatically build all pull requests. DD4T.TridionTemplates and the DD4T SDL Tridion Providers are exceptions, because we need a private nuget for them. The private repo supplies the SDL Tridion NuGet Packages and appvveyor will not share passwords on pull requests for obvious reasons. Builds will always fail when building pull requests for these repo's.
* After the build is succesful a(nother) team member will then review your pull request and merge it into the develop branch.
* Once the code is merged, AppVeyor will build the develop branch and upload an alpha package to NuGet when successful.

## Bugfix Process
* The master branch is our release branch.
* If you need to fix a bug in the current release, create a branch from the master. Naming should be done by issue number and title so we can find the corresponding issue. 
* The bugfix branch should then be submitted using a pull request from the bugfix branch to the master branch.
* If you submit from a fork, create a pull request with the issue number and title.
* AppVeyor will build the pull request.
* After a successful build a(nother) team member will check the code and accept or close the pull request and delete the branch.
* After AppVeyor is done building a new alpha package will be available at nuget.org.

## Releasing is done when...
* ...the team decides it has enough features and/or the bugfixes committed are significant / important enough to release.
* ...is done when AppVeyor has build the develop branch successfully.
* ...is done by a dedicated release superhero (Quirijn's words, not mine ;-)).

## Minor/ Major Release process
Contains features and possibly bugfixes
* Merge master onto develop to get the latest bugfixes.
* Wait for AppVeyor to be done building.
* Merge develop onto master to get the latest features in there.
* Wait for AppVeyor to be done building.
* Go to the releases tab and click Draft a new Release.
* Assign a Tag Version (Depending on Major, Minor, see http://semver.org/, the Patch version will be 0, e.g 2.0.3 --> 2.1.0)
* Select the master branch
* Use the Git repo name for the release title followed by the version (e.g. DD4T.TridionTemplates-2.1.0)
* Describe which issues are fixed and features are added or removed in the text field use - + and *.
* Select Prerelease when necessary.
* Click Publish Release.
* Wait for AppVeyor to complete, it will add the binaries automatically and upload to NuGet.

## Patch Release process
Will contain bugfixes only
* Wait for a successfull build on master (if necessary).
* Go to the releases tab and click Draft a new Release.
* Assign a Tag Version with updating the last number only (e.g. 2.0.3 --> 2.0.4)
* Select the master branch
* Use the Git repo name for the release title followed by the version (e.g. DD4T.TridionTemplates-2.0.3)
* Describe which issues are fixed and features are added or removed in the text field use - + and *.
* Select Prerelease when necessary.
* Click Publish Release.
* Wait for AppVeyor to complete, it will add the binaries automatically and upload to NuGet.