#Filter Configuration

**BugGuardian.MVC** provides two different ActionFilters to automatically intercept unhandled exception:

+ BugGuardianBugHandleErrorAttribute: it reports the unhandled exception as Bug to *VSTS*/*TFS*
+ BugGuardianTaskHandleErrorAttribute: it reports the unhandled exception as Task to *VSTS*/*TFS*

To use a filter, you need to add the following line of code to the **App_Start/FilterConfig.cs** class within the **RegisterGlobalFilters** method:

```CSharp
filters.Add(new BugGuardianBugHandleErrorAttribute());`
```  

Of course, if you want the unhandled exception to be reported like a Task work item instead of a Bug work item, just register the second filter:

```CSharp
filters.Add(new BugGuardianTaskHandleErrorAttribute());`
```
  
Remember to remove or comment out the default Asp.net MVC *HandleErrorAttribute*.
The final *RegisterGlobalFilters* should probably look like this:

```CSharp
public static void RegisterGlobalFilters(GlobalFilterCollection filters)
{            
    filters.Add(new BugGuardianBugHandleErrorAttribute());    
    //filters.Add(new BugGuardianTaskHandleErrorAttribute());
}
```  
  
>Visit also the [[Parameters Configuration]] page to know how to proper set-up the needed parameters in the Web.config file