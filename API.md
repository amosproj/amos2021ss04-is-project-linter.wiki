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
{
    "name": "Amos Testz",
    "url": "https://gitlab.cs.fau.de/ib49uquh/amos-testz",
    "gitlabProjectId": 13555,
    "gitlabInstance": "https://gitlab.cs.fau.de",
    "description": "",
    "forkCount": 1,
    "lastCommit": "2021-05-29T00:10:11.411+00:00",
    "lintingResults": [],
    "id": 1
}
```

#### LintingResultSchema
```json
{
    "lintTime": "2021-06-01T20:18:22.811963",
    "checkResults": [],
    "id": 2
}
```

#### CheckResultSchema
```json
{
    "checkName": "checkReadmeExistence",
    "result": true,
    "category": "file_checks",
    "severity": "HIGH",
    "description": "Überprüft, ob eine README Datei existiert.",
    "message": "Keine README Datei gefunden!",
    "fix": "Legen Sie eine README Datei in der Projektwurzel an.",
    "tag": "Benutzerfreundlichkeit",
    "priority": 100
}
```





