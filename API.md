Die API ist prinzipiell unter `localhost/<PORT>/api` erreichtbar.

## GET - `/projects` - Übersicht aller Projekte




## Status abfragen
Unter dem API-Endpoint `<host>/crawler/status` kann der aktuelle Status des Crawlers abgefragt werden. Aktuell wird dies als JSON-String im folgenden Format getan:

```json
{
    "status": "Linting the projects",
    "lastError": null,
    "errorTime": null,
    "crawlerActive": true,
    "size": 1024,
    "lintingProgress": 128,
    "lintingTime": null
}
```

Dabei gilt:
* `status`: Der aktuelle Status des Crawlers; entweder `Starting crawler and getting all Projects`, `Linting the projects` oder `Crawling process finished!`
* `lastError`: Die letzte Errornachricht
* `errorTime`: Die Zeit, bei dem der letzte Fehler stattgefunden hat
* `crawlerActive`: Zeigt an, ob der crawler gerade aktiv ist oder nicht
* `size`: Anzahl aller gefundenen Projekte
* `lintingProgress`: Anzahl bereits gelinteter Projekte
* `lintingTime`: Anzahl der Millisekunden, die während des letzen Crawlingvorgangs vergeangen sind