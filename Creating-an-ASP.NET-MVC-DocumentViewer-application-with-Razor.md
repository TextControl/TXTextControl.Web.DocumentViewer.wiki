This tutorial shows how to integrate TextControl.Web.DocumentViewer into an MVC application with Razor.

### Create your application

* Make sure that you installed at least a trial version of TX Text Control .NET Server for ASP.NET on your development machine:

[Download TX Text Control .NET Server for ASP.NET trial version](http://www.textcontrol.com.dev/en_US/downloads/trials/index/default/dotnetserver/)

* Open Visual Studio and create a new ASP.NET Web Application. Make sure to select .NET Framework 4.5 as the .NET Framework project version.

![](http://s2.www.textcontrol.com/img/getting-started/2400/mvc_viewer_1.png)

* In the next dialog New ASP.NET Project, select Empty as your project template. Check the checkbox MVC to add the folders and core references. Close the dialog with OK.

![](http://s2.www.textcontrol.com/img/getting-started/2400/mvc_viewer_2.png)

* Click Manage NuGet Packages... from the Project main menu. Select nuget.org from the Online package source panel. In the upper right corner, search for TXTextControl.Web.DocumentViewer. Find the latest version and click on Install.

![](http://s2.www.textcontrol.com/img/getting-started/2400/mvc_viewer_3.png)

Make sure to update the Microsoft ASP.NET MVC packages, if they are available in the Updates panel. Close the dialog with Close.

* Click Add Reference... from the Project main menu. In the opened Reference Manager, click on Browse... and find the TX Text Control Assembly folder that is located in the installation directory of TX Text Control .NET Server for ASP.NET:

C:\Program Files\Text Control GmbH\TX Text Control 24.0.NET Server for ASP.NET\Assembly\

Select the 3 files TXDocumentServer.dll, TXTextControl.dll and TXTextControl.Server.dll and confirm with Add.

![](http://s2.www.textcontrol.com/img/getting-started/2400/mvc_viewer_4.png)

* In the Solution Explorer, select the project and choose Add New Item... from the Project main menu. Select General -> Text File as the template, name it licenses.licx and confirm with Add.

![](http://s2.www.textcontrol.com/img/getting-started/2400/mvc_viewer_5.png)

Paste the following string into the newly created file:

_TXTextControl.ServerTextControl, TXTextControl.Server, Culture=neutral, PublicKeyToken=6b83fe9a75cfb638_

* In the Solution Explorer, select App_Data and click Add Existing Item... from the Project main menu.

Browse to the following TX Text Control installation folder:

C:\Program Files\Text Control GmbH\TX Text Control 24.0.NET Server for ASP.NET\Samples\Demo\

Select the file demo.rtf and confirm with Add.

![](http://s2.www.textcontrol.com/img/getting-started/2400/mvc_viewer_6.png)

* In the Solution Explorer, select the Controllers folder and choose Add New Item... from the Project main menu. In the opened dialog Add New Item, select MVC 5 Controller - Empty and confirm with Add. Set the name to HomeController and insert it by clicking the Add button.

![](http://s2.www.textcontrol.com/img/getting-started/2400/mvc_viewer_7.png)

* In the Solution Explorer, select the newly created folder Home and choose Add New Item... from the Project main menu. Select MVC 5 View Page (Razor), name it Index and confirm with Add.

![](http://s2.www.textcontrol.com/img/getting-started/2400/mvc_viewer_8.png)

* Open the Index.cshtml view from the Views -> Home folder. Add the following Razor code to the top of the view:

<script src="https://gist.github.com/bjoerntx/94c40afe907b6042d44e0ace258d4277.js"></script>

* Add the following HtmlHelper code to the end of the view page:

`@Html.TXTextControl().DocumentViewer(settings =>
{
    settings.DocumentPath = Server.MapPath("~/App_Data/Demo.rtf");
    settings.Dock = DocumentViewerSettings.DockStyle.Window;
    settings.IsSelectionActivated = true;
    settings.ShowThumbnailPane = true;
}).Render()`

The complete Index.cshtml should now look like this:

`@using TXTextControl.Web.MVC.DocumentViewer

@{
    ViewBag.Title = "Index";
}

&lt;h2&gt;Index&lt;/h2&gt;

@Html.TXTextControl().DocumentViewer(settings =>
{
    settings.DocumentPath = Server.MapPath("~/App_Data/Demo.rtf");
    settings.Dock = DocumentViewerSettings.DockStyle.Window;
    settings.IsSelectionActivated = true;
    settings.ShowThumbnailPane = true;
}).Render()`

* Compile and start the application.