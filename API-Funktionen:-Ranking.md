# API Funktionen: Ranking

* Ranking abrufen
* Teamranking abrufen

## Ranking abrufen

### URL

`/api/v1/user_ranking/get.json`

### GET-Parameter

* `filter`: Filtern nach Sportarten. Gültige Werte: `total`, `radfahren`, `laufen`, `skilanglauf`, `alternative_sportarten`. Defaultwert: `total`.
* `mode`: Gibt an, ob das Ranking nach Punkten oder nach der Zeit berechnet wird. Sinnvoll nur beim Gesamtranking und beim Ranking der alternativen Sportarten. Mögliche Werte: `points` oder `time`.
* `limit`: Anzahl der Einträge, welche geliefert werden. Default- und Maximalwert ist `100`.
* `offset`: Platzierung, bei der die Liste beginnen soll. Defaultwert ist `1`.

### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [],
    "data": {
        ***TODO***
    }
}
```

## Teamranking abrufen

### URL

`/api/v1/team_ranking/get.json`

### GET-Parameter

* `filter`: Filtern nach Sportarten. Gültige Werte: `total`, `radfahren`, `laufen`, `skilanglauf`, `alternative_sportarten`. Defaultwert: `total`.
* `mode`: Gibt an, ob das Ranking nach Punkten oder nach der Zeit berechnet wird. Sinnvoll nur beim Gesamtranking und beim Ranking der alternativen Sportarten. Mögliche Werte: `points` oder `time`.
* `limit`: Anzahl der Einträge, welche geliefert werden. Default- und Maximalwert ist `100`.
* `offset`: Platzierung, bei der die Liste beginnen soll. Defaultwert ist `1`.
### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [],
    "data": {
        ***TODO***
    }
}
```