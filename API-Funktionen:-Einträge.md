## Meine Einträge abrufen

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
