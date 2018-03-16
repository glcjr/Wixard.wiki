![](Images\sourcefiles.png)
With this you get a list of the files that will be included and installed in your setup. You can a new one by clicking the Add to the right of the list which opens a OpenFile Browser. 

You can add multiple files at a time with a few restrictions. Don't do that to add any of the following, Main Executable, License or Readme. It messes up the script to do that because there's no way for it to tell which one is the correct one of those.

**Install Dir:** This should remain APPROOT for the main executable and any files that will installed in the same directory. If you want to create a subdirectory under the install directory, it should be added as APPROOT\the_subdirectory_to_create. If you modify the variable for APPROOT, it will not create a workable script. Or you might get lucky

**Create Menu Shortcut:** Checking this will add a link in the start menu for the file.

**Create Desktop Shortcut:** Checking this will add a link on the desktop for the file

**Is Main Executable:** It is required to mark the main executable here. You can mark it later by clicking in the list and then checking this. 

**Is License:** It is required to mark the license here. It can be marked with a file already included by clicking it and updating it.

**Is Readme:** If you include a readme, you should check here so that the setup knows.

**Feature:** This allows you to dictate when the file should be included. If you've added features.