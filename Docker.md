## Docker Images
Überlicherweise werden die Docker Images automatisch von unserem [DockerHub](https://hub.docker.com/u/amoslinter/) gepullt.
Wollen sie jedoch selbst bauen, schauen Sie sich folgende Anleitungen an:
* [Für das FrontEnd Image](https://github.com/amosproj/amos-ss2021-is-project-linter/blob/main/angular-frontend/README.md)
* [Für das BackEnd Image](https://github.com/amosproj/amos-ss2021-is-project-linter/blob/main/server/README.md)

## Ausführen (mit docker-compose)
[Configuration](https://github.com/amosproj/amos-ss2021-is-project-linter/wiki/Configuration) durchführen und die wie im vorherigen Kapitel einsetzen.

Gesamte Software-Architektur starten:
```shell
docker-compose --env-file .env up
```
