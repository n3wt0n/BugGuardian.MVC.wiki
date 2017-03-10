# Parameters Configuration
To assign the settings using the configuration file, just edit the Web.config.

Add this line in the _configSections_ section:
```Xml
<configSections>
    [...]
    <section name="BugGuardianConfiguration" type="DBTek.BugGuardian.WebForms.Config.BugGuardianConfiguration, DBTek.BugGuardian.WebForms" restartOnExternalChanges="false" requirePermission="false" />
    [...]
</configSections>
```

Then, add this block anywhere in the config file:
```Xml
<BugGuardianConfiguration>
    <BugGuardianSettings>
        <add key="Url" value="https://XXXXX.visualstudio.com" />
        <add key="Username" value="USER_NAME" />
        <add key="Password" value="PASSWORD" />
        <!-- Optional: team collection name -->
        <add key="CollectionName" value="DefaultCollection" />
        <add key="ProjectName" value="PROJECT_NAME" />
        <!-- Optional -->
        <add key="AvoidMultipleReport" value="true" />
        <add key="AssignToCurrentIteration" value="true" />
    </BugGuardianSettings>
</BugGuardianConfiguration>
```
  
###Parameters###
These are the parameters format and meaning.

*Url*: url for the Visual Studio Team Services account (https://yourname.visualstudio.com) or for your on-premises Team Foundation Server host (http(s)://yourhostname:port/tfs, default port is 8080)

*Username*: to use with VSTS, you need to enable the Alternate Credentials and put here the username, for TFS just use a "normal" username. In both cases, the user must have the permission to create work items on the project you want to interact with

*Password*: the password for the user you want to use

*CollectionName*: optional value. Is the name of the Team Project Collection which contains the Team Project you want to have the bugs created in. Default value is "DefaultCollection"

*ProjectName*: the name of the Team Project in which you want to create the bugs

*AvoidMultipleReport*: optional. When set to true, if the same exception is thrown multiple times it will be reported only once to VSTS/TFS and a counter will increased (in the Bug title and in its history). When set to false, if the same exception is thrown more than once it will be reported every time as a new bug. Default value is true.
  
*AssignToCurrentIteration*: optional. When set to true, when a new WorkItem is created it is assigned to the Current Iteration / Sprint. When set to false, no Iteration / Sprint will be assigned to the Work Item, so it will be visible only with queries. Default value is true.