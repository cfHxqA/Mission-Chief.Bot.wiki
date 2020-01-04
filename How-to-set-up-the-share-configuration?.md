### Enable-/Disable, Missing vehicle
„Sharing“ a mission is only possible if you are in an alliance.

Setting the first value to **true** allows the missions to ALWAYS be shared. By setting the last value to **true**, the mission is only shared when vehicles are missing!
```
"mission" : {
...
  "share" : {
    "enabled": false,
    "enabled_vehicle_missing": false
  },
...
},
```