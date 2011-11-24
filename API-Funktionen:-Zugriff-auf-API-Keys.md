Es ist möglich per API-Funktionsaufruf den/die API-Keys abzurufen.

Dazu wird ein normaler POST-Login-Request benutzt, bei dem Benutzername und Kennwort oder E-Mail-Adresse und Kennwort mitgeschickt werden.

Bei diesem Request muss der API-Key (logischerweise) nicht mitgeschickt werden. Ein mitgeschickter API-Key hat keine Auswirkung und authentifiziert den Client nicht (es wird eine Fehlermeldung zurückgegeben).

### URL

`/api/v1/tokens/get.json`

### POST-Daten

* `login`: Benutzername oder E-Mail-Adresse
* `password`: Kennwort

Die Daten werden als application/x-www-form-urlencoded gesendet.

### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [],
    "data": {
        "tokens": [{
            "token": "XXXXX5OWASZOH7U334P1ZK9LNMTHZEFYYYYY",
            "description": ""
        },
        {
            "token": "XXXXXLGVMP6MS8QWM5TQUTY9Y7MHBSOYYYYY",
            "description": ""
        }]
    }
}
```

