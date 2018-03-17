![](Images/fileassociations.png)

On this screen you enter the different File Associations that you want to associate with your application

With WixSharp you add these with this code
'''csharp
new FileAssociation("my", "application/my", "open", "\"%1\"")
'''

**Extension** - This is the extension that you're wanting to connect to your application. Its the most important thing on this page.

**ContentType** - This will auto update to application/your extension. You shouldn't need to change it.

**Command** - This is the command that will be used for the extension. It is already set

**Arguments** - This is set to Open. You can change it to something else.

* Note that I rarely use file associations. I added this based on the WixSharp documention so like Features a good potential place for bugs.
* Note 2: Note in the screenshot of version 0.0.0.3 the textboxes have been flipped for Command and Arguments. It has been fixed in my local copy for next version.