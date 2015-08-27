## Prerequisites
Before you can go open the solution and compile, you will need the following software packages installed:
* [Visual Studio Community 2015](https://www.visualstudio.com/)
* [ILmerge](https://www.microsoft.com/en-gb/download/details.aspx?id=17630) (Put the executable on your path, or check below and use chocolatey)
* [MSBuild Community Tasks](https://github.com/loresoft/msbuildtasks/releases)

Or you can use chocolatey to install everything in one go. Just paste the following lines in a batch file and run as an administrator:
'''
@powershell -NoProfile -ExecutionPolicy Bypass -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin
choco install visualstudio2015community -y
choco install ilmerge -y
choco install msbuild.communitytasks -y
'''

After installing it is as simple as opening the solutions and building the projects.

If you have multiple nuget packages to go through and test before pushing, you can install them locally by following the instructions below:
* Create a directory to store your NuGet packages (e.g. D:\NuGetRepo)
* Create an environment variable called NUGET_LOCALREPO
* In Visual Studion go to Tools > NuGet Package Manager > Package Manager Settings
* Select Package Sources in the left pane
* Click the Plus sign on the right top of the window
* Enter a name like: Local NuGet Repo
* Enter the path to your directory in the Source field.

With each local build in visual studio the nuget packages will be installed into the local repo. This way you can update your packages with your own builds.

> Remember to never push those versions to the develop or master branches. These versions can't be resolved by other systems. 