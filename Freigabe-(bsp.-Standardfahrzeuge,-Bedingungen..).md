#### Standardfahrzeuge festlegen, die zu einem Einsatz fahren
Mit den Variablen `share.default_vehicle` und `share.default_vehicle_amount` kannst Du jeweils die Fahrzeuge und die Fahrzeugmenge festlegen. Die zu einem Einsatz geschickt werden. Der Einsatz wird nach der erfolgreichen Alarmierung der Fahrzeuge und Menge ignoriert.

Es können zum gegenwärtigen Zeitpunkt ein oder mehrere Fahrzeuge festgelegt werden. <ins>Es gibt keinen ODER Operator, der festlegt, dass nur die einen ODER anderen Fahrzeuge zum Einsatz fahren!</ins>

In dem folgenden Beispiel wird zu einem Verbandseinsatz wird das Fahrzeug `LF 20` und `DLK 23` geschickt, beide jeweils 1x.
```
...
      "share" : {
        ...
        "default_vehicle" : [0, 2],
        "default_vehicle_amount" : 1,
        ...
      },
...
```

### Einsätze/Geplante-Einsätze
Mit den Variablen `share.is_enabled` und `share.is_event_enabled`kannst Du jeweils festlegen, ob Einsätze und Geplante-Einsätze geteilt werden sollen oder nicht. Mit dem Wert `true`, wird die jeweilige Funktion aktiviert, oder entsprechend mit `false` deaktiviert.

In dem folgenden Beispiel werden NUR Geplante-Einsätze freigegeben und normale Einsätze ignoriert.
```
...
      "share" : {
        ...
        "is_enabled" : false,
        "is_event_enabled" : true,
        ...
      },
...
```

### Einsätze mit Gefangenen/Patienten, Fehlende Fahrzeuge
Mit den Variablen `share.is_requests_enabled` und `share.is_vehicle_missing_enabled`kannst Du jeweils festlegen, ob Einsätze mit Patienten, Gefangenen oder mit Fehlenden Fahrzeugen geteilt werden. Mit dem Wert `true`, wird die jeweilige Funktion aktiviert, oder entsprechend mit `false` deaktiviert.

In dem folgenden Beispiel werden NUR Einsätze geteilt, bei denen benötigte Fahrzeuge fehlen!
```
...
      "share" : {
        ...
        "is_requests_enabled" : false,
        "is_vehicle_missing_enabled" : true,
        ...
      },
...
```

### Nachricht in den Allianz-Chat
Mit der Variable `share.message` kannst du einen Text festlegen, der in den Allianz-Chat geschrieben wird, wenn der Einsatz freigegeben wird! Es stehen die folgenden Variablen zur Verfügung, um den Text individueller zu gestalten:
- {Address} = die Straße mit Ortsangabe
- {Credits} = die zu verdienenden Credits
- {Place}   = der Ort

In dem folgenden Beispiel wird ein Text in den Allianz-Chat geschrieben, wenn der Einsatz geteilt wird mit Ortsangabe und den möglichen Credits!
```
...
      "share" : {
        ...
        "message" : "{Place} | Rein zum Mitverdienen, Es fehlt KEIN Fz | $$$ | ~{Credits}",
        ...
      },
...
```

### Bedingungen für das Freigaben von Einsätzen
Jeder Einsatz benötigt eine unterschiedliche Menge an Fahrzeugen, jeweils mit einer Mindestvoraussetzung oder auch an maximal benötigten Fahrzeugmengen, im gesamten. Die erhaltenen Credits unterscheiden sich ebenso! Im Fall das der Wert 0-festgelegt ist, wird die Bedingung ignoriert.

In dem folgenden Beispiel werden Einsätze erst geteilt, wenn die Credits zwischen 500 ODER 1500 liegen.
```
...
      "share" : {
        ...
        "min_amount_credits" : 500,
        "max_amount_credits" : 1500,
        "min_amount_vehicle" : 0,
        "max_amount_vehicle" : 0
        ...
      },
...
```