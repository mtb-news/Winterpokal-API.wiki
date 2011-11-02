## Meine Einträge abrufen

TODO

## Einträge eines bestimmten Users abrufen

### URL

`/api/v1/entries/user/<USERID>.json`

* `USERID`: Die Benutzer-ID, z. B. `257` 

### GET-Parameter

* `limit` - Anzahl der Einträge begrenzen (Default: alle Einträge)

### Beispielausgabe

    {
        "status": "OK",
        "messages": [],
        "data": [{
            "entry": {
                "id": "169943",
                "category": "Radfahren",
                "date": "2011-03-13",
                "description": "",
                "duration": "110",
                "points": "7",
                "created": "2011-03-14 08:16:15"
            },
            "category": {
                "id": "radfahren",
                "title": "Radfahren"
            },
            "user": {
                "id": "257",
                "name": "rik",
                "entries": "11",
                "points": "39",
                "duration": "2238"
            }
        },
        {
            "entry": {
                "id": "169942",
                "category": "Alternative Sportarten",
                "date": "2011-03-06",
                "description": "",
                "duration": "480",
                "points": "2",
                "created": "2011-03-14 08:16:00"
            },
            "category": {
                "id": "alternative_sportarten",
                "title": "Alternative Sportarten"
            },
            "user": {
                "id": "257",
                "name": "rik",
                "entries": "11",
                "points": "39",
                "duration": "2238"
            }
        }]
    }

# Neuen Eintrag erstellen

### URL

`/api/v1/entries/add.json`

### GET-Parameter

n/a

### POST-Daten

    {
        "category": "radfahren",
        "date": "2011-11-07",
        "duration": 120,
        "vertical_metres": 352,
        "description": "Lorem ipsum dolor sit amet, consectetur adipisicing elit."
    }

Gültige Werte:

* ***category***: `radfahren`, `laufen`, `skilanglauf`, `alternative_sportarten`
* ***date***: `YYYY-MM-DD`, z. B. `2011-11-07`. Wertebereich siehe [Regeln](http://winterpokal.mtb-news.de/pages/rules)
* ***duration***: Dauer in Minuten, ganzzahlig zwischen `0` und `1440`
* ***vertical_metres***: Höhenmeter, ganzzahlig. Wird bei alternativen Sportarten verworfen.
* ***description***: Freitext-Beschreibungsfeld, maximal 1000 Zeichen

### Beispielausgabe

Im Response wird die ID des erzeugten Eintrags geliefert.

    {
        "status": "OK",
        "messages": [],
        "data": {
            "entry": {
                "id": 2462383,
            }
        }
    }

Wenn die Daten des Eintrags ungültig sind, wird im Feld ***status*** `ERROR` geliefert und in ***messages*** eine Liste der Fehler. Beispiel:

    {
        "status": "ERROR",
        "messages": {
            "category": "Invalid category",
            "duration": "Invalid duration",
            "vertical_metres": "Invalid vertical metres",
            "date": "Invalid date",
            "description": "Invalid description"
        },
        "data": {
            "entry": {
                "id": 2462383,
            }
        }
    }