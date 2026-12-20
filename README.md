# mautrix-homeassistant (Zuhause)

Eine Matrix-Bridge (mautrix-go bridgev2) für Home Assistant und einen Sprachagenten mit OpenAI-kompatibler
Responses-API (bei mir Hermes). Sie gibt jeder Person drei Chats:

- **Zuhause**: Home Assistant Assist im Chat, dazu `status` und `hilfe`.
- **Hermes**: Gespräch mit dem Agenten, ein Verlauf pro Matrix-Nutzer.
- **Server**: Meldungen aus Home Assistant (Event `zuhause_notice`) und Freigaben: `freigaben` listet die
  Schalter `switch.pangolin_*`, `freigabe <name> an|aus` schaltet einen davon erst nach einem `ja`.

Nur Text. Bilder und Sprachnachrichten lehnt die Bridge mit einem Hinweis ab. Die Oberfläche ist deutsch.

## Anmelden

Im Chat mit dem Bot (`@zuhausebot:<deine-domain>`): `login`, dann die Adresse von Home Assistant (`-` nimmt
`network.default_ha_url`) und ein langlebiges Zugriffstoken. Die Nachricht mit dem Token löscht die Bridge
wieder. In einer Zeile: `login ha - <token>`.

## Bauen und testen

```sh
go build -tags goolm ./... && go vet -tags goolm ./... && go test -tags goolm ./...
docker build -t local/zuhause .
```

Verschlüsselung läuft über goolm (reines Go), libolm ist nicht nötig.

## Config

`zuhause -e` schreibt eine Beispiel-Config, `zuhause -g` die Registration für Synapse. Wichtig sind:

- `homeserver.address` und `homeserver.domain`
- `appservice.address` (z. B. `http://zuhause:29340`), `hostname: 0.0.0.0`, `port: 29340`,
  `bot.username: zuhausebot`, `username_template: zuhause_{{.}}`
- `database`: Postgres empfohlen
- `bridge.permissions`: z. B. `{"example.org": user, "@admin:example.org": admin}`
- `encryption.allow` / `default` und `pickle_key`, wenn die Chats verschlüsselt sein sollen
- `network.default_ha_url`: Vorgabe für `-` beim Login (Standard `http://homeassistant.local:8123`)
- `network.hermes.url`, `network.hermes.key`, optional `model` und `timeout_seconds`
- optional `network.status.pv_power` und `battery_soc`: feste Entitäten statt der Suche nach passenden Sensoren
  (siehe `pkg/connector/status.go`)

Danach `registration.yaml` bei Synapse unter `app_service_config_files` eintragen, Synapse neu starten und die
Bridge starten.

## Meldung aus Home Assistant schicken

Als Aktion in einer Automation oder einem Skript (oder per REST `POST /api/events/zuhause_notice`):

```yaml
- event: zuhause_notice
  event_data: {title: "Backup", message: "Restic fertig", room: server}   # room: server|zuhause|hermes
```
