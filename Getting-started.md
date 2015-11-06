# Installing the DD4T templates

## Downloading and running the installer
* Download the zip package from [here](https://github.com/dd4t/DD4T.TridionTemplates/releases) and unpack it.
* Run the install-templates.bat and follow the steps. 

It couldn't be easier!

## Creating your first Page Template
Open the SDL Tridion Template Builder (if you don't have it installed, start Internet Explorer and browse to any Tridion CME, then click on the Tools ribbon and download the template builder from there).

Create a page template, give it any name you like, and add the 'Generate dynamic page' DD4T template building block to it. Save and close the template.

## Creating your first Component Template
Create a component template, give it any name you like, and add the 'Generate dynamic component presentation' DD4T template building block to it. Save and close the template.
Open the component template again, but this time from the CME. Link it to one ore more schemas.

You are now ready to publish pages.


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
  * If you have installed one of the SDL Tridion Providers do the following:
    * Grab your SDL Tridion Content Delivery DLL's and put them in the bin folder.
    * Grab your SDL Tridion Content Delivery jar files and put them in the bin\lib folder
    * Grab your SDL Tridion Content Delivery Configuration files (cd_storage.conf etc..) and put them in the bin\config folder
    > This could be done differently and provides a way to keep the bin folder clean. There is a way described on my blog [here](http://thois.org/dd4t-ci-creating-deployment-packages/).

## Wire up your application
The last thing to do is to configure dependency injection for your application. This is done in the Global.asax.cs (which should be in the root folder of your web application).

Add the following code to this class:


    public class MvcApplication : HttpApplication
    {
        private ILifetimeScope DD4T_Start()
        {
            var builder = new ContainerBuilder();
            builder.UseDD4T();

            // register MVC controllers
            builder.RegisterControllers(Assembly.GetExecutingAssembly());
            return builder.Build();
        }

        protected void Application_Start()
        {
            try
            {
                var diContainer = DD4T_Start();
                // set MVC dependency resolver
                DependencyResolver.SetResolver(new AutofacDependencyResolver(diContainer));
                XmlConfigurator.Configure();
            }
            catch (Exception e)
            {
                //LoggerService.Error("caught exception '{0}' while executing PageController.PageModel\r\n{1}", e.Message, e.StackTrace);
                throw e;
            }
        }



Run the application, you're good to go!