## Releasing is done when...
* ...the team decides it has enough features and/or the bugfixes committed are significant / important enough to release.
* ...is done when AppVeyor has build the develop branch successfully.
* ...is done by a dedicated release superhero (Quirijn's words, not mine ;-)).

## Minor/ Major Release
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

## Patch Release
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