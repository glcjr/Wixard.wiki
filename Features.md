On this screen you enter the different features that you want to use in your setup

![](Images/features.png)

**Variable Name** - This is the name that is going to be used to declare the feature in the script. So in Wixshar you declare a feature with this syntax

```csharp
var docs = new Feature("MyApp Documentation");
```
This refers to the docs name in the script.

**Name** - This is the name that is going to be used to identify this feature. In the above case that would be MyApp Documentation.

**Description** - An optional field that gives even more information to the user

**Configurable Dir** - THis indicates whether or not to let the user change the install location for this feature set.

**Is Enabled** - Whether or not the feature is enabled. If its not, then it will not be used.

**Allow Changes** - Wether to allow the user to change the information in this feature.

* Note that I do not use features and I added this based on the WixSharp documention. So a good potential place for bugs to invade by my misunderstanding something.