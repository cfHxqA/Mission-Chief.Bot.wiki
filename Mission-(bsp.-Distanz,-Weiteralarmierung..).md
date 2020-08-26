#### Distanz der zu alarmierenden Einsätze festlegen
Mit der Variablen `mission.distance` kannst Du den Umkreis/Distanz festlegen, in dem benötigte Fahrzeuge alarmiert werden. Sollten keine Fahrzeuge in der Nähe sein bzw. in der angegebenen Distanz, werden auch keine alarmiert!

In dem folgenden Beispiel wird eine Distanz von 50-KM festgelegt und nur Fahrzeuge in dem Umkreis alarmiert!
```
...
    "mission" : {
      ...
      "distance" : 50,
      ...
    },
...
```

#### Weiteralarmierung
Die sog. „Weiteralarmierung“ arbeitet anders, als wie Du wahrscheinlich bisher im Spiel kennst. Die Fahrzeuge werden erst weiteralarmiert, wenn die Mission in der Fertigstellung ist - <ins>der Einsatz ist Grün</ins>, <ins>keine weiteren Fahrzeuge werden benötigt</ins> und <ins>die Zeit läuft ab</ins>!

Du kannst mit den Variablen `mission.forward.distance`, `mission.forward.is_enabled` und `mission.forward.remaining_duration` jeweils
- ...die Distanz festlegen der Fahrzeuge die Alarmiert werden,
- ...die Funktion jeweils mit dem Wert `true` bzw. `false` aktivieren oder deaktivieren, 
- ...die Verleibende Zeit für eine zu beendende Mission festlegen, dass z.B. NICHT Fahrzeuge von Missionen weiteralarmiert werden, die erst in 2-Stunden fertiggestellt werden - die Angabe ist in Sekunden zu hinterlegen!

In dem folgenden Beispiel wird eine Distanz von 50-KM festgelegt, die Funktion aktiviert und eine verbleibende Restzeit von 5-Minuten (300-Sekunden) festgelegt!
```
...
    "mission" : {
      ...
      "forward" : {
        "distance" : 50,
        "is_enabled" : false,
        "remaining_duration" : 300
      },
      ...
    },
...
```

#### Bearbeitungszeit/Reaktionsgeschwindigkeit
Mit den Variablen `mission.interval` und `mission.interval_revocation` kannst Du die Bearbeitszeit/Reaktionsgeschwindigkeit bzw. erneute Überprüfungszeit für Einsätze festlegen. Die Werte sind übergreifend für ALLE Einsätze. 

Der Mindestwert bei `mission.interval` beträgt 1-Sekunde, `mission.interval_revocation` bei 60-Sekunden und jeweils maximal bis 3600-Sekunden (1-Stunde).

Die Einstellung legt fest, wie schnell/früh auf einen neuen Einsatz reagiert/dieser erneut überprüft wird. Je höher der Wert, desto langsamer bzw. später wird ein Einsatz bearbeitet/überprüft.
```
...
    "mission" : {
      ...
      "interval" : 1,
      "interval_revocation" : 60,
      ...
    },
...
```

#### Einsätze-/Geplante-Einsätze
Mit den Variablen `mission.is_enabled` und `mission.is_events_enabled` kannst Du jeweils festlegen, ob Einsätze und Geplante-Einsätze bearbeitet werden sollen oder nicht. Mit dem Wert `true`, wird die jeweilige Funktion aktiviert, oder entsprechend mit `false` deaktiviert.

In dem folgenden Beispiel werden Einsätze aktiviert, aber Geplante-Einsätze ignoriert!
```
...
    "mission" : {
      ...
      "is_enabled" : true,
      "is_events_enabled" : false,
      ...
    },
...
```

#### Gleichzeitige Menge an Einsätzen begrenzen
Mit den Variablen `mission.is_complete_enabled` und `mission.is_complete_enabled_limit` kannst Du jeweils festlegen, ob Einsätze erst bearbeitet werden, wenn die benötigten Fahrzeuge vollständig sind oder nicht. Desweiteren kann festgelegt werden, wie viele Einsätze gleichzeitig bearbeitet werden.

Zu aktiven Einsätzen zählen auch Einsätze aus dem Verband, wenn die Funktion aktiviert ist! Andernfalls sind Missionen, die Grün oder Gelb gekennzeichnet sind, als aktiv und Fallen somit unter die Zählung!

In dem folgenden Beispiel werden Einsätze erst bearbeitet, wenn die benötigten Fahrzeuge vorhanden sind und maximal 5-Einsätze gleichzeitig bearbeitet!
```
...
    "mission" : {
      ...
      "is_complete_enabled" : true,
      "is_complete_enabled_limit": 5,
      ...
    },
...
```

#### Fahrzeugliste vollständig laden
Mit der Variablen `mission.is_complete_vehicle_missing_load_enabled` kannst Du festlegen, ob die Fahrzeugliste vollständig geladen wird oder nicht. Damit lassen sich nötige Fahrzeuge finden, die sich weiter hinten in der Liste befinden. <ins>Die Alarmierung kann sich bei entsprechenden Fuhrpark dadurch verlangsamen!</ins> Mit dem Wert `true`, wird die Funktion aktiviert, oder entsprechend mit `false` deaktiviert.

Zu aktiven Einsätzen zählen auch Einsätze aus dem Verband, wenn die Funktion aktiviert ist! Andernfalls sind Missionen, die Grün oder Gelb gekennzeichnet sind, als aktiv und Fallen somit unter die Zählung!

In dem folgenden Beispiel wird das laden weiterer Fahrzeuglisten deaktiviert, um das Alarmieren zu beschleunigen!
```
...
    "mission" : {
      ...
      "is_complete_vehicle_missing_load_enabled" : false,
      ...
    },
...
```

#### Alarmieren, wenn Fahrzeuge vollständig sind
Mit der Variablen `mission.is_required_complete_enabled` kannst Du festlegen, ob der Einsatz alarmiert wird, wenn die nötigen Fahrzeuge vollständig vorhanden sind oder nicht. Mit dem Wert `true`, wird die Funktion aktiviert, oder entsprechend mit `false` deaktiviert.

In dem folgenden Beispiel, wird die Funktion aktiviert. Damit die Einsätze erst alarmiert werden, wenn die nötigen Fahrzeuge alle bereit sind!
```
...
    "mission" : {
      ...
      "is_required_complete_enabled" : true,
      ...
    },
...
```

#### Einsatzgenerierung
Mit der Variablen `mission.speed_step` kannst Du festlegen in welcher Zeit die Einsätze generiert werden. Die Werte sind wie folgt:
- 0 = Pause
- 1 = Turbo
- 2 = Schnell
- 3 = Normal
- 4 = Realistisch
- 5 = Langsam
- 6 = Extrem langsam

In dem folgenden Beispiel, die Einsatzgenerierung auf Turbo gesetzt - ein Premium-Account wird vorausgesetzt!
```
...
    "mission" : {
      ...
      "speed_step" : 1,
      ...
    },
...
```