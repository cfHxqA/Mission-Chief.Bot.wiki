A **mission asset** is **<u>important</u>** so that it can also be started. Because a mission that the bot does not know, he can not start. <u>But the correctness of the information in this is also crucial!</u>

The variables in the file must be specified because they are relevant for the assignment and the alarm. So that the meaning of the variables is also clear. I will now explain variable-by-variable to understand the meaning.


```csharp
// The mission ID declares the mission itself. Each mission has a unique ID so that the 
// mission can also be clearly assigned.
Mission.Id = 0;

// The title is 'Required', BUT relevant for the UI application, for the purpose of presentation. 
// It has no further influence on the behavior.
Mission.Title = "Bin fire";

// The description is 'Optional', BUT relevant for the UI application, for the purpose of presentation. 
// It has no further influence on the behavior.
Mission.Description = "";

// The Credits is 'Optional', BUT relevant for the UI application, for the purpose of presentation. 
// It has no further influence on the behavior.
Mission.Credits = 110;

// Every mission needs vehicles. With the first function you can define entire "vehicle groups" with 
// the minimum and maximum number of vehicles that must and can be sent.
// With the lower function you can place individual vehicles without any vehicle group!
Mission.SetVehicleMissing(new int[] { 0 }, 1, 2);
// OR
Mission.SetVehicleMissing(0, 1, 2);
```
### DO NOT FORGET!
The **mission asset** file must be created in the respective server folder. Otherwise the necessary file is not found and the post-alarm does <u>NOT</u> work properly!