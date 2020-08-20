Der Zugriff auf die API erfolgt über die [agspiel.api.Api](https://github.com/KingKevin23/agspiel-python-api/blob/master/agspiel/api/api.py) Klasse. Bevor man auf diese jedoch zugreifen kann, muss die API installieren und in sein Projekt importieren.

### Installation

Die Installation erfolgt über die Kommandozeile, vorausgesetzt wird Python 3.8. Die Installation erfolgt über einen einfachen PIP-Befehl:

```
pip install agspiel-python-api
```

Alle anderen erforderlichen Python-Module werden automatisch installiert.

### In Projekt importieren

Nachdem die Installation erfolgreich abgeschlossen wurde, kann man die API in sein Projekt einbinden. Dies erfolgt über einen einfachen Import-Befehl:

```python
import agspiel
```

### API erzeugen

Um die API nun nutzen zu können, muss man ein Objekt der Klasse [agspiel.api.Api](https://github.com/KingKevin23/agspiel-python-api/blob/master/agspiel/api/api.py) erzeugen. Dies geht so:

```python
api = agspiel.api.Api("Deine PHPSESSID")
```

Die API nimmt hierbei über den Parameter `phpsessid` die PHPSESSID als String entgegen. Dieser wird genutzt um sich gegenüber dem AGS-Server zu verifizieren. 

### API nutzen

Wenn man nun im vorherigen Schritt ein API-Objekt erzeugt hat, kann man nun die API nutzen. Folgende Attribute können abgefragt werden:

* `api_version` -> Version der API von Rady (`int`)
* `daten_datum` -> Stand der Daten aus Radys API (`datetime`)

Die wichtigsten Abfragen sind für die meisten jedoch wahrscheinlich die `get_markt()` und `get_ag(wkn:int)` Methode. `get_markt()` liefert ein Objekt der Klasse [Markt](https://github.com/KingKevin23/agspiel-python-api/wiki/Markt), während `get_ag(wkn:int)` eine WKN als `int` übergeben bekommt und daraufhin ein passendes Objekt der Klasse [Ag](https://github.com/KingKevin23/agspiel-python-api/wiki/Ag) ausgibt. Außerdem kann man mit `get_all_ags()` eine Liste mit allen AGs anfordern.