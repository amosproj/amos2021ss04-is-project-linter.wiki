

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
    "file_checks": [
      {
        "name": "checkReadmeExistence",
        "enabled": true,
        "severity": "HIGH"
      },
      {
        "name": "checkContributingExistence",
        "enabled": true,
        "severity": "MEDIUM"
      },
      {
        "name": "checkMaintainersExistence",
        "enabled": true,
        "severity": "MEDIUM"
      }
    ],
    "settings_checks": [
      {
        "name": "hasMergeRequestEnabled",
        "enabled": true,
        "severity": "LOW"
      },
      {
        "name": "hasIssuesEnabled",
        "enabled": true,
        "severity": "MEDIUM"
      },
      {
        "name": "isPublic",
        "enabled": true,
        "severity": "HIGH"
      },
      {
        "name": "gitlabPagesEnabled",
        "enabled": true,
        "severity": "MEDIUM"
      },
      {
        "name": "hasForkingEnabled",
        "enabled": true,
        "severity": "MEDIUM"
      }
    ],
    "roles_checks": [
      {
        "name": "guestRoleEnabled",
        "enabled": true,
        "severity": "LOW"
      },
      {
        "name": "developerRoleEnabled",
        "enabled": true,
        "severity": "LOW"
      }
    ]
  }
}
```