# API Funktionen: Einträge

* Neuen Eintrag erstellen
* Neueste Einträge auslesen
* Einträge eines Users auslesen
* Meine Einträge auslesen
* Einzelnen Eintrag auslesen

## Neuen Eintrag erstellen

### URL

`/api/v1/entries/add.json`

### POST-Daten

```javascript
{
    "category": "radfahren",
    "date": "2016-11-07",
    "duration": 120,
    "distance": 47230,
    "elevation_gain": 720,
    "nightride": true,
    "commute": true,
    "description": "Lorem ipsum dolor sit amet, consectetur adipisicing elit."
}
```

Gültige Werte:

* ***category***: `radfahren`, `laufen`, `skilanglauf`, `alternative_sportarten`, `schwimmen`
* ***date***: `YYYY-MM-DD`, z. B. `2011-11-07`. Wertebereich siehe [Regeln](http://winterpokal.mtb-news.de/pages/rules)
* ***duration***: Dauer in Minuten, ganzzahlig zwischen `0` und `1440`
* ***distance***: Distanz in Metern, ganzzahlig; `null` für Einträge ohne Distanz (oder *distance*-Property einfach weglassen)
* ***elevation_gain***: Höhenmeter in Metern, ganzzahlig; `null` für Einträge ohne Höhenmeter (oder *elevation_gain*-Property einfach weglassen)
* ***nightride***: Handelt es sich um einen Nightride? `true` oder `false` (optional, kann weggelassen werden)
* ***commute***: Handelt es sich um einen Weg zur Arbeit/von der Arbeit nach Hause ("Commuting", "Pendeln")? `true` oder `false` (optional, kann weggelassen werden)
* ***description***: Freitext-Beschreibungsfeld, maximal 250 Zeichen

### Beispielausgabe

Im Response wird der neu erzeugte Eintrag sowie die aktualisierten Daten des Benutzers geliefert:

```javascript
{
    "status": "OK",
    "messages": [],
    "data": {
        "entry": {
            "id": "1398600",
            "category": "Radfahren",
            "date": "2016-11-07",
            "description": "Lorem ipsum dolor sit amet, consectetur adipisicing elit.",
            "duration": 120,
            "distance": 120,
            "elevation_gain": 720,
            "nightride": true,
            "commute": true
            "points": 8,
            "created": "2016-11-07 15:42:03"
        },
        "category": {
            "id": "radfahren",
            "title": "Radfahren"
        },
        "user": {
            "id": "257",
            "name": "rik",
            "entries": "20",
            "points": "189",
            "duration": "2929",
            "url": "http:\/\/winterpokal-vm.mtb-news.de:8080\/users\/view\/257"
        }
    }
}
```

Wenn die Daten des Eintrags ungültig sind, steht im Feld ***status*** der Wert `ERROR` und in ***messages*** eine Liste der Fehler. Beispiel:

```javascript
{
    "status": "ERROR",
    "messages": {
        "dateline": "Datum des Eintrags darf nicht in der Zukunft liegen",
        "duration": "Dauer der Einheit muss zwischen 1 und 1440 Minuten liegen",
        "category": "Bitte Sportart auswählen",
        "notes": "Maximale Länge: 250 Zeichen"
    },
    "data": null
}
```

## Meine Einträge abrufen

### URL

`/api/v1/entries/my.json`

### GET-Parameter

* `limit` - Anzahl der Einträge begrenzen (Default: alle Einträge)

### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [],
    "data": [{
        "entry": {
            "id": "169943",
            "category": "Radfahren",
            "date": "2011-03-13",
            "description": "",
            "duration": 110,
            "elevation_gain": 420,
            "distance": 39000,
            "nightride": false,
            "commute": true,
            "points": 7,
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
            "duration": "2238",
            "url": "http:\/\/winterpokal.mtb-news.de\/\/users\/view\/257"
        }
    }]
}
```

## Einträge eines bestimmten Users abrufen

### URL

`/api/v1/entries/user/<USERID>.json`

* `USERID`: Die Benutzer-ID, z. B. `257`

### GET-Parameter

* `limit` - Anzahl der Einträge begrenzen (Default: alle Einträge)
* `season`: Saison für welche die Einträge abgerufen werden sollen; Format `2013-2014` oder `2014-2015`. Defaultwert ist die aktuelle Saison. Die Daten reichen zurück bis zur Saison `2008-2009`. Die Einträge aller Saisons können mit dem Wert `all` abgerufen werden. **Achtung:** Je nach Trainings-Fleißigkeit des Users kann die Response recht groß werden…

### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [],
    "data": [{
        "entry": {
            "id": "169943",
            "category": "Radfahren",
            "date": "2011-03-13",
            "description": "",
            "duration": 110,
            "distance": 39000,
            "elevation_gain": 420,
            "nightride": true,
            "commute": true,
            "points": 7,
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
            "duration": "2238",
            "url": "http:\/\/winterpokal.mtb-news.de\/\/users\/view\/257"
        }
    },
    {
        "entry": {
            "id": "169942",
            "category": "Alternative Sportarten",
            "date": "2011-03-06",
            "description": "",
            "duration": 480,
            "distance": null,
            "elevation_gain": null,
            "nightride": false,
            "commute": false,
            "points": 2,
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
            "duration": "2238",
            "url": "http:\/\/winterpokal.mtb-news.de\/\/users\/view\/257"
        }
    }]
}
```

