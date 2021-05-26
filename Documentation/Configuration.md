
## Umgebungsvariablen (Environment variables)
Setzen Sie diese Umgebungsvariablen in einer .env datei in der projektwurzel.
Umgebungsvariablen werden sowohl von Frontend als auch Backend verwendet.

- `DB_PASSWORD`: Postgres Passwort
- `DB_USER`: Postgres username
- `DB_NAME`: Postgres database name
- `PORT`: Der Port auf dem das System erreichbar sein wird (frontend UND api)
- `GITLAB_ACCESS_TOKEN`: Zugriffstoken für eine gitlab Instanz
 
## Beispiel `.env`-Datei
```env
DB_PASSWORD=tollepasswort
DB_USER=amos
DB_NAME=AmosLinter
PORT=3434
GITLAB_ACCESS_TOKEN=viu43usvERrfv$
```
