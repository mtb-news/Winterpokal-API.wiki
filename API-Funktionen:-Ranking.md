# API Funktionen: Ranking

* Ranking abrufen
* Teamranking abrufen
* Ranking-Position eines Benutzers abrufen
* Ranking-Position eines Teams abrufen

## Ranking abrufen

### URL

`/api/v1/user_ranking/get.json`

### GET-Parameter

* `filter`: Filtern nach Sportarten. Gültige Werte: `total`, `radfahren`, `laufen`, `skilanglauf`, `alternative_sportarten`. Defaultwert: `total`.
* `mode`: Gibt an, ob das Ranking nach Punkten oder nach der Zeit berechnet wird. Sinnvoll nur beim Gesamtranking und beim Ranking der alternativen Sportarten. Mögliche Werte: `points` oder `time`.
* `limit`: Anzahl der Einträge, welche geliefert werden. Defaultwert ist `100`, Maximalwert ist `100000`.
* `start`: Platzierung, bei der die Liste beginnen soll. Defaultwert ist `1`.
* `strava`: Gibt an, ob das Ranking auf Strava-Einträge eingeschränkt werden soll (`1`). Defaultwert ist `0`.
* `season`: Saison für welche das Ranking abgerufen werden soll; Format `2013-2014` oder `2014-2015`. Defaultwert ist die aktuelle Saison. Die Daten reichen zurück bis zur Saison `2006-2007` (MTB-News.de), 2008-2009 (Rennrad-News.de) sowie 2019-2020 (eMTB-News.de). Das *All Time*-Ranking kann mit dem Wert `all` abgerufen werden.
* `day`: Tagesranking erstellen für diesen Tag; Format `YYYY-MM-DD`, z. B. `2023-11-01`. Falls `season` ebenfalls angegeben ist, müssen beide Werte zueinander passen, sonst wird ein leeres Ranking geliefert.

### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [],
    "data": [
        {
            "ranking": {
                "position": 2113,
                "preweek": 2113
            },
            "user": {
                "id": "38859",
                "name": "Michaelmini",
                "entries": "0",
                "points": "109",
                "duration": "1740",
                "url": "http:\/\/winterpokal.mtb-news.de\/\/users\/view\/38859"
            },
            "team": {
                "id": "233",
                "name": "Luschen Express",
                "url": "http:\/\/winterpokal.mtb-news.de\/\/teams\/view\/233"
            }
        },
        {
            "ranking": {
                "position": 2114,
                "preweek": 2436
            },
            "user": {
                "id": "257",
                "name": "rik",
                "entries": "21",
                "points": "109",
                "duration": "3438",
                "url": "http:\/\/winterpokal.mtb-news.de\/\/users\/view\/257"
            },
            "team": {
                "id": "386",
                "name": "Berliner mit Mandeln",
                "url": "http:\/\/winterpokal.mtb-news.de\/\/teams\/view\/386"
            }
        },
        {
            "ranking": {
                "position": 2115,
                "preweek": 2116
            },
            "user": {
                "id": "106134",
                "name": "Schwitzefiks",
                "entries": "0",
                "points": "108",
                "duration": "2125",
                "url": "http:\/\/winterpokal.mtb-news.de\/\/users\/view\/106134"
            },
            "team": {
                "id": "492",
                "name": "die \u00dcberheftigen",
                "url": "http:\/\/winterpokal.mtb-news.de\/\/teams\/view\/492"
            }
        }
    ]
}
```

## Teamranking abrufen

### URL

`/api/v1/team_ranking/get.json`

### GET-Parameter

* `limit`: Anzahl der Einträge, welche geliefert werden. Defaultwert ist `100`, Maximalwert ist `100000`.
* `start`: Platzierung, bei der die Liste beginnen soll. Defaultwert ist `1`.

### Änderungen

* _2011-11-09:_ Ausgabe von Punkten und Gesamtzeit der Teams hinzugefügt

### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [],
    "data": [{
        "ranking": {
            "position": 1,
            "preweek": 1
        },
        "team": {
            "id": "93",
            "name": "KTWR goes race around the clock Team I",
            "url": "http:\/\/winterpokal-local.mtb-news.de\/\/teams\/view\/93",
            "points": "6460",
            "duration": "102790"
        }
    },
    {
        "ranking": {
            "position": 2,
            "preweek": 2
        },
        "team": {
            "id": "131",
            "name": "biehler-procycle.de",
            "url": "http:\/\/winterpokal-local.mtb-news.de\/\/teams\/view\/131",
            "points": "5707",
            "duration": "93884"
        }
    }]
}
```

## Ranking-Position eines Benutzers abrufen (GEPLANTE FUNKTION)

### URL

`/api/v1/user_ranking/user/<ID>.json`

* `ID`: Benutzer-ID, z. B. `257`

### GET-Parameter

n/a

### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [],
    "data": {
        "ranking": {
            "position": 2113
        },
        "user": {
            "id": "257",
            "name": "rik",
            "entries": "11",
            "points": "39",
            "duration": "2238",
            "url": "http:\/\/winterpokal.mtb-news.de\/\/users\/view\/257"
        },
        "team": {
            "id": "581",
            "name": "Berliner mit Mandeln",
            "url": "http:\/\/winterpokal.mtb-news.de\/\/teams\/view\/21"
        }
    }
}
```

## Ranking-Position eines Teams abrufen (GEPLANTE FUNKTION)

### URL

`/api/v1/team_ranking/team/<ID>.json`

* `ID`: Team-ID, z. B. `131`

### GET-Parameter

n/a

### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [],
    "data": {
        "ranking": {
            "position": 2
        },
        "team": {
            "id": "131",
            "name": "biehler-procycle.de",
            "url": "http:\/\/winterpokal-local.mtb-news.de\/\/teams\/view\/131",
            "points": "5707",
            "duration": "93884"
        }
    }
}
```
