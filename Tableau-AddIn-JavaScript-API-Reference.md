> <div class="alert alert-info">
>     <b>Important:</b> More coming soon! This section is under construction and might not reflect all the available functionality of the ProjectFrelard library. See the most recent version of the library for more information: <code>tableau-addin-0.0.1.js</code>
>     
> </div> 
  
###  tableau.addIn  

`tableau.addIn.initializeAsync()`  

### tableau.addIn.DashboardContent  

`tableau.addIn.DashboardContent.getDashboard()`  

### tableau.addIn.Settings  

`tableau.addIn.settings.erase(key)`  
`tableau.addIn.settings.get(key)`  
`tableau.addIn.settings.getAll()`  
`tableau.addIn.settings.isModified()`  
`tableau.addIn.settings.saveAsync()`   
`tableau.addIn.settings.set(key, value)`  


### tableau.addIn.Environment  

`tableau.addIn.environment.getApiVersion()`  
`tableau.addIn.environment.getContext()`  
`tableau.addIn.environment.getLanguage()`  
`tableau.addIn.environment.getLocale()`  
`tableau.addIn.environment.getMode()`  
`tableau.addIn.environment.getOperatingSystem()`  
`tableau.addIn.environment.getTableauVersion()`  


### tableausoftware.Dashboard

`dashboard.getObjects()`  
`dashboard.getWorksheets()`




### tableausoftware.Sheet

`sheet.changeParameterValueAsync(name, value)`  
`sheet.getEventListenerManager()`  
`sheet.getName()`  
`sheet.getParametersAsync()`  
`sheet.getSheetType()`    
`sheet.getSize()`   



### tableausoftware.Worksheet 

`worksheet.getParentDashboard()`  
`worksheet.getSummaryDataAsync(options)`  
`worksheet.getUnderlyingDataAsync(options)`  