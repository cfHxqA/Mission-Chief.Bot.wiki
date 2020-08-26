#### Distanz der Gefängniszellen-/Krankenhäuser
Mit der Variable `speech.distance` kannst Du den Umkreis/Distanz festlegen, in dem Gefangene/Patienten transportiert werden. Sollten in dem Umkreis keine Gefängniszellen oder Krankenhausbetten zur Verfügung stehen, wird der Gefangene-/Patient entlassen!

In dem folgenden Beispiel wird eine Distanz von 50-KM festgelegt, bevor der Gefangene-/Patient entlassen wird!
```
...
    "speech" : {
      ...
      "distance" : 50,
      ...
    },
...
```

#### Kapazitäten für Krankenhausbetten-/Gefängniszellen
Mit der Variable `speech.capacity_patient` kannst Du festlegen, wie viele Betten in eigenen Krankenhäusern freigelassen werden müssen, bevor das nächstgelegene Krankenhaus gewählt oder der Patient entlassen wird!

Mit der Variable `speech.capacity_prisoner` kannst Du festlegen, wie viele Gefängniszellen in eigenen Polizeistationen freigelassen werden müssen, bevor die nächstgelegene Polizeistation gewählt oder der Gefangene entlassen wird!

Mit der Variable `speech.capacity_alliance_patient` kannst Du festlegen, wie viele Betten in Verbands-Krankenhäusern freigelassen werden müssen, bevor das nächstgelegene Krankenhaus gewählt oder der Patient entlassen wird!

Mit der Variable `speech.capacity_alliance_prisoner` kannst Du festlegen, wie viele Gefängniszellen in Verbands-Polizeistationen freigelassen werden müssen, bevor die nächstgelegene Polizeistation gewählt oder der Gefangene entlassen wird!



In dem folgenden Beispiel wird festgelegt, das eigene Krankenhäuser-/Gefängniszellen vollständig transportiert werden und beim Verband jeweils 5-Gefängniszellen und Krankenhausbetten freigelassen werden!
```
...
    "speech" : {
      ...
      "capacity_patient" : 0,
      "capacity_prisoner" : 0,
      "capacity_alliance_patient" : 5,
      "capacity_alliance_prisoner" : 5,
      ...
    },
...
```

#### Bearbeitungszeit/Reaktionsgeschwindigkeit
Mit der Variablen `speech.interval` kannst Du die Bearbeitszeit/Reaktionsgeschwindigkeit für Sprechwünsche festlegen. Je höher der Wert ist, desto langsamer wird ein Sprechwunsch bearbeitet. Der Mindestwert bei beträgt 1-Sekunde und maximal bis 3600-Sekunden (1-Stunde).
```
...
    "speech" : {
      ...
      "interval" : 1,
      ...
    },
...
```

#### Eigene-/Verbandsgefängniszellen-Krankenäuser
Mit den Variablen `speech.is_enabled` und `speech.is_alliance_enabled` kannst Du jeweils festlegen, ob Eigene Gefängniszellen-/Krankenhäuser transportiert werden sollen oder nicht. Das gleiche gilt entsprechend für den Verband. Mit dem Wert `true`, wird die jeweilige Funktion aktiviert, oder entsprechend mit `false` deaktiviert.

In dem folgenden Beispiel werden Eigene Gefängniszellen-/Krankenhäuser aktiviert, aber die aus dem Verband vollständig ignoriert!
```
...
      "alliance" : {
        ...
      "is_alliance_enabled" : true,
      "is_enabled" : true
        ...
      },
...
```

#### Verbandsabgaben
Mit der Variablen `speech.is_alliance_enabled_limit` kannst Du ein Grenze festlegen, bis zu welchem Abgabewert ein Gefangener-/Patient zu einer Polizeistation bzw. in ein Krankenhaus geliefert wird. Mit dem Wert `0` wird es ignoriert, der Wert kann bis zu maximal `50` festgelegt werden, welcher dann auch 50% im Spiel entspricht.

In dem folgenden Beispiel werden Verbands-Gefängniszellen-/Krankenhäuser bis zu 20% nur transportiert!
```
...
      "alliance" : {
        ...
      "is_alliance_enabled_limit" : 20,
        ...
      },
...
```