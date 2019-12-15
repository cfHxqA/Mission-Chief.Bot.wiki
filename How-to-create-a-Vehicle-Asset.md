A vehicle asset is **<u>important</u>**, if a vehicle needs to be alerted because there are too few on location! The **vehicle asset** defines the vehicle that is recognized as missing and alerts it accordingly.

The variables in the file must be specified because they are relevant for the assignment and the alarm. So that the meaning of the variables is also clear. I will now explain variable-by-variable to understand the meaning.


```csharp
// The vehicle ID declares the type of vehicle to be sent. The ID exists once for each vehicle type, 
// based on which this can always be clearly assigned!
Vehicle.Id = 0;

// The category is 'Optional', BUT relevant for the UI application, for the purpose of presentation. 
// It has no further influence on the behavior.
Vehicle.Category = "Firetrucks";

// The title should be given as 'Optional', BUT relevant for the UI application, for the purpose of 
// presentation. It has no further influence on the behavior.
Vehicle.Title = "Type 1 fire engine";

// The regular expressions are mandatory! Without specifying the terms, a vehicle cannot be assigned 
// correctly and/or the wrong one is alerted!
Vehicle.PatternAdd(new string[] { "Firetrucks", "Firetruck", "Type 1 fire engine" });
```
### DO NOT FORGET!
The **vehicle asset** file must be created in the respective server folder. Otherwise the necessary file is not found and the post-alarm does <u>NOT</u> work properly!