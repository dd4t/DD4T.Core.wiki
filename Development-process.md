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

