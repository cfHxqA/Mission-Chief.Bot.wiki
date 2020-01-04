### Distance
The distance always refers to the distance from the vehicle to the hospital or prison itself. If the vehicle is outside the distance, the patient/prisoner get be dismissed. The distance is always given in kilometers.
```
"mission" : {
...
  "radio_station" : {
    "distance": 400,
  }
...
}
```

### Enable/Disable
Deactivating the radio station also only applies to them.
```
"mission" : {
...
  "radio_station" : {
    "enabled": true,
  }
...
}
```

### Interval
The interval defines the length of time when the bot responds to a radio station request. The minimum / maximum value is between 1-1800 seconds seconds.
```
"mission" : {
...
  "radio_station" : {
    "interval": 1
  }
...
}
```