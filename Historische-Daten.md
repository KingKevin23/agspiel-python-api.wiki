Für diesen Abschnitt wird die [Einführung in die API](https://github.com/KingKevin23/agspiel-python-api/wiki/Einführung-in-die-API) voraussetzt. Solltest du dies noch nicht gelesen haben, so hole dies nun bitte nach.

### Vorbereitung

Um auch historische Daten abfragen zu können, muss man dem [agspiel.api.Api](https://github.com/KingKevin23/agspiel-python-api/blob/master/agspiel/api/api.py)-Konstruktor seinen API-Key übergeben. Als Datenquelle wird die API von [-Immo-](https://api.agscio.de) verwendet und daher benötigt man auch den dementsprechenden Key. Dies sieht dann folgendermaßen aus:

```python
api = agspiel.api.Api("Deine PHPSESSID", "Dein API-Key")
```

### Historische Daten erhalten

Wie im Einführungsabschnitt erklärt, muss man sich nun ein AG-Objekt ausgeben lassen. Dies funktioniert analog zu Einführung, nur kann man nun ein Datum angeben:

```python
ag = api.get_ag(100001, date(2021, 4, 23))
```

Sofern die AG zum angegebenen Zeitpunkt existiert hat und Daten für diesen Zeitpunkt vorhanden sind, ist die Anfrage erfolgreich. Liegt das Datum in der Vergangenheit (was der Sinn dieser Abfrage ist), dann erhält man ein Objekt der Klasse HistorischeAg. Ist das Datum der heutige Tag, erhält man ein ganz normales Objekt der Klasse [Ag](https://github.com/KingKevin23/agspiel-python-api/wiki/Ag).