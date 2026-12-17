# Testing an OPCP Printer with OrcaSlicer

This page is for printer makers who implement the [Orca Printing Communication Protocol (OPCP)](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/README.md) and want to check their printer against OrcaSlicer. It explains how to set OrcaSlicer up for an OPCP printer, how to connect the printer, what to check in the app for each conformance level, how far OrcaSlicer goes on the Cloud leg, and what the common symptoms mean.

The protocol itself, and the wire-level checks for each level, are in the specification. To see what OrcaSlicer actually sent your printer and what it made of the answers, use the [Printer communication log](printer_communication_log).

> [!IMPORTANT]
> OrcaSlicer speaks OPCP through its Orca printer agent, which is developed on the [`orca_communication` branch](https://github.com/OrcaSlicer/OrcaSlicer/tree/orca_communication) of the OrcaSlicer repository. This page describes builds of that branch; release and nightly builds do not have it yet.

- [Before you start](#before-you-start)
- [Setting up OrcaSlicer](#setting-up-orcaslicer)
    - [Choose a printer preset that uses the Orca agent](#choose-a-printer-preset-that-uses-the-orca-agent)
    - [Turn on printer agents](#turn-on-printer-agents)
    - [Keep discovery on](#keep-discovery-on)
    - [Signed in or not](#signed-in-or-not)
- [Connecting the printer](#connecting-the-printer)
    - [A printer found on the network](#a-printer-found-on-the-network)
    - [Adding a printer by address](#adding-a-printer-by-address)
    - [Testing against the reference simulator](#testing-against-the-reference-simulator)
- [What to check at each level](#what-to-check-at-each-level)
    - [Level 1 Visible](#level-1-visible)
    - [Level 2 Connected](#level-2-connected)
    - [Level 3 Controllable](#level-3-controllable)
    - [Level 4 Printable](#level-4-printable)
    - [Level 5 Multi-material](#level-5-multi-material)
    - [Level 6 Camera](#level-6-camera)
    - [Level 7 Cloud](#level-7-cloud)
- [Troubleshooting](#troubleshooting)
    - [In OrcaSlicer](#in-orcaslicer)
    - [On the Cloud leg](#on-the-cloud-leg)

## Before you start

Test with OrcaSlicer after the protocol-level steps of chapter 13 of the specification, [Conformance and testing](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/13-conformance.md): validate your manifest and messages against the schemas, capture your traffic and compare it with the golden traces, [probe the WebSocket endpoint with the script of step 3](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/13-conformance.md#step-3-probe-the-websocket-endpoint), and, with the [test tools that ship with OrcaSonar](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/13-conformance.md#test-tools-outside-this-specification), run the live protocol test, compare with the simulator and test the Cloud leg. Those steps point at the message that is wrong; OrcaSlicer shows you a symptom, which is harder to trace back.

You need:

- An OrcaSlicer build of the `orca_communication` branch, on Windows or Linux if you want to test adding the printer by address (see [Adding a printer by address](#adding-a-printer-by-address)).
- Your printer on the same network as the computer, with its access code at hand.
- An OrcaCloud account, to test OrcaSlicer signed in (see [Signed in or not](#signed-in-or-not)).

## Setting up OrcaSlicer

### Choose a printer preset that uses the Orca agent

OrcaSlicer talks to a printer through the printer agent that the active printer preset names. OPCP printers need the agent called **Orca**. The choice is in the printer settings, page **Basic information**, group **Advanced**, option [Printer Agent](printer_basic_information_advanced#printer-agent), which is shown in the Advanced mode and above.

When the option is empty, Bambu Lab presets use the Bambu Lab agent and every other preset uses Orca. Some vendors' system presets name another agent themselves (Qidi and Snapmaker presets, for example); pick **Orca** in the option to override that. So any of these works:

- the system preset of your printer, once OrcaSlicer ships one (see [How to create profiles](how_to_create_profiles));
- a user preset derived from it;
- a custom printer you create yourself;
- a preset of any vendor that does not name another agent.

The preset matters beyond the agent: when you print, OrcaSlicer compares the printer's `model_id` with the preset's printer model (see [Level 4 Printable](#level-4-printable)). Test printing with the preset of your own printer model.

### Turn on printer agents

Open **Preferences**, tab **Developer**, section **Experimental Features**, and turn on **Use printer agents instead of print hosts**. It is off by default. While it is off, a preset that is not Bambu Lab's keeps the classic print-host workflow: the **Device** tab shows "Please set up your printer connection to view the device." and nothing goes through the Orca agent.

With it on, the **Device** tab is OrcaSlicer's own device page, with the printer selector, the **Status**, **Storage**, **Update** and **Assistant(HMS)** tabs on its left. A second tab, **Device (Web)**, appears next to it for a printer's own web interface; the checks on this page all use **Device**.

### Keep discovery on

OrcaSlicer searches the network for printers in the background. **Preferences**, tab **Online**, section **Printer discovery**, setting **Find printers on the network** has one checkbox per printer agent that searches; keep **Orca** checked. The device list also searches while it is open.

### Signed in or not

You can sign in to OrcaCloud on the **Home** tab (the **Orca Cloud** account row, **Login**). Test your printer both signed out and signed in, because a signed-in OrcaSlicer watches the selected printer more actively:

- it sends `pushing.start` when the printer has been silent for 20 s, unless the printer reports `support_mqtt_alive` `true`;
- it sends `pushing.pushall` every five minutes, and while no status report has arrived yet.

A printer that publishes at least every 10 s, as [chapter 2](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/02-lan-connection.md) asks, behaves the same either way. Signing in also lists the printers paired with your OrcaCloud account in the device list, and is needed to watch a camera through the Cloud.

## Connecting the printer

Open the **Device** tab and click the printer selector at the top of its left column (it reads **No printer** when none is selected). The device list has two groups: **My Device** for printers OrcaSlicer knows, and **Other Device** for printers it found on the network but has no access code for.

### A printer found on the network

Your printer appears under **Other Device** within a few seconds of opening the list. Click it and enter the access code the printer shows its owner. The dialog takes letters and digits only, at most 12 characters, so a longer access code cannot be entered here; add such a printer by address instead.

OrcaSlicer then saves the printer with its access code, moves it to **My Device** and connects. At the next start it reloads the printer without waiting for discovery.

### Adding a printer by address

In the device list, click **Bind with Access Code**. The dialog "Connect the printer using IP and access code" asks for:

- **IP**: `host`, `host:port`, or an `http://` or `https://` URL. Port 8280 is used when you give none.
- **Access Code**: the printer's access code.

Click **Connect**. OrcaSlicer reads the printer's identity page (`GET /` on that port), adds the printer under the `device_id` it reports, selects it and connects. When the identity page does not answer with a `device_id=` line, the dialog shows "Failed to connect to printer." and offers **Manual Setup**. Manual Setup records a printer without asking it anything, with a 15-character serial number and a model from a fixed list, so it is not a way to add an OPCP printer.

> [!NOTE]
> On macOS the dialog does not probe the address: **Connect** goes straight to the Manual Setup form. Test adding by address on Windows or Linux.

### Testing against the reference simulator

OrcaSonar, the Printer implementation that runs beside Klipper, also runs as a simulator in a Docker container, set up as its README describes ([test tools](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/13-conformance.md#test-tools-outside-this-specification)). Multicast discovery does not reach a container, so add the simulator by address: `127.0.0.1` on Windows or Linux, with the access code from the simulator's README. Doing the same checks with the simulator and with your printer, and comparing the two [communication logs](printer_communication_log), is the quickest way to tell a printer problem from an OrcaSlicer one.

## What to check at each level

OPCP is built in seven levels, listed in the [level table of the specification's overview](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/README.md#what-a-printer-has-to-implement). For each level you implement, do the checks below in OrcaSlicer. Each level's section of the [Implementation guide](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/implementation-guide.md) ends with a **Check it** list of wire-level checks; the [communication log](printer_communication_log) shows the requests and replies those checks look for.

### Level 1 Visible

1. With the setup above, open the device list: your printer appears under **Other Device** within a few seconds, with the name the printer reports.
2. On Windows or Linux, [add the printer by address](#adding-a-printer-by-address): the dialog accepts it.
3. In the communication log, a `discovery` event carries your printer's record: `dev_name` and `dev_type` are your `device_name` and `model_id`, and `dev_ip` is the address and port your printer answers from. A name or model of `orcasonar` means the printer did not report one.

### Level 2 Connected

1. Signed out of OrcaCloud, select the printer: the **Status** tab shows its state and temperatures, and after two idle minutes the printer is still connected (the left column does not show "Failed to connect to the printer").
2. Enter a wrong access code: OrcaSlicer shows "Incorrect password" and forgets the stored code.
3. Sign in to OrcaCloud and repeat the idle test.
4. Every row of the *Minimal conforming Printer: requirements* table in [chapter 13](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/13-conformance.md) holds. In the communication log, `info.get_version` is not repeated 2 s apart, and the connect requests (`pushing.pushall`, `info.get_version`, `info.get_capabilities`) each have their answer.

### Level 3 Controllable

1. Pause, resume and stop a print from the **Status** tab: the **Status** tab follows each change of the printer's state.
2. On the **Status** tab, home the printer, jog Z, set the bed and nozzle targets and change the speed level: the targets and the speed level follow in the printer's reports.
3. Toggle the lamp.
4. Raise a print error on the printer (a positive `print_error`): OrcaSlicer shows its error dialog. Close it: the printer receives `system.uiop` with `action` `"close"`.
5. The optional controls follow the capability flags and status fields your printer reports, as the **Optional at this level** tables of the Implementation guide list. For example, the **Print Options** button on the **Status** tab appears only when the printer reports `support_first_layer_inspect`, `support_ai_monitoring`, `support_build_plate_marker_detect` or `support_auto_recovery_step_loss` as `true`. A control whose command OrcaSlicer cannot send to this printer shows "This control is not supported on this printer." instead of sending anything.

### Level 4 Printable

1. Slice a plate and click **Print plate**. In the **Send print job** dialog, click **Send**: OrcaSlicer checks free space (`GET /files/space`) and uploads (`POST /files/upload`) on the port of the printer's LAN session (8280 unless the printer names another), then sends `print.gcode_file` naming the uploaded file, and the **Status** tab follows the job to its end.
2. Choose **Send** from the print button's menu. In the **Send to Printer storage** dialog, click **Send**: the file is uploaded and no print starts.
3. On the **Storage** tab, the uploaded file is listed with its thumbnail and details, and can be printed and deleted from there.

The **Send print job** dialog compares the printer's `model_id` with the printer preset's model. When both are models OrcaSlicer knows and they differ, **Send** is disabled. When the printer reports no `model_id`, or one that matches no installed printer profile, the dialog only warns that the printer "has an unknown model" and still lets you send.

### Level 5 Multi-material

1. In the sidebar's **Filament** section, click the sync button (tooltip "Synchronize filament list from AMS"): OrcaSlicer reads the external spool and every slot, with the right material and colour.
2. On the **Status** tab, edit a slot: the new values show after the printer's next report, and they are still there after the printer restarts.
3. Load and unload a slot with **Load** and **Unload**: in the printer's reports, `ams.tray_tar` names the slot being loaded, then `ams.tray_now` equals it.
4. Print a plate with two filaments mapped to two slots in the **Send print job** dialog: the job feeds from the mapped slots.

### Level 6 Camera

1. On the **Status** tab, play the camera: OrcaSlicer plays the first `ipcam.stream_mode` entry whose `mode` it recognises (`rtsp`, `http` or `http_snapshot`), and it keeps playing.
2. In the communication log, the `stream_mode` URLs of the full snapshot carry a routable address and no `<redacted:…>` part, which would mean the URL carries a credential.
3. In the camera's settings menu, switch **Auto-record Monitoring** and change the **Resolution**: the command arrives, and `ipcam` follows in the next report.
4. In **Print Options**, switch **Enable AI monitoring of printing**: `xcam.xcam_control_set` arrives. OrcaSlicer keeps showing the value it sent for 3 s, then follows `xcam.printing_monitor` in the printer's reports.
5. Withdraw the stream with `"stream_mode": []` in a status report: the camera view stops.

### Level 7 Cloud

There is no test Cloud for printer makers, and the production OrcaCloud web app has no printer pages to pair a printer with or drive it from. Check the Cloud leg against the specification: [chapter 9](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/09-cloud-printer.md) for what the printer does and [chapter 10](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/10-cloud-client.md) for what a client asks of it, with OrcaSonar's stand-in for the Cloud's connector routes ([test tools](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/13-conformance.md#test-tools-outside-this-specification)) for those routes and for injected failures. The Level 7 **Check it** list of the [Implementation guide](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/implementation-guide.md) says what each Cloud flow looks like on the wire.

OrcaSlicer cannot pair a printer with the Cloud. It uses the printers already paired with the OrcaCloud account it is signed in to, which appear under **My Device**, and reaches them through the Cloud:

1. Select the printer: the **Status** tab shows its state and temperatures, as on the LAN.
2. Pause and resume a print and use the other controls of the **Status** tab: each command reaches the printer through the Cloud, and its reply comes back.
3. Play the camera: OrcaSlicer watches it over WebRTC, through the Cloud's signaling.

OrcaSlicer does not start prints through the Cloud's print-job routes, so a print sent from OrcaSlicer through the Cloud never reaches your printer as `print.project_file`. Check Cloud printing against *Printing through the Cloud* in chapter 10 instead.

The production Cloud records every printer's connector as `OrcaSonar`, whatever `connector_name` the printer registers.

## Troubleshooting

When a symptom below is not enough to find the cause, take a [communication log](printer_communication_log) of the attempt: it shows the connection events, every request and every message your printer sent.

### In OrcaSlicer

| Symptom | Likely cause |
|---|---|
| The **Device** tab shows "Please set up your printer connection to view the device." | **Use printer agents instead of print hosts** is off ([Turn on printer agents](#turn-on-printer-agents)). |
| The printer never appears under **Other Device** | The active preset does not use the Orca agent, **Orca** is unchecked under **Find printers on the network**, or the printer does not answer the SSDP search or its device description ([chapter 1](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/01-discovery.md)). |
| Adding by address shows "Failed to connect to printer." | Nothing answers `GET /` on that address and port (8280 when none is given), or the answer has no `device_id=` line. |
| "Incorrect password", and OrcaSlicer forgets the stored access code | The printer refused the MQTT CONNECT with return code `5`: the access code does not match. |
| "Connect *name* failed! [SN:*device id*, code=4]" | The printer refused the MQTT CONNECT with return code `4`. |
| The left column shows "Connecting...", then "Failed to connect to the printer", and no message appears | Either the session never comes up, and OrcaSlicer keeps retrying quietly (waiting 1 s, doubling up to 30 s between attempts), or the printer never grants the subscription to its report topic, and OrcaSlicer holds every request until it does. For the first: nothing serves the `/mqtt` WebSocket on the printer's LAN port (8280 unless the printer names another), the upgrade response lacks `Sec-WebSocket-Protocol: mqtt`, or no CONNACK arrives within 10 s. The log tells them apart: `lifecycle` `mqtt_error` events name the failure, and an `mqtt_connack` with `rc` `0` followed by no `mqtt_suback`, or one with `granted` `false`, points at the subscription. |
| Connected, but the **Status** tab stays empty and its controls disabled | No full `push_status` (`msg` `0`) after `pushing.pushall`, or no module list in the `info.get_version` reply. |
| The printer receives `info.get_version` every 2 s, up to 11 times in a row | A module in the reply has an empty `sw_ver`, or a module other than `ota` and `xm` has no `sn`. |
| While idle, the printer drops to "Failed to connect to the printer" now and then, and comes back | Nothing arrived on the report topic for 30 s. Publish at least every 10 s, a minimal diff when nothing changed. |
| Some values never update, or stop updating after one report | A known field sent with the wrong JSON type, or a diff OrcaSlicer cannot merge; it then asks for `pushing.pushall`, at most once every 3 s. |
| A filament control shows "This control is not supported on this printer." | No `info.get_capabilities` reply, or its manifest lacks `fms`, `filament_slots` or the command. OrcaSlicer sends filament commands only when the manifest lists them. |
| A command does nothing | The printer dropped it (a queue or rate limit) or did not echo `sequence_id` in its reply. In the log, the request has no reply with the same `sequence_id`. |
| **Send** is disabled: "The selected printer (…) is incompatible with the print file configuration (…)." | The printer's `model_id` names a different printer model than the printer preset's. |
| The print dialog warns that the printer "has an unknown model" | The printer reports no `model_id`, or one that matches no installed printer profile. Sending still works; ship a profile whose model id the printer reports ([chapter 1](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/01-discovery.md)). |
| **Send** is disabled: "Not all filaments used in slicing are mapped to the printer." | A filament of the plate has no slot to map to, typically because every slot the printer reports is empty. Set a slot's filament first ([chapter 6](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/06-filament.md)). |
| Sending fails before any data is uploaded | `GET /files/space` on the printer's LAN port is not reachable, refuses the access code (sent as `X-Api-Key`), or reports less free space than the file needs ([chapter 7](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/07-files-and-print-jobs.md)). The log's `http` events show the status code and response. |
| A `wss://` connection fails | LAN TLS is not interoperable in OPCP 1.1. Where it is used, the certificate does not match the address you entered, or its CA is not in the printer preset's CA file ([chapter 2](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/02-lan-connection.md)). |
| The camera through the Cloud shows "Sign in to OrcaCloud to view the camera." | OrcaSlicer is not signed in to OrcaCloud. |
| A print sent from OrcaSlicer through the Cloud never starts | OrcaSlicer does not use the Cloud's print-job routes ([Level 7 Cloud](#level-7-cloud)). |

### On the Cloud leg

These show as commands from a Cloud client that get no reply, or as the Cloud closing your printer's session.

| Symptom | Likely cause |
|---|---|
| Commands through the Cloud are dropped without a reply | The command carries an extra top-level key, is not on the Cloud's list of commands, has a malformed `sequence_id`, exceeds 32 KiB, needs a role the user does not have, or fails one of the Cloud's argument checks ([chapter 10](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/10-cloud-client.md), [chapter 11](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/11-security.md)). |
| The printer's Cloud session closes with `4429` | The printer sent more than 600 inbound units in 10 s: one per WebSocket frame, pings included, plus one per further MQTT packet or (un)subscribe filter in the same frame ([chapter 9](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/09-cloud-printer.md)). |
| The Cloud closes the printer's session after a large reply | An MQTT packet over 64 KiB ([chapter 9](https://github.com/OrcaSlicer/OPCP/blob/main/opcp/09-cloud-printer.md)). |