## Einträge eines bestimmten Teams abrufen

Hinweis: Da es Teams nur für die aktuelle Saison gibt, werden auch nur Einträge der laufenden Saison geliefert.

### URL

`/api/v1/entries/team/<TEAMID>.json`

* `TEAMID`: Die Team-ID, z. B. `21`

### GET-Parameter

* `limit` - Anzahl der Einträge begrenzen (Default: alle Einträge) ***Achtung:*** Response kann recht groß werden…

### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [],
    "data": [{
        "entry": {
            "id": "169943",
            "category": "Radfahren",
            "date": "2011-03-13",
            "description": "",
            "duration": 110,
            "distance": 39000,
            "nightride": true,
            "commute": false,
            "points": 7,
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
            "duration": "2238",
            "url": "http:\/\/winterpokal.mtb-news.de\/\/users\/view\/257"
        }
    },
    {
        "entry": {
            "id": "169942",
            "category": "Alternative Sportarten",
            "date": "2011-03-06",
            "description": "",
            "duration": 480,
            "distance": null,
            "nightride": false,
            "commute": false,
            "points": 2,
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
            "duration": "2238",
            "url": "http:\/\/winterpokal.mtb-news.de\/\/users\/view\/257"
        }
    }]
}
```

## Neueste Einträge abrufen

Hinweis: Es werden nur Einträge der laufenden Saison geliefert.

### URL

`/api/v1/entries/recent.json`

### GET-Parameter

* `limit` - Anzahl der Einträge begrenzen. Defaultwert:`10`, Maximalwert: `200`

### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [],
    "data": [{
        "entry": {
            "id": "169943",
            "category": "Radfahren",
            "date": "2011-03-13",
            "description": "",
            "duration": 110,
            "distance": 39000,
            "nightride": true,
            "commute": false,
            "points": 7,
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
            "duration": "2238",
            "url": "http:\/\/winterpokal.mtb-news.de\/\/users\/view\/257"
        }
    },
    {
        "entry": {
            "id": "169942",
            "category": "Alternative Sportarten",
            "date": "2011-03-06",
            "description": "",
            "duration": 480,
            "distance": null,
            "nightride": false,
            "commute": false,
            "points": 2,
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
            "duration": "2238",
            "url": "http:\/\/winterpokal.mtb-news.de\/\/users\/view\/257"
        }
    }]
}
```

## Einzelnen Eintrag auslesen

Hinweis: es wird die ID des Eintrags benötigt. Diese ist in allen Eintrags-Datensätzen enthalten und wird auch beim Hinzufügen eines Eintrags als Rückgabe geliefert.

### URL

`/api/v1/entry/<ID>.json`

### GET-Parameter

* *keine*

### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [],
    "data": {
        "entry": {
            "id": "169943",
            "category": "Radfahren",
            "date": "2011-03-13",
            "description": "",
            "duration": 110,
            "distance": 39000,
            "nightride": true,
            "commute": true,
            "points": 7,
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
            "duration": "2238",
            "url": "http:\/\/winterpokal.mtb-news.de\/\/users\/view\/257"
        }
    }
}
```