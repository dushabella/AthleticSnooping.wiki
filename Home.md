# Project features:
Developed with Androit Studio
JDK version:
SDK version: (for CBSP) Android 9.0 (Pie)

# Running the project on Android Studio:

**0) Import project from version control**

**1) If there's no "run" option after importing the project, try:**

	Click Run on the menu and then Edit Configurations… then click on Android Application on the left and click the + button. Choose Android Application from the pop-up menu. Then pick the module (it's normally app or something like that). Then click apply and ok.

	If you have more errors after that, try to re-import the project in Android Studio

**2) Sync project with Gradle files:**

	File > Sync Project with Gradle Files

	If you don't see this option, look for the "Sync Project with Gradle Files" to check if this option is enabled:
		 File > Settings > Appearance & Behaviour > Menus and Toolbars > Main Toolbar > Android.MainToolBarActionGroup 
	
	If it is but you still don't see it, check if all required android frameworks are installed or updated. 
	There should be a note somewhere on the workbench telling you with a link to download/install/activate (whatever) it. 
	Then restart and everything should be fine.



	If something is still not working, Build -> Rebuild Project may be required or delete it and import from github again.