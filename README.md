# n8n workflows

Small automation workflows built with n8n and Claude, running locally in Docker.

## Kundenanfrage → CRM-Felder

**Why:** A solar company gets customer requests as free text. Someone has to read each one, find the products, judge the urgency and write a first reply. This workflow does that first pass and returns separate fields a CRM can store.

**Tech:** n8n 3.4.1 (Docker) · Anthropic node (Claude Haiku 5.5) · JavaScript Code node

**Flow:**
1. A form takes name, place and message.
2. Claude reads the request and answers only with JSON in a fixed format.
3. A Code node turns the JSON text into fields: `name`, `ort`, `produkte`, `anliegen`, `dringlichkeit`, `zusammenfassung`, `antwortentwurf`.

**Example:** "Wechselrichter zeigt Fehler, keine Produktion" from Gießen came back as `produkte: [PV-Anlage, Wechselrichter]` and `dringlichkeit: hoch`.

### What I learned building it

- **The model doesn't know today's date.** A request for an offer "vor Weihnachten" came back as `mittel`, with the note that the current date was unknown. Adding the date to the prompt (`{{ $now.toFormat('dd.MM.yyyy') }}`) fixed it. The container runs with `TZ=Europe/Berlin` so the date is German time.
- **Urgency needs explicit rules.** The prompt defines `hoch`, `mittel` and `niedrig` with time limits, so the same request gets the same label every time.
- **Find the text part, don't count on its position.** Claude's answer has a thinking part and a text part. The Code node searches for the part with `type === 'text'` instead of using a fixed index, so a change in order doesn't break it.

## Run it

```bash
docker run -d --name n8n --restart unless-stopped \
  -p 5678:5678 -e TZ=Europe/Berlin \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n:3.4.1
```

1. Open http://localhost:5678 and create the owner account.
2. Import `workflows/kundenanfrage-crm-felder.json` (Workflows → Import from file).
3. Add an Anthropic credential with your own API key. The export holds only a reference to it, no key.
4. Click "Execute workflow", then fill in the form.

## In production I'd

- send the fields to the real CRM instead of ending at the Code node,
- validate the JSON (required fields, allowed urgency values) and route failures to a person,
- run n8n with Postgres instead of the default SQLite, behind HTTPS, with keys in a secrets store.
