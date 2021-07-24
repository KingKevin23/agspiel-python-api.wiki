Für diesen Abschnitt wird die [Einführung in die API](https://github.com/KingKevin23/agspiel-python-api/wiki/Einführung-in-die-API) voraussetzt. Solltest du dies noch nicht gelesen haben, so hole dies nun bitte nach.

### Vorbereitung

Um auch historische Daten abfragen zu können, muss man dem [agspiel.api.Api](https://github.com/KingKevin23/agspiel-python-api/blob/master/agspiel/api/api.py)-Konstruktor seinen API-Key übergeben. Als Datenquelle wird die API von [-Immo-](https://api.agscio.de) verwendet und daher benötigt man auch den dementsprechenden Key. Dies sieht dann folgendermaßen aus:

```python
api = agspiel.api.Api("Deine PHPSESSID", "Dein API-Key")
```

Aktuell funktioniert dies nur, wenn man im AG-Spiel einen Premiumaccount hat.