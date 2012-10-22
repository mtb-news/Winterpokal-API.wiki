# API Funktionen: Benutzer

* Benutzerinformationen abrufen
* Meine Benutzerinformationen abrufen
* Benutzer suchen

## Benutzerinformationen abrufen

### URL

`/api/v1/users/get/<ID>.json`

* `ID`: Benutzer-ID, z. B. `257`

### GET-Parameter

n/a

### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [],
    "data": {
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

## Meine Benutzerinformationen abrufen

### URL

`/api/v1/users/me.json`

### GET-Parameter

n/a

### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [],
    "data": {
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

## Benutzer suchen

### URL

`/api/v1/users/search.json`

### GET-Parameter

* `query`: Username oder Teil des Usernamens, URL-encoded
* `limit`: Anzahl der Einträge, welche geliefert werden. Default- und Maximalwert ist 50.

### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [],
    "data": {[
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
        },
        "user": {
            "id": "256",
            "name": "rikman",
            "entries": "10",
            "points": "34",
            "duration": "2100",
            "url": "http:\/\/winterpokal.mtb-news.de\/\/users\/view\/256"
        },
        "team": {
            "id": "581",
            "name": "Berliner mit Mandeln",
            "url": "http:\/\/winterpokal.mtb-news.de\/\/teams\/view\/21"
        },        
    ]}
}
```
