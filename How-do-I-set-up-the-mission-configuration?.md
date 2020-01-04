### How to set up the distance?
The distance always refers to the distance from the vehicle to the mission itself. If the vehicle is outside the distance, no vehicle will be sent there. The distance is always given in kilometers.
```
"mission" : {
...
  "distance": 50,
...
},
```

### How to de-/activate?
Deactivating the missions also only applies to them. The missions are independent of the alliance missions!
```
"mission" : {
...
  "enabled": true,
...
},
```

### How to de-/activate pending/complete reaction?
The setting of the values influences the behavior of the bot, when a mission is reacted to! In the event that the first value is set to **true**, a mission is only started after a mission has ended. If the last value is set to **true**, the next mission will be started if the status is **on arrival**.
```
"mission" : {
...
  "enabled_complete": true,
  "enabled_pending": true,
...
},
```

### How to change the interval of mission reaction?
The interval defines the length of time when the bot responds to a mission. The minimum / maximum value is between `1-1800 seconds` seconds.
```
"mission" : {
...
  "interval": 1,
...
},
```

### How to change the interval (revocation) of mission reaction?
The interval defines the period of time when the mission is revoked again. The minimum / maximum value is between `60-600 seconds` seconds.
```
"mission" : {
...
  "interval_revocation": 60,
...
},
```

### How to change the speed step?
The speed defines the generation of the missions. This is always given in seconds. The following speeds are possible: `600, 300, 180, 60, 30, 20, 0`. The value `0` corresponds to pause!
```
"mission" : {
...
  "speed_step": 180,
...
},
```