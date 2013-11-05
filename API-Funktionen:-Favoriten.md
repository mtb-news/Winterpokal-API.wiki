# API Funktionen: Favoriten

## Meine Favoriten (Benutzer) abrufen

***Noch nicht implementiert***

### URL

`/api/v1/favorites/users.json`

### GET-Parameter

n/a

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

## Meine Favoriten (Teams) abrufen

### URL

`/api/v1/favorites/teams.json`

### GET-Parameter

n/a

### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [],
    "data": [
        {
            "id": "215",
            "name": "ueberheblichewichser",
            "url": "http://winterpokal.mtb-news.de/teams/view/215"
        },
        {
            "id": "610",
            "name": "Bock Auf Ballern!",
            "url": "http://winterpokal.mtb-news.de/teams/view/610"
        }
    ]
}
```