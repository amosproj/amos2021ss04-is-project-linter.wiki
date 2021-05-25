

## Settings
* `scheduler`: Linux CRON Ausdruck der angibt wie oft er scheduler ausgeführt werden soll.

## Checks
Jedes Check Objekt hat folgende Parameter:
* `name`: Name des Checks
* `enabled`: Soll der Check ausgeführt werden?
* `severity`: Wie schwerwiegend ist der Check (HIGH | MEDIUM | LOW)

### File Checks (überprüft die Dateien im Repo auf Existenz und Inhalt) 
* `checkReadmeExistence`
* `checkContributingExistence`
* `checkMaintainersExistence`

### Settings Checks (Checks die GitLab Einstellungen eines Repos überprüfen)
* `hasMergeRequestEnabled`
* `hasIssuesEnabled`
* `isPublic`
* `gitlabPagesEnabled`
* `hasForkingEnabled`

### Roles Checks (Überprüft Rolleneinstellungen der Nutzer die im Repo mitarbeiten)
* `guestRoleEnabled`
* `developerRoleEnabled`

## Beispieldatei
```json
{
  "settings": {
    "scheduler": "0 0 * * *"
  },
  "checks": {
    "checkReadmeExistence": {
      "category": "file_checks",
      "enabled": true,
      "severity": "HIGH",
      "description": "Überprüft ob eine README datei existiert.",
      "message": "Keine README datei gefunden!",
      "fix": "Legen Sie eine README datei in der Projektwurzel an.",
      "tag": "Benutzerfreundlichkeit"
    },
    "hasForkingEnabled": {
      "category": "settings_checks",
      "enabled": true,
      "severity": "MEDIUM",
      "description": "Überprüft ob Forks erlaubt sind.",
      "message": "Das Repository erlaubt keine Forks!",
      "fix": "Ändern Sie die Einstellungen des Repositories um Forks zu erlauben.",
      "tag": "Entwicklerfreundlichkeit"
    },
    "hasAvatar": {
      "category": "settings_checks",
      "enabled": true,
      "severity": "NOT_SPECIFIED",
      "description": "Überprüft ob das Repository ein Avatar (Bild) hat.",
      "message": "Das Repository hat keinen Avatar!",
      "fix": "Fügen Sie einen Avatar hinzu.",
      "tag": "Benutzerfreundlichkeit"
    }
  }
}

```