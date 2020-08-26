### Lizenz
Um das Programm selbst nutzen zu können, wird eine Lizenz vorausgesetzt. Die Lizenz kannst Du erwerben. **Wie und wo?** Das ist und bleibt ein Geheimnis und nur für die offensichtlich, die bereits eine Lizenz haben.

Deine Lizenz gehört in die `config.json`-Datei, hier ein Beispiel, wie der Inhalt der Datei auszusehen hat, als **Beispiel**.
```
{
  "application" : {
    "identifier" : "Mission-Chief",
    "license" : "DEINE_LIZENZ"
  }
}
```


### Anmelden
Die Anmeldung ist essentiell für die Nutzung. Deshalb benötigst Du einen bestehenden Benutzeraccount, um entsprechend Aktionen im Spiel auszuführen. Dazu gehört auch ein gültiges Passwort. Deine Zugangsdaten gehören in die `config.mscc`-Datei!

Hier eine kleine Erläuterung zu den u.g. Variablen:
- `country   // Legt den aktuellen Server fest, siehe auch de, fi, etc.`
- `username  // Legt den Benutzername oder die E-Mail-Adresse fest, für die Anmeldung`
- `password  // Legt das Passwort fest für die Anmeldung zum o.g. Benutzernamen`

```
...
    "environment" : {
      "country" : "us",
      "username" : "localhost@example.com",
      "password" : "CHANGEME",
      "proxy" : null
    },
...
```