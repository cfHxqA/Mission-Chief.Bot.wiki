#### Standardfahrzeuge festlegen, die zu einem Einsatz fahren
Mit den Variablen `alliance.default_vehicle` und `alliance.default_vehicle_amount` kannst Du jeweils die Fahrzeuge und die Fahrzeugmenge festlegen. Die zu einem Einsatz geschickt werden. Der Einsatz wird nach der erfolgreichen Alarmierung der Fahrzeuge und Menge ignoriert.

Es können zum gegenwärtigen Zeitpunkt ein oder mehrere Fahrzeuge festgelegt werden. <ins>Es gibt keinen ODER Operator, der festlegt, dass nur die einen ODER anderen Fahrzeuge zum Einsatz fahren!</ins>

In dem folgenden Beispiel wird zu einem Verbandseinsatz wird das Fahrzeug `LF 20` und `DLK 23` geschickt, beide jeweils 1x.
```
...
      "alliance" : {
        ...
        "default_vehicle" : [0, 2],
        "default_vehicle_amount" : 1,
        ...
      },
...
```

#### Distanz der zu alarmierenden Einsätze festlegen
Mit den Variablen `alliance.distance` kannst Du den Umkreis/Distanz festlegen, in dem benötigte Fahrzeuge alarmiert werden. Sollten keine Fahrzeuge in der Nähe sein bzw. in der angegebenen Distanz, werden auch keine alarmiert!

In dem folgenden Beispiel wird eine Distanz von 50-KM festgelegt und nur Fahrzeuge in dem Umkreis alarmiert!
```
...
      "alliance" : {
        ...
        "distance" : 50,
        ...
      },
...
```

#### Verbands-Großeinsatz/Verbands-Event
Mit den Variablen `alliance.is_created_enabled` und `alliance.is_created_events_enabled` kannst Du jeweils festlegen, ob Verbands-Großeinsätze und Verbands-Events bearbeitet werden sollen oder nicht. Mit dem Wert `true`, wird die jeweilige Funktion aktiviert, oder entsprechend mit `false` deaktiviert.

In dem folgenden Beispiel werden Verbands-Großeinsätze aktiviert, aber Verbands-Events ignoriert!
```
...
      "alliance" : {
        ...
        "is_created_enabled": false,
        "is_created_events_enabled": false,
        ...
      },
...
```

#### Verbandseinsätze/Geplante-Verbandseinsätze
Mit den Variablen `alliance.is_enabled` und `alliance.is_events_enabled` kannst Du jeweils festlegen, ob Verbandseinsätze und Geplante-Verbandseinsätze bearbeitet werden sollen oder nicht. Mit dem Wert `true`, wird die jeweilige Funktion aktiviert, oder entsprechend mit `false` deaktiviert.

In dem folgenden Beispiel werden Verbandseinsätze aktiviert, aber Geplante-Verbandseinsätze ignoriert!
```
...
      "alliance" : {
        ...
        "is_enabled": true,
        "is_events_enabled": false,
        ...
      },
...
```

#### Bedingungen für das Bearbeiten von Einsätzen
Jeder Einsatz benötigt eine unterschiedliche Menge an Fahrzeugen, jeweils mit einer Mindestvoraussetzung oder auch an maximal benötigten Fahrzeugmengen, im gesamten. Das gilt zugleich auch für die zu erhaltenen Credits! Im Fall das der Wert `0`-festgelegt ist, wird die Bedingung ignoriert.

In dem folgenden Beispiel werden Einsätze erst bearbeitet, die Credits zwischen 500 ODER 1500 liegen.
```
...
      "alliance" : {
        ...
        "min_amount_credits" : 500,
        "max_amount_credits" : 1500,
        "min_amount_vehicle" : 0,
        "max_amount_vehicle" : 0
        ...
      },
...
```