# API Funktionen: Ranking

* Ranking abrufen
* Teamranking abrufen

## Ranking abrufen

### URL

`/api/v1/user_ranking/get.json`

### GET-Parameter

* `limit`: Anzahl der Einträge, welche geliefert werden. Default- und Maximalwert ist `100`.
* `start`: Platzierung, bei der die Liste beginnen soll. Defaultwert ist `1`.
* `filter`: Filtern nach Sportarten. Gültige Werte: ***TODO***

### Beispielausgabe

    {
        "status": "OK",
        "messages": [],
        "data": {
            ***TODO***
        }
    }

## Teamranking abrufen

### URL

`/api/v1/team_ranking/get.json`

### GET-Parameter

* `limit`: Anzahl der Einträge, welche geliefert werden. Default- und Maximalwert ist `100`.
* `start`: Platzierung, bei der die Liste beginnen soll. Defaultwert ist `1`.
* `filter`: Filtern nach Sportarten. Gültige Werte: ***TODO***

### Beispielausgabe

    {
        "status": "OK",
        "messages": [],
        "data": {
            ***TODO***
        }
    }