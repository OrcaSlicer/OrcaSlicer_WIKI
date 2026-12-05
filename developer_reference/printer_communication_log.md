# Printer Communication Log

OrcaSlicer can record every message it exchanges with printers and printer clouds, together with discovery, connection, camera and HTTP events, as a file of JSON lines. For a printer maker this log is the way to see what OrcaSlicer actually sent your printer, what your printer sent back and what OrcaSlicer made of it, and to compare your printer's conversation with the reference implementation's.

This page explains where the log is, what it holds and how to read it to debug a printer. For what to test in the first place, see [Testing an OPCP printer with OrcaSlicer](opcp_printer_testing).

> [!IMPORTANT]
> The log and the Orca printer agent are developed on the [`orca_communication` branch](https://github.com/OrcaSlicer/OrcaSlicer/tree/orca_communication) of the OrcaSlicer repository. This page describes builds of that branch; release and nightly builds do not have them yet.

- [Turning the log on](#turning-the-log-on)
- [Where the files are](#where-the-files-are)
- [What a log holds](#what-a-log-holds)
    - [Thinning of repeated messages](#thinning-of-repeated-messages)
- [Reading a log](#reading-a-log)
    - [Records](#records)
    - [The report script](#the-report-script)
    - [Queries with jq](#queries-with-jq)
    - [Pairing requests with replies](#pairing-requests-with-replies)
- [Debugging a printer with the log](#debugging-a-printer-with-the-log)
- [Before you share a log](#before-you-share-a-log)

## Turning the log on

The log is built into OrcaSlicer by the CMake option `ORCA_PRINTER_COMM_LOG`, which is on by default. A build made with it records from start-up, with nothing to turn on; there is no setting for it in **Preferences** or in `OrcaSlicer.conf`. A build configured with `-DORCA_PRINTER_COMM_LOG=OFF` records nothing.

## Where the files are

Open **Help** > **Show Configuration Folder**: that is OrcaSlicer's data folder (the one given with `--datadir`, when OrcaSlicer was started with it). The logs are in its `log/printer_comm` folder:

```text
log/printer_comm/printer_comm_<YYYYMMDD>_<HHMMSS>_<pid>.jsonl
```

- Each run of OrcaSlicer writes its own file, created when the first record is written. A file that reaches 200 MiB is closed and a new one opened.
- OrcaSlicer flushes the file when it writes a record a second or more after the last flush, and on exit, so the newest records can wait in memory until the next record. **Quit OrcaSlicer before you read the file**, or the last records may be missing.
- OrcaSlicer's own log, `debug_*.log` in the `log` folder, explains what the app did around each record; keep the one from the same run.
- OrcaSlicer does not clean up `log/printer_comm`. Delete old logs yourself.

## What a log holds

For a printer that OrcaSlicer reaches through the Orca agent, a log holds:

- **Every request OrcaSlicer publishes to the printer**, including the agent's own: the connect requests, `files.*` requests and `print.gcode_file`. A request is recorded when it goes out, which is after the printer acknowledges the subscription to its report topic, and always with `qos` and `rc` `0`.
- **Every message the printer publishes**, as OrcaSlicer passed it on to its device page. Status reports can therefore carry fields the agent added, such as `nozzle_diameter` and `nozzle_type` `"N/A"` taken from the capability manifest. Replies to `files.*` requests, which the agent handles itself, are recorded as received with `consumed` `true`. A message that is not valid JSON is recorded as `unparsed`, with its first 4 KiB.
- **Connection events**: the CONNACK return code, the subscription result, each failed connection attempt with its error, and the connection result OrcaSlicer acted on.
- **Discovery records**, every **HTTP request** OrcaSlicer made (the identity page and device description probes, `/files/space`, `/files/upload`, thumbnails, Cloud calls), and **camera** events.

A log does not hold:

- Requests OrcaSlicer refused before sending them. When the printer's manifest does not offer a filament command, OrcaSlicer shows "This control is not supported on this printer." and sends nothing.
- Requests made while there was no session to send them on.
- The MQTT CONNECT and SUBSCRIBE packets themselves; their outcome is in the connection events.

The full record format, the thinning and the redaction rules are in the log's design document, `docs/HLSD/printer-comm-log.md` in the OrcaSlicer source.

### Thinning of repeated messages

Status reports arrive every second or so and would swamp a log. For each printer, channel, command and report kind (full or diff), OrcaSlicer writes the first 20 messages, then at most one every 30 s; the `rate_limited` field of a written record counts the ones skipped since the previous one. Requests OrcaSlicer sends (their `sequence_id` is between 20000 and 29999) are never skipped, nor are `unparsed` messages or events. Replies from the printer are thinned like any other received message.

So a log shows every request but not every status report. Discovery and HTTP events are never skipped, so they make up most of a long log.

## Reading a log

### Records

Each line is one JSON object, with its keys sorted. Every record has `kind`, `seq` (record number in this run), `ts` (local time) and `t_ms` (milliseconds since the log started, early in OrcaSlicer's start-up).

An `mqtt` record is a message. `dir` is `send` or `recv`, `transport` is `lan-mqtt` for the LAN session or `cloud-mqtt` for the Cloud, and `dev` is a pseudonym of the device id, `#` followed by 8 hex digits, the same in every record and every file. `cmd` is the message's `namespace.command`, such as `print.push_status` or `files.list`, and `msg_kind` says whether a status report is `full` or a `diff`. `payload` is the message itself.

```json
{"cmd":"pushing.pushall","dev":"#5d0c1f7a","dir":"send","kind":"mqtt","payload":{"pushing":{"command":"pushall","push_target":1,"sequence_id":"20002","version":1}},"qos":0,"rc":0,"seq":65,"t_ms":120111,"transport":"lan-mqtt","ts":"2026-11-13T03:11:36.604+0800"}
```

```json
{"bytes":88,"cmd":"print.push_status","consumed":false,"dev":"#5d0c1f7a","dir":"recv","kind":"mqtt","msg_kind":"diff","payload":{"print":{"command":"push_status","msg":1,"sequence_id":"22865","wifi_signal":"-43dBm"}},"rate_limited":9,"seq":202,"t_ms":260079,"transport":"lan-mqtt","ts":"2026-11-13T03:13:56.572+0800"}
```

An `event` record has a category `cat`, a `name` and its data in `fields`. The ones that matter for an OPCP printer:

| `cat` | `name` | What it tells you |
|---|---|---|
| `discovery` | `ssdp` | A printer record from discovery: `dev_name`, `dev_type` (the `model_id`), `dev_ip` |
| `lifecycle` | `mqtt_connack` | The CONNACK return code `rc` and the session `url` |
| `lifecycle` | `mqtt_suback` | The subscription result: `granted`, and how many requests waited for it (`queued_requests`) |
| `lifecycle` | `mqtt_error` | A connection attempt that failed: `error`, the `attempt` number and `retry_in_s` |
| `lifecycle` | `mqtt_closed` | The printer closed the session cleanly |
| `lifecycle` | `local_connect` | The result OrcaSlicer acted on: `state_name` `ok`, `failed` or `lost`, and `msg` (`"0"`, the CONNACK return code, `"initial_connect_failed"` or `"connection_lost"`) |
| `http` | `GET`, `POST`, … | An HTTP request: `url`, `http_status`, the start of the request and response bodies |
| `video` | `play`, `url_lan`, `stop`, … | Camera playback and the stream URL OrcaSlicer used |

```json
{"cat":"lifecycle","fields":{"attempt":3,"error":"Orca WebSocket did not negotiate MQTT","retry_in_s":4,"transport":"lan-mqtt"},"kind":"event","name":"mqtt_error","seq":41,"t_ms":9310,"ts":"2026-11-13T03:09:45.803+0800"}
```

### The report script

The OrcaSlicer source tree has a script that summarises a log or turns it into a readable transcript: `scripts/printer_comm_report.py` on the `orca_communication` branch. It needs Python 3 and nothing else.

```bash
# What the log contains: devices, time span, and per channel the count of each message
python3 scripts/printer_comm_report.py printer_comm_20261113_031047_4242.jsonl

# A Markdown transcript, one heading per record
python3 scripts/printer_comm_report.py printer_comm_20261113_031047_4242.jsonl --md transcript.md

# Only the status reports of one printer, printed to the terminal
python3 scripts/printer_comm_report.py printer_comm_20261113_031047_4242.jsonl --cmd print.push_status --dev '#5d0c1f7a' --md -
```

Start with the summary: its first line lists the device pseudonyms in the log, which you need for `--dev`. Channels are `<transport> <dir>` for messages and the category for events. The "rate-limited" figure next to a message is the number of messages of that name skipped across all channels. `--cmd` keeps the records whose command or `cat.name` contains the text; `--dev` keeps the messages of one device and drops every event.

### Queries with jq

[jq](https://jqlang.org) answers most questions about a log in one line:

```bash
# Message flow, one line per message
jq -c 'select(.kind=="mqtt") | [.seq, .t_ms, .dir, .transport, .dev, .cmd, .msg_kind, .rate_limited]' printer_comm.jsonl

# Every failed reply
jq -c 'select(.kind=="mqtt" and .dir=="recv") | .payload | objects | to_entries[] | .value | objects | select(.result=="fail")' printer_comm.jsonl

# Keys of the first full snapshot
jq -c 'select(.msg_kind=="full") | .payload.print | keys' printer_comm.jsonl | head -1

# Connection events
jq -c 'select(.cat=="lifecycle")' printer_comm.jsonl

# HTTP requests and their status
jq -c 'select(.cat=="http") | [.seq, .name, .fields.url, .fields.http_status]' printer_comm.jsonl

# Messages that were not valid JSON
jq -c 'select(.cmd=="unparsed") | [.seq, .dev, .raw]' printer_comm.jsonl
```

### Pairing requests with replies

This script pairs each request with the reply that carries the same `namespace.command` and `sequence_id`, prints the latency and result, and lists the requests that got no reply:

```bash
python3 - printer_comm.jsonl <<'EOF'
import json, sys
sent = {}
for line in open(sys.argv[1]):
    r = json.loads(line)
    if r.get("kind") != "mqtt" or not isinstance(r.get("payload"), dict):
        continue
    for ns, body in r["payload"].items():
        if not isinstance(body, dict) or "sequence_id" not in body:
            continue
        key = (r["dev"], ns, body.get("command"), str(body["sequence_id"]))
        if r["dir"] == "send":
            sent[key] = r["t_ms"]
        elif key in sent:
            print(f'{ns}.{body.get("command")} seq={key[3]} {r["t_ms"] - sent.pop(key)} ms result={body.get("result")}')
for key in sent:
    print("no reply:", key)
EOF
```

`pushing.pushall` always shows under "no reply": its answer is the next full status report, not a reply. A reply that was thinned out also leaves its request under "no reply", so check the request's `t_ms` against the thinning before you blame the printer.

## Debugging a printer with the log

1. Start OrcaSlicer, select your printer, let it connect and use the features you are testing. Then quit OrcaSlicer, so that the file is complete, and open the newest file in `log/printer_comm`.
2. Check the connection with the `lifecycle` events. `mqtt_error` events mean the session never came up, and their `error` says why; OrcaSlicer keeps retrying without telling the user. An `mqtt_connack` with `rc` `4` or `5` is a refused CONNECT (OrcaSlicer reports `5` as "Incorrect password"). After `rc` `0`, an `mqtt_suback` with `granted` `true` should follow; until it does, OrcaSlicer sends nothing. `local_connect` with `state_name` `lost` is a session that dropped.
3. Check the connect sequence. OrcaSlicer sends `pushing.pushall`, `info.get_version` and `info.get_capabilities`, and its device page asks for `pushing.pushall` and `info.get_version` again once the session is up. The printer should answer with a full status report (`msg_kind` `full`), an `info.get_version` reply with its modules, and an `info.get_capabilities` reply with its manifest. OrcaSlicer treats the printer as ready only after the full report and the version reply.
4. Pair every request with its reply ([Pairing requests with replies](#pairing-requests-with-replies)). Each reply should echo the request's `namespace.command` and `sequence_id` and carry `result` and `errno`.
5. A control you used whose request is missing from the log never left OrcaSlicer: either the agent refused it (a filament command the manifest does not offer) or there was no session at that moment.
6. Look for `unparsed` messages: `raw` shows the start of each message your printer sent that is not valid JSON.
7. For uploads and printing, look at the `http` events for `/files/space` and `/files/upload`: the URL, `http_status` and the response body.
8. Take a log of the [reference simulator](opcp_printer_testing#testing-against-the-reference-simulator) doing the same things, and compare: the keys of the full snapshot, the size of the diffs and how often they come, the `sequence_id` echo, and the shape of `result` and `errno`.

A healthy connect and command look like this in a log:

```mermaid
sequenceDiagram
    participant Slicer as OrcaSlicer
    participant Printer
    Slicer->>Printer: WebSocket upgrade, CONNECT
    Printer-->>Slicer: CONNACK 0 (lifecycle mqtt_connack, rc 0)
    Slicer->>Printer: SUBSCRIBE report topic
    Printer-->>Slicer: SUBACK (lifecycle mqtt_suback, granted true)
    Slicer->>Printer: pushing.pushall, info.get_version, info.get_capabilities (mqtt send)
    Printer-->>Slicer: print.push_status msg 0 (mqtt recv, msg_kind full)
    Printer-->>Slicer: info.get_version and info.get_capabilities replies (mqtt recv)
    Slicer->>Printer: a user's command (mqtt send)
    Printer-->>Slicer: reply with the same sequence_id (mqtt recv)
```

## Before you share a log

> [!WARNING]
> Review a log before you share it, for example in a bug report.

OrcaSlicer redacts by key name before it writes a record:

- Access codes, passwords, tokens and other secrets are replaced by `<redacted:…>` with a fingerprint, also in URLs and in the `Authorization`, `X-Api-Key`, `X-Token`, `X-Orca-Sig` and cookie headers of HTTP requests.
- Device ids, serial numbers (`sn`), user ids, e-mail addresses and phone numbers are replaced by a `#` pseudonym.
- The profile objects of sign-in responses are dropped whole.
- HTTP bodies and other text are redacted too: JSON is parsed and redacted by key, and in other text the value after a secret's name (`key=value`, `key: value`) is masked.

Equal values get equal fingerprints, so you can still see that two records name the same printer or the same code.

That is not enough to make a log safe to publish:

- The fingerprint is short and unsalted. A short access code can be recovered from it by trying every possible code.
- Only the expected key names are matched. A secret under a name spelled differently (`accessToken`, for example), or a numeric user id, passes through.
- IP addresses, printer and account names, file and model names, and hardware serials other than `sn` are not redacted.

Remove what you do not want to share before you send a log.
