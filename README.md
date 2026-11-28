# orb-party-polls

Standalone showcase of the Orb Studio MCP tool **`get_party_polls`**: Bundestag voting-intention polls per party over the last 7 days (range, mean, number of institutes, shift) with the polls behind every number. Arithmetic over published polls only.

**DE (kurz):** Bundestag-Umfragen je Partei der letzten 7 Tage: Spanne, Mittelwert, Zahl der Institute, Veränderung und die zugrunde liegenden Umfragen. Nur Arithmetik über Veröffentlichtes. Keine Empfehlung, keine Prognose, kein Aufruf.
**RU (кратко):** Опросы Bundestag по партиям за 7 дней: диапазон, среднее, число институтов, сдвиг и сами опросы с датами. Только арифметика над опубликованным. Не рекомендация, не прогноз, не призыв.

Live site: [orbstudio.org](https://orbstudio.org) · docs: [llms.txt](https://orbstudio.org/llms.txt)

## How to connect

Remote MCP server, Streamable HTTP, no authentication:

- MCP endpoint: `https://orbstudio.org/mcp`
- Server name in the official MCP Registry: `io.github.farenberglord-star/orb-studio`
- Full tool list: `https://orbstudio.org/.well-known/mcp/server-card.json`

```json
{ "mcpServers": { "orb-studio": { "type": "http", "url": "https://orbstudio.org/mcp" } } }
```

Same tool over HTTP (GET, free, no key):

```
GET https://orbstudio.org/api/v1/party-polls
```

## Input
No parameters. The tool returns the last 7 days against the 7 days before.

## Example (captured live)

Captured **28 November 2026**, HTTP 200, trimmed (`examples/party-polls.json`). Reading it: AfD 26–28 % (mean 27.33 from 3 institutes, −1.17 pp against the week before); CDU/CSU 19.5–21 %; BSW has one institute only, so its shift is `null` instead of an invented number.

## Limits
- Stated voting intention in samples at one time, not a forecast, not a recommendation, not a call to vote.
- The latest poll of each institute inside a window counts once; a missing value is not zero.
- `shift_pp` is `null` when a window holds fewer than 2 values (for example BSW below).
- Data come from DAWUM (https://dawum.de), Open Database License (ODbL): name DAWUM when you reuse the numbers.
- Cached for 24 hours; the count depends on which polls DAWUM lists in its newest-surveys file.
- Free, no API key, no AI. Data is passed through unchanged; Orb Studio only aggregates or compares.

## Licence of this repository

The README, `server.json` and `mcp.json` are under the MIT licence in `LICENSE`. Example payloads and third-party / open-data fields are **not** MIT; see the notice at the bottom of `LICENSE`.
