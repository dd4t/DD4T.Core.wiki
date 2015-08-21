# Installing the DD4T templates

## Downloading and running the installer
* Download the zip package from [here](https://github.com/dd4t/DD4T.TridionTemplates/releases) and unpack it.
* Run the install-templates.bat and follow the steps. 

It couldn't be easier!

## Creating your first Page Template
_**TODO**_

## Creating your first Component Template
_**TODO**_

# Creating a DD4T Web Application with MVC
* Open Visual Studio
* Create a new ASP.NET Web Application
  * Select Empty as a template
  * Under "Add folders and core references for:" select MVC
  * Uncheck "Host in the cloud" (Unless you want to create an Azure hosted application)
  * If you want Unit Tests, select the option
  * Click OK
* Now your project is created, go to Tools > NuGet Package Manager > Manage NuGet Packages for Solution
  * _If you forgot to (or on purpose) didn't check the MVC files, the following library will install it for you._
  * If you want an alpha or beta release select "Include prerelease".
  * Search for **DD4T.MVC5** and install it (By default your MVC version is the latest stable version, that is MVC 5 currently)
  * This will automatically install the DD4T.Core and the DD4T.Model. 
  * Choose a Dependency Injection provider my either searching and installing one of the following packages:
    * DD4T.DI.Autofac
    * DD4T.DI.Ninject
    * DD4T.DI.Unity
  * Depending on your SDL Tridion version or running the Rest service also search for and install one of the following packages:
    * DD4T.Providers.SDLTridion2011sp1
    * DD4T.Providers.SDLTridion2013
    * DD4T.Providers.SDLTridion2013sp1
    * DD4T.Providers.Rest
  * These are the DD4T dependencies you need.
  * Now first you have to finish the Dependency Injection configuration
    * _**TODO Sia?**_
  * If you have installed the Rest Service Provider do the following:
    * _**TODO Sia?**_
  * If you have installed one of the SDL Tridion Providers do the following:
    * Grab your SDL Tridion Content Delivery DLL's and put them in the bin folder.
    * Grab your SDL Tridion Content Delivery jar files and put them in the bin\lib folder
    * Grab your SDL Tridion Content Delivery Configuration files (cd_storage.conf etc..) and put them in the bin\config folder
    > This could be done differently and provides a way to keep the bin folder clean. There is a way described on my blog [here](http://thois.org/dd4t-ci-creating-deployment-packages/).

Run the application, you're good to go!