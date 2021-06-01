Die API ist prinzipiell unter `http://localhost/<PORT>/api` erreichtbar.

### GET - `/projects` - Übersicht aller Projekte
* Body: nichts
* Response: Json(List(ProjectSchema))

### POST - `/projects` - Linted ein einzelnes Repo
* Body: url des zu lintenden Repos
* Response: 'ok' falls ok, HTTP Fehlercode sonst

### GET - `/project/{Id}` - Ergebnisse für das Projekt mit der Id
* Hinweis: Es handelt sich bei der Id um eine interne Benennung der Datenbank, nicht die GitLab Project-Id.
* Body: nichts
* Response: Json(ProjectSchema)

### GET - `project/{Id}/lastMonth` - Lint Ergebnisse des Letzten Monats für ein Projekt
* Body: nichts
* Response: Json(ProjectSchema)

### GET - `/crawler` - aktuellen Crawler Status abfragen#
* Body: nichts
* Response: Json(CrawlerStatusSchema)

### POST - `/crawler` - Crawler manuell anstoßen
* Body: nichts
* Response: nichts



# Schemas
#### CrawlerStatusSchema
```json
{
    "status": "Linting the projects", // Die letzte Errornachricht
    "lastError": null, // Die Zeit, bei dem der letzte Fehler stattgefunden hat
    "errorTime": null, // Zeigt an, ob der crawler gerade aktiv ist oder nicht
    "crawlerActive": true, // Zeigt an, ob der crawler gerade aktiv ist oder nicht
    "size": 1024, // Anzahl aller gefundenen Projekte
    "lintingProgress": 128, // Anzahl bereits gelinteter Projekte
    "lintingTime": null // Anzahl der Millisekunden, die während des letzen Crawlingvorgangs vergeangen sind
}
```

#### ProjectSchema
```json
TODO
```

#### LintingResultSchema
```json
TODO
```

#### CheckResultSchema
```json
TODO
```





