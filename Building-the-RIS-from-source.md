This post explains how to build the RIS from source and how to set up a local development server, assuming you have already cloned the repository to your local drive.

## Building the RIS:

- Ensure you have Microsoft Visual Studio 2010 installed with the Microsoft Visual C# 2010 compiler.  Note that Visual Studio 2010 is no longer supported but it can be [downloaded via cnet](https://download.cnet.com/Microsoft-Visual-Studio-2010-Ultimate/3001-2383_4-75450998.html).  Newer versions of Visual Studio were briefly tested but were found to be missing some required components.

- Install the Ruby runtime, [version 1.8.7](https://dl.bintray.com/oneclick/rubyinstaller/rubyinstaller-1.8.7-p302.exe).  Some of the source code is generated at build-time using a Ruby-based code generator.  Ruby for windows is currently found here: http://rubyinstaller.org/.  Recent versions of Ruby i.e. 2.6.4 have been tested and are unable to complete the build process.

- cd to /Ris

- Open a VS 2010 Command Prompt in the Ris folder and run:

`msbuild ris.proj`

This will build both the server and the client.


## Setting up the server:

- A database server is required.  Only SQL Server 2005-2008 have been tested.  Other DB servers may or may not work.  You can download a copy of [Microsoft SQL Server 2008 Express edition](https://www.microsoft.com/en-us/download/details.aspx?id=30438)

- Create a new database in SQL Server using Enterprise Manager or an equivalent tool. However given that the 2008 version of SQL Server is the latest tested SQL database and that it is no longer in support, compatible tools can be difficult to find.  You can create a simple C# project to create the database without using a separate tool, see [this github gist](https://gist.github.com/doc-E-brown/0c4a7ca89905bd06f24a5c895829624a) for an example.

- Modify the file /Healthcare/Hibernate/App.config file.  Set the "connection_string" and the "default_schema" properties appropriately.  Your connection string may look similar to the following:

`<property name="connection.connection_string">Data Source=YOUR_COMPUTER_NAME\SQLEXPRESS;Initial Catalog=ris;Integrated Security = true</property>`

where you need to add the details for `YOUR_COMPUTER_NAME`.

If you have used the database name *ris* when creating the database you will not need to modify the "default_schema" value.  Modifying any other properties is not recommended.

Rebuild the solution to ensure that these changes are copied to the main configuration file.  **Note any changes to the App.config file will require a rebuild for them to take affect.**

- cd to /Ris/Server/Executable/bin/Debug and run the following command:
    `ClearCanvas.Ris.Server.Executable DdlWriterApplication /out:db.sql`

This will generate a database creation script and save it in the file db.sql.

- You will now need to run the *db.sql* file through the sql server to populate the database with the correct schema.  Again this can be done using Enterprise Manager or [via a C# program](https://gist.github.com/doc-E-brown/6b4cf3cb952f32eb0e1cb5a138652b07).  At this stage the database is empty.

- From the same directory (/Ris/Server/Executable/bin/Debug) run the following 2 commands in succession:

    `ClearCanvas.Ris.Server.Executable Authentication.Setup.SetupApplication`

    `ClearCanvas.Ris.Server.Executable Common.Setup.SetupApplication`

## Running the server:

- Ensure you have the [Microsoft Windows SDK for Windows 7 and .NET Framework 4](https://www.microsoft.com/en-us/download/confirmation.aspx?id=8279) this package contains makecert.exe and certmgr.exe, without these programs the following step will fail.

- The server and client will only communicate over a secure channel, which means that even during development an X509 certificate is required.  Run the command with Administrator privileges:

`/Ris/Server/cert-setup.bat`

This will generate a test certificate for the name "localhost" and install it on the machine such that is it accessible to the server and the client.  (Note: this will fail if you do not have makecert.exe and certmgr.exe installed)

- At this point you are ready to run the RIS application server.  In production this would typically run as a service, but for development it is generally easier to run it via the console.  From the bin/Debug directory again, run
    
    `ClearCanvas.Ris.Server.Executable Server.Application`

By default the server listens on localhost:8000.

## Connecting to the server:

- Launch the client from /Desktop/Executable/bin/Debug by double-clicking on ClearCanvas.Desktop.Executable.  A login prompt should appear after the splash screen.

- Login as 'sa', password is 'clearcanvas'.  You will be prompted to change this password immediately.

[Note: menu and toolbar items will appear out of order because they have not yet been configured... ClearCanvas should provide a default menu/toolbar configuration file...]

## Further setup:

- From the client, go to Admin/Authority Groups.  Click on the "Import" toolbar button.  This is a one-time manual installation step that is required to fully initialize the permissions system.

- Edit the "Administrators" group.  Ensure that all available permissions are assigned to the Administrators group (unless for some reason you don't want this to be the case).

- Go to Admin/Users and create a new user account.  The 'sa' account is primarily intended as a bootstrap account.  It is recommended that all users have their own personal account.  Press the "Add" toolbar button on the Users page. Choose a User ID, etc., and add yourself to the Administrators group.  It is recommended that you associate a Staff person with the user account, since only accounts with an associated Staff can access the workflow portion of the application. To do this, go to Admin/Staff, create a new Staff entry, and associate your user account to this staff.

- Once you have created your user account/Staff record, exit the application and login again using your own user ID.  Notice that the home page automatically appears when you login as a user associated with a Staff.  This behaviour can be controlled under Tools/Options.

- The client contains many embedded web pages.  A web server must be configured to supply these pages.  Copy the contents of /Ris/web/ to your desired location, and use the IIS console to expose this as a website.

- Go to Tools/Utilities/Configure Settings.  This screen allows modification of settings that affect global application behaviour.  Click on the "Import" button in the top toolbar.  This is a one-time manual installation step that is required to fully initialize the configuration system.

-  In the upper portion of the same screen, locate the group named ClearCanvas.Ris.Client.WebResourcesSettings.  In the lower portion of the screen, select the BaseUrl setting.  Edit this setting to point to your website as defined in the previous step, and save your changes.

## Using the system:

- At this point, the system is essentially functional, but not useful as it contains no data.

- The Admin screens can be used to manually add data to the system.  Bulk import mechanisms exist but they are not documented.  


## Working with the code:

- There are two solution files, one for the server and one for the client:
    /Ris/Server/RisServer.sln
    /Ris/Client/RisClient.sln

- It is important to do the initial build using msbuild prior to opening RisServer.sln in VS, so that the generated source code files are created.