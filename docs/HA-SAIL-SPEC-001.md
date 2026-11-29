# HA-SAIL-SPEC-001 — Sailing Boat Integration for Home Assistant

**High-level technical specification**

| Item | Value |
|---|---|
| Document ID | HA-SAIL-SPEC-001 |
| Version | 0.41 (draft) |
| Date | 2026-11-29 |
| Owner | Olivier (Garnet & Jade Consulting) |
| Status | Draft — open decisions in §14 |
| Project name / domain | **Vigie** / `vigie` (OD-01 resolved) |
| Repository | `ha-vigie` on GitHub (X-11) |

---

## Changelog

| Version | Date | Change |
|---|---|---|
| 0.41 | 2026-11-29 | WP44 (#131), owner's request: §9.8 *Recenter* shows the measured swing (the fitted circle's radius, anchor to GPS antenna) and offers *Recenter, radius N m*, the swing plus a 10 m margin rounded up to the radius step, within its limits, in the same `vigie.drop_anchor` call (`radius`). Vigie has no chain length: the user sets the radius, and this lets it follow the chain really out. |
| 0.40 | 2026-11-29 | WP43 (#129), user's report: §9.8 *Recenter* put the anchor on the boat when the boat had barely swung (GPS noise around the boat fitted a 3–5 m circle). The swing must now span at least 10 m, fit a circle of at least 10 m and lie on it (RMS residual ≤ 20 % of the radius). |
| 0.39 | 2026-11-23 | WP42 (#125), owner's decision: §9.10 and OD-45 amended. Obtaining both noforeignland keys (boat and integration) is the end user's responsibility; the uploader provides none. The integration key field is required while no key is built in; format check relaxed to 8–128 characters without a space; Reconfigure keeps the integration key when its field is left empty. |
| 0.38 | 2026-11-22 | WP41 (#111 follow-up, user's request): §9.1 `position_dm`, the own position as text in degrees and minutes, as on a chartplotter (`43° 30.000′ N 7° 15.500′ E`), the tracker's 5 m dead-band; `geo.format_dm`. |
| 0.37 | 2026-11-20 | #116 follow-up: §2.1 and §12 *Packaging*: installed from Home Assistant's Marketplace from 2026.11 (it replaces HACS), from HACS before. |
| 0.36 | 2026-11-16 | WP40 (#111), from a user's request: §9.1 own position also as two sensors, `latitude` and `longitude` (°, six decimals, no state class, the tracker's 5 m dead-band), for dashboards and automations that cannot read the tracker's attributes. |
| 0.35 | 2026-11-15 | WP36 (#113), from #112: §9.7 the traffic map can draw the own boat's track, option `track_hours` (0–24 h, off by default), from Home Assistant's history of the tracker (read only, as the anchor card, OD-36) then live. |
| 0.34 | 2026-11-01 | WP34 (#105): owner's report, an incomplete anchor alarm notification. Home Assistant names entity IDs in its language, so the blueprints did not find the sensors next to the alarm in French (`unknown m`, `radius 0 m`). §9.2: `collision_risk` also carries the most urgent threat's `cpa_nm` and `tcpa_min`; §9.6: `anchor_alarm` carries `distance_m` and `radius_m` (kept out of the recorder, the sensors keep the history); *Phone alerts*: the blueprints read the triggering sensor only. WP35 (#106): owner's request. §9.8: *Drop again here* while the drag alarm is on, after an explicit warning (re-drop, §8.4). |
| 0.33 | 2026-10-23 | WP33 (#100): owner's request. §9.2 *Phone alerts*: two blueprints (collision alert, anchor alarm) turn the README automations into an import button and three choices (sensor, phone, critical alert); §9.6 points to it. |
| 0.32 | 2026-10-23 | WP32 (#98): owner's request. §11.1 *Reconfigure*: the serial port and the baud rate of a configured boat can be changed, with the setup probe, keeping the entities, their history, the options and the anchor watch; a port of another Vigie boat is refused. |
| 0.31 | 2026-10-23 | WP31 (#96): new OD-45, resolved (owner): noforeignland's integration key is built into the uploader, as noforeignland's SignalK plugin ships its own; setup asks only for the source and the boat key, with an optional override required while the built-in key is empty (§9.10). |
| 0.30 | 2026-10-23 | WP30 (#93): the uploader built in ovander/ha-noforeignland#1 (§9.10). A logged point's time is the sampling time, not the source state's last update: Vigie's tracker does not update while the boat is still (dead-band), so the keepalive point would carry an old time. Keys can be changed with a reconfigure step. OD-43 amended (owner): points still logged each minute, but sent once an hour, and one point every 6 h when stationary (was every 10 min and 24 h). |
| 0.29 | 2026-10-23 | WP29 (#91): OD-28 resolved (owner, option b): sharing the track on noforeignland is a separate integration, `ovander/ha-noforeignland` (domain `noforeignland`), that uploads any `device_tracker` with outage buffering; Vigie stays offline. Specified in new §9.10 (component C-15), not implemented. New OD-41…OD-44, resolved by the owner: the name, a new phase P8 *Track sharing* (§13), the reference client's defaults, a *Sharing* switch for privacy. §2.1, §2.2 updated. |
| 0.28 | 2026-10-23 | WP28 (#87): owner's lab finding, the cards were hard to install and to put on a dashboard. New §9.9 and component C-14: a ready-made dashboard (dashboard strategy `custom:vigie`) shipped in the cards' file, one view per boat with both cards, found from Home Assistant's entity registry. New OD-40, resolved (owner): the auto dashboard, rather than a YAML to paste. §2.1 and §13 P7 rows extended. No change in Vigie's code. |
| 0.27 | 2026-10-22 | WP27 (#81): recentering built. §8.4 recentering; §9.6 `keep_since` on `vigie.drop_anchor`; §9.8 the two buttons, the fit's conditions, the confirmation. OD-39 amended (owner): the largest distance restarts from the new point (it was measured from the old one), and Vigie itself refuses a recentering while an alarm is on. |
| 0.26 | 2026-10-22 | WP26 (#80): swing track and editor of the anchor card built (§9.8); E-09 pre-run findings: *Outside the circle* status, the boat kept in view when outside the circle, times in the user's 12/24 h format. New OD-39, resolved (owner, "A + B following your recommendations"): recentering the anchor circle, specified and built in WP27 (#81); it adds a fourth call to the anchor card (amends OD-35) and a `keep_since` field to `vigie.drop_anchor`. |
| 0.25 | 2026-10-22 | #77 (owner): the own boat's details also give the position in decimal degrees, signed with a point and six decimals whatever the language (`43.501917, 7.250000`), to paste into a charting app or `vigie.drop_anchor`; the line under the map keeps degrees and minutes (§9.7, §9.8). |
| 0.24 | 2026-10-22 | Anchor card decisions (owner, "following your recommendations") and WP25 (#76): OD-34…OD-38 resolved with the recommended options; phase P7 confirmed. #77 (owner's lab finding): both cards show the own boat's position, SOG, COG, heading and whether the position is current, in a line under the map and in details on tapping the boat (§9.7, §9.8). |
| 0.23 | 2026-10-22 | WP24 (#74): anchor card specified, not implemented. New §9.8 (custom card `vigie-anchor-card`: distance against radius, alarm and its reason, a small map with the swing circle and the swing track, controls drop / raise / radius), component C-13, §13 phase P7 (proposed), §2.1 scope line for the dashboard cards. New open decisions OD-34…OD-38 with recommendations. |
| 0.22 | 2026-10-22 | #71: §9.7 tile requests send the page's origin as `Referer` (OpenStreetMap refuses tile requests without one, and Home Assistant's page sends none to other sites); found in the owner's lab with the card v0.1.0-beta.1. |
| 0.21 | 2026-10-22 | WP21–WP23 (#64, #65, #67): traffic card built in `ovander/ha-vigie-card`. §9.7 made precise after the E-08 pre-run: the first view waits for the card to have a size; follow mode pauses while a details popup is open; numbers in the user's locale; the visual editor is Home Assistant's form with Vigie entity pickers. |
| 0.20 | 2026-10-22 | P6 decisions (owner, "following your recommendations") and WP20 (#62). OD-29…OD-33 resolved with the recommended options. §9.2: every `targets` row carries `heading` and `threat` (implemented). |
| 0.19 | 2026-10-22 | WP19 (#60): AIS traffic map card specified, not implemented. New §9.7 (custom card `vigie-traffic-card` in its own repository, data from the `targets` attribute, drawing rules, configuration), component C-12, §13 phase P6, X-13 (Leaflet); `heading` and `threat` planned in the `targets` rows (§9.2). New open decisions OD-29…OD-33 with recommendations. |
| 0.18 | 2026-10-21 | WP18 (#55), after the E-07 pre-run: §9.6 anchor icons (`icons.json`) and a documented map card for the anchor (no clustering, zoom 18), since the built-in card merged the boat and the anchor into one marker. |
| 0.17 | 2026-10-21 | WP17 (#53): anchor watch entities, services and options implemented (§9.6, §11.2). §10.4: the state is kept with Home Assistant's storage helper, written about 1 s after a change, instead of `RestoreEntity` (saved only every 15 min, too slow for a power cut); deleted with the entry; an invalid stored state starts disarmed. §9.6: entity IDs follow the boat name; the distance sensor writes a new anchor point or radius at once. §9.5: the diagnostics download carries the anchor watch without its position. C-11 adds `services.py`. |
| 0.16 | 2026-10-21 | #51: noforeignland tracking contract added as X-12 (`docs/NFL-TRACK-API-001.md`). Owner requirement: positions buffered during an internet outage and sent at recovery (X-12 §8.5, R-1). New OD-28, open: where the buffering producer lives. §2.2 updated. No change to Vigie's behaviour. |
| 0.15 | 2026-10-21 | P5 decisions (owner, "following your recommendations") and WP16 (#49). OD-21…OD-26 resolved with the recommended options. New OD-27, resolved: sharing the boat's track online is done by Home Assistant from `device_tracker.<boat>`, never by Vigie (§2.2). §8.4: a radius change restarts the drag timer; a position that returns outside keeps the `no_position` alarm on until the boat is inside or the drag alarm takes over. `anchor.py` implemented (C-11). |
| 0.14 | 2026-10-21 | WP15 (#47): anchor watch specified, not implemented. New §8.4 (logic, pure module `anchor.py`, C-11), §9.6 (entities and services), §10.4 (restart), §11.2 options `anchor_confirm` and `anchor_position_timeout`, §13 phase P5, §2.1 scope line. New open decisions OD-21…OD-26 with recommendations. |
| 0.13 | 2026-09-28 | #41: §9 — every attribute has a translated label; enumerated attribute values (`nav_status`, `position_source`, `ship_type`) are translated; the own-boat tracker has translation key `position`. |
| 0.12 | 2026-09-27 | WP13 (#36): static data on the entities (§9.2, §9.3, §9.4): ship type (translated category and code), call sign, IMO, length, beam, draught, destination on the closest target/threat sensors, `collision_risk` and the watch-list trackers; ship type and length in the `targets` list; static data that changes is written at once. |
| 0.11 | 2026-09-27 | WP12 (#34): §9.4 static store implemented; the hub delivers static reports separately (§6) and counts them (`ais_static`, §9.5); names from static data are preferred wherever a target's name is shown. |
| 0.10 | 2026-09-27 | P3 decisions and WP11 (#32). New OD-17, resolved: ship type as code plus category key. New OD-18, resolved: static data kept 30 min after its last report, at most 2 000 MMSIs. New OD-19, resolved: built-in map card configuration (own boat, watched targets); a custom card is left for after v1. New OD-20, resolved: fields name, call sign, IMO, ship type, length, beam, draught, destination (no ETA, no EPFD). §7.3 extended to types 5 and 24 and the static fields of type 19; §9.4 static data; §13 P3 exit criterion. |
| 0.9 | 2026-09-27 | WP9 (#27): §9.3 watched targets made precise (device per MMSI linked to the boat, attributes, availability, removal); §11.2 `watch_list` implemented. |
| 0.8 | 2026-09-27 | WP8 (#25): §9.2 traffic entities made precise (units, suggested nmi, state classes, attributes); CPA/TCPA in the `targets` list; §11.2 P2 threat options implemented. |
| 0.7 | 2026-09-27 | P2 decisions and WP7 (#23). OD-04 resolved: aggregate sensor + watch-list trackers + threat entities, no `geo_location`. New OD-15, resolved: `collision_risk` anti-flapping latch (§8.2). New OD-16, resolved: dead-reckon own boat and targets to now before CPA/TCPA (§8.1, §8.3). §8.1 made precise (local plane, ‖V‖ threshold 0.1 kn, diverging targets report TCPA < 0 and no CPA); §8.2 stationary exclusion applies to Class A only; §9.2 `collision_risk` unavailable without own position. |
| 0.6 | 2026-09-27 | WP5 (#15): §9.2 — distances in `sensor.ais_targets` follow the list rebuild (≤ 5 s); §9.5 — `diagnostics.py` also exports GPS rejects, internal errors and reconnects. No change of scope. |
| 0.5 | 2026-09-27 | P1 decisions (issue #3). OD-03 resolved: own GPS parsers. OD-06 resolved: minimum HA 2026.2.0. OD-07 resolved: GPS first, VDO fallback, `include_own_vdo` option. OD-10 resolved: angle entities without device class, state class `measurement_angle`. OD-12 resolved: external replay tool, no file source in the integration. Pure domain modules `state.py`, `geo.py` and a HA-free `hub.py` (§5); framing limits in `sentence.py` (§7.1); availability on disconnect and stale GPS clarified (§9.2, §9.5, §10.1); dead-band semantics, 5 m position dead-band (§10.2); config flow details (§11.1); P1 options incl. two expiry values and optional `own_mmsi` (§11.2); P0 test count corrected to 39. OD-13 and OD-14 stay open (need X-09, issue #2). |
| 0.4 | 2026-09-27 | OD-01 resolved: project named **Vigie**, domain `vigie`, repository `ha-vigie`. OD-11 resolved: Apache-2.0. Repository bootstrap delivered (X-11): skeleton integration, CI, docs; AIS decoder moved to `custom_components/vigie/nmea/` with injectable clock (TEST-001 TP-05). |
| 0.3 | 2026-09-27 | Test protocol split into companion document HA-SAIL-TEST-001 (X-10); §12 test bullet now points to it. No functional change. |
| 0.2 | 2026-09-27 | OD-02 resolved: a single serial port connected to the AIS receiver, which is the only data source (own position/speed included). Consequences: single-port design; own-boat data from the receiver's GPS sentences and/or `!AIVDO`; wind/depth/STW sensors and the true-wind/VMG layer removed from v1 (no source); traffic awareness (CPA/TCPA) promoted to v1 core value; OD-08 withdrawn; new OD-13 (receiver type), OD-14 (baud rate); new X-09 (raw capture). |
| 0.1 | 2026-09-27 | Initial draft. Architecture option 3 (clean-room integration) selected; AIS decoder (C-03) delivered and tested; smart0183serial excluded (§3). |

---

## 1. Purpose

Provide a Home Assistant custom integration that reads the NMEA 0183 output of the boat's **AIS receiver** over one serial port and turns it into meaningful, typed Home Assistant entities: own-boat position and motion, surrounding AIS traffic, and collision-risk indicators (CPA/TCPA).

The integration must run standalone on a boat-mounted Home Assistant instance (typically Raspberry Pi, HA OS) with no internet connection.

## 2. Scope

### 2.1 In scope (v1)

- One serial NMEA 0183 input: the AIS receiver (USB or RS-422 adapter).
- Checksum-validated parsing of the GPS sentences emitted by the receiver's internal GNSS (§7.2).
- AIS decoding of `!xxVDM` (other vessels) and `!xxVDO` (own ship, if emitted) position reports: Class A (types 1, 2, 3) and Class B (types 18, 19) (§7.3).
- Own-boat entities: position, SOG, COG, heading when available, GNSS health.
- AIS target table with expiry; aggregate traffic sensor; opt-in tracking of selected MMSIs.
- CPA/TCPA computation for each target and a closest-threat alert (§8).
- UI configuration (config flow + options flow), installable from Home Assistant's Marketplace (2026.11 and later) or HACS (before).
- Anchor watch on own position: swing radius, drag and position-loss alarm (§8.4, §9.6). Phase P5 (OD-21, resolved v0.15).
- Dashboard cards, in a separate repository: the AIS traffic map (§9.7, P6) and the anchor card (§9.8, P7; OD-34, OD-38 resolved v0.24), and a ready-made dashboard with both (§9.9, OD-40).
- Sharing the boat's track on noforeignland, with outage buffering, by a separate integration in its own repository (§9.10, P8; OD-28 resolved v0.29). Vigie itself stays offline.

### 2.2 Out of scope (v1)

- Wind, depth, water speed and temperature sensors, and derived sailing performance (true wind, VMG, polars): **no source on board** (§3.3). The architecture keeps room for them (§13, P4).
- Navigation / charting (OpenCPN covers this).
- Transmitting NMEA or AIS (read-only integration).
- Multiple ports, TCP/UDP input, NMEA 2000.
- Cloud services of any kind. Sharing the boat's track online (for example with friends and family on a tracking site) is done by Home Assistant itself, from `device_tracker.<boat>`, Vigie opens no connection (OD-27). Positions logged during an internet outage are buffered and sent when it recovers (X-12 §8.5, R-1), by the separate uploader of §9.10 (OD-28, resolved v0.29), not by Vigie.

## 3. Context and constraints

### 3.1 Why not extend ha-smart0183serial

Analysis of `SmartBoatInnovations/ha-smart0183serial` (last commit 2025-12-21) — see X-03:

1. **License.** The repository is under a proprietary "Smart Boat Innovations License" forbidding copying, modification, distribution and commercial use. Forking is not permitted.
2. **AIS is discarded.** `sensor.py` rejects every line not starting with `$` (line 334); `!AIVDM` is never processed. For a setup whose only source is an AIS receiver, this discards the main payload.
3. **Serial port exclusivity.** Only one process can own the port, so a companion integration cannot read the raw stream alongside it.
4. **Design limits.** No checksum validation (last field skipped), one sensor per positional field (`RMC_7`…), `state_class: measurement` applied to text fields, legacy `state`/`unit_of_measurement` properties, no coordinator, undeclared `serial_asyncio_fast` requirement.

**Decision:** clean-room implementation (option 3). No code, structure or data file (including `Smart0183serial.json`) from that repository may be copied. smart0183serial must be removed from the boat's HA instance before this integration is installed (same port).

### 3.2 Platform constraints

- Home Assistant core: Python 3.13+, single asyncio event loop. No blocking I/O on the loop.
- Target install: HA OS on Raspberry Pi 4/5 on board, 12 V supply, possibly intermittent power.
- AIS receivers typically output at 38 400 baud (OD-14). AIS traffic arrives in bursts of tens of sentences per second in busy waters; GPS sentences at about 1 Hz.
- The HA recorder (SQLite on SD card) must not be flooded by high-rate state changes (§10.2).

### 3.3 Data source

The AIS receiver is the **only** device on the serial connection and the only data source. Evidence and consequences:

- Position and speed were already visible through smart0183serial, which only processes `$` lines. The receiver therefore emits **GPS sentences** (`$GPRMC`/`$GNRMC` and similar) from its internal GNSS. This is the baseline own-boat source.
- If the unit is a Class B **transponder** (rather than a receive-only receiver), it may also emit `!AIVDO` own-ship reports. These are a secondary source (OD-13).
- Heading: only available if the unit receives or computes it (VDO heading field, `HDT`). Most small-boat setups report heading as not available (511); the design treats heading as optional.
- There is no wind, depth or log instrument. Any sensor depending on them is out of v1 scope.

The exact sentence set will be confirmed from a raw capture of the port (X-09), which also becomes the primary test fixture.

## 4. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-01 | No corrupted value reaches an entity: checksum and length validation on every sentence. |
| NFR-02 | Protocol layer (`nmea/`) has zero Home Assistant imports and is unit-testable in isolation. |
| NFR-03 | Transport survives disconnection (USB unplug, power dip) with automatic reconnect and backoff. |
| NFR-04 | Entity state writes throttled to ≤ 1 Hz per entity by default (configurable). |
| NFR-05 | Missing data surfaces as `unavailable` after a configurable staleness timeout, never as a frozen value. |
| NFR-06 | Unique IDs scoped to the config entry, so renames and reinstalls are safe. |
| NFR-07 | Integration load/unload/reload leaves no dangling tasks or open ports. |
| NFR-08 | Test coverage of the protocol layer ≥ 90 %, including real-world malformed samples from X-09. |
| NFR-09 | AIS bursts (≥ 50 sentences/s) are processed without backlog or event-loop stalls. |

## 5. Architecture

### 5.1 Layered view

```
┌──────────────────────────────────────────────────────────────┐
│ Entities         sensor · device_tracker · binary_sensor      │  HA presentation
├──────────────────────────────────────────────────────────────┤
│ Traffic logic    traffic.py (CPA/TCPA, closest threat)        │  derived domain logic
├──────────────────────────────────────────────────────────────┤
│ Coordinator      coordinator.py (HA) · state.py · geo.py (pure)│  single source of truth
├──────────────────────────────────────────────────────────────┤
│ Protocol         nmea/sentence.py · parsers.py · ais_decoder  │  pure Python, no HA
├──────────────────────────────────────────────────────────────┤
│ Transport        hub.py (one serial reader, line framing)     │  asyncio I/O, no HA
└──────────────────────────────────────────────────────────────┘
```

Dependency rule: each layer depends only on the layer below it. Entities never parse NMEA; the traffic logic never sees sentence names.

Pure-Python modules (no `homeassistant` import, `mypy --strict`, covered by the NFR-02 check and the coverage gate): `nmea/`, `state.py`, `geo.py`, `hub.py`, `traffic.py`. The domain logic of the coordinator lives in `state.py` so it can be unit-tested; `coordinator.py` is a thin Home Assistant wrapper. `hub.py` depends only on asyncio and `pyserial-asyncio-fast`; the transport is injected, so tests use a fake transport (v0.5).

### 5.2 Component map

| ID | Component | File | Responsibility |
|---|---|---|---|
| C-01 | Transport hub | `hub.py` | Own the serial port (injected transport); read and frame lines; route `$…` to C-02, `!…` to C-03 (checksum pre-checked with C-02 so checksum errors are counted apart from AIS rejects); reconnect; diagnostics counters; 5 s probe for the config flow. No HA import. |
| C-02 | GPS sentence parsers | `nmea/sentence.py`, `nmea/parsers.py` | Checksum, field split, talker ID; typed decoding of §7.2 sentences. |
| C-03 | AIS decoder | `nmea/ais_decoder.py` | Delivered (X-02). Types 1/2/3/18/19, fragment reassembly, tag blocks, VDO flag. |
| C-04 | Coordinator | `state.py` (pure), `coordinator.py` (HA) | `state.py`: `OwnBoatState` (per-field value/timestamp/source, arbitration §7.4), `AisTargetTable` (§9.4), `WriteGate` (throttle and dead-band, §10.2), injectable clock. `coordinator.py`: owns hub and state, runs the update tick, pushes updates to entities. |
| C-05 | Traffic logic | `geo.py`, `traffic.py` | `geo.py` (P1): distance and bearing. `traffic.py` (P2): CPA/TCPA per target, closest-threat selection (§8). |
| C-06 | Config flow | `config_flow.py` | Setup and options UI (§11). |
| C-07 | Sensors | `sensor.py`, `binary_sensor.py` | Own-boat measurements, traffic summary, alert (§9). |
| C-08 | Trackers | `device_tracker.py` | Own boat position; watched AIS targets (§9.3). |
| C-10 | Entity base | `entity.py` | Shared device info, unique IDs and availability rule for all entities. |
| C-09 | Diagnostics | `sensor.py`, `diagnostics.py` | Health counters; HA diagnostics download. |
| C-11 | Anchor watch (P5) | `anchor.py` (pure), `switch.py`, `number.py`, `services.py`, `services.yaml` | Anchor point, swing radius, drag and position-loss alarm (§8.4); entities and services (§9.6). `anchor.py` has no HA import. |
| C-12 | AIS traffic map card (P6) | separate repository `ha-vigie-card` (TypeScript, Lit, Leaflet) | Lovelace card drawing the own boat, every target of the `targets` list, threats with their CPA point, range rings and the anchor (§9.7). Reads Home Assistant states only; no code in this repository apart from the `targets` fields (WP20). |
| C-13 | Anchor card (P7) | `vigie-anchor-card`, in `ha-vigie-card` next to C-12, in the same JavaScript file (OD-34) | Lovelace card for the anchor watch in the cockpit: distance against radius, alarm and its reason, swing circle and swing track, controls drop / raise / radius (§9.8). No code in this repository: it uses the entities and services of §9.6 as they are. |
| C-14 | Vigie dashboard (P7, OD-40) | dashboard strategy `custom:vigie` in `ha-vigie-card`, in the same JavaScript file as C-12 and C-13 | Builds a dashboard (or one view) with C-12 and C-13 for each Vigie boat, from Home Assistant's entity registry (§9.9). Reads `hass` only; no code in this repository. |
| C-15 | noforeignland track uploader (P8, OD-28) | separate repository `ha-noforeignland`, Home Assistant integration `noforeignland` (HACS *Integration*) | Logs the positions of a chosen `device_tracker` (Vigie's boat by default), keeps them through restarts and internet outages, and sends them to noforeignland (X-12, §9.10). The only part of the project that opens an outbound connection; Vigie makes none. |

### 5.3 File layout

```
custom_components/vigie/
├── manifest.json
├── __init__.py
├── config_flow.py
├── const.py
├── hub.py              # pure asyncio, no HA
├── coordinator.py      # HA wrapper around state.py
├── state.py            # pure: OwnBoatState, AisTargetTable, WriteGate
├── geo.py              # pure: distance, bearing
├── traffic.py          # pure (P2)
├── anchor.py           # pure (P5): anchor watch
├── entity.py
├── sensor.py
├── binary_sensor.py
├── device_tracker.py
├── switch.py           # P5: anchor watch on/off
├── number.py           # P5: anchor radius
├── services.py         # P5: drop_anchor, raise_anchor
├── services.yaml
├── diagnostics.py
├── strings.json
├── translations/{en,fr}.json
└── nmea/
    ├── __init__.py
    ├── sentence.py
    ├── parsers.py
    └── ais_decoder.py
tests/
├── fixtures/        # D-04 malformed corpus, D-08 burst, raw captures (X-09)
├── nmea/            # pure-Python tests, no HA fixture
├── domain/          # pure-Python tests of state.py, geo.py, traffic.py
├── transport/       # hub tests with the fake transport, no HA fixture
├── integration/     # pytest-homeassistant-custom-component
└── tools/           # scenario.py, replay.py, capture.py (TEST §6)
```

## 6. Data flow

1. C-01 reads bytes, frames lines on `\r\n`, discards over-long or non-ASCII lines (limits in §7.1). A partial line pending at disconnect is discarded.
2. Routing by first character: `$` → C-02, `!` → C-03, `\` → strip tag block then re-route, anything else → counted as ignored.
3. Parsers return typed records or `None`; rejects are counted, never raised to the loop.
4. C-04 routes records:
   - GPS records and `VDO` reports → `OwnBoatState` (per-field timestamp and source).
   - `VDM` reports → `AisTargetTable` upsert.
   - Static reports (types 5, 24, and the static part of type 19) → `AisStaticStore` (§9.4); own-ship ones and the own MMSI are refused.
5. C-05 recomputes CPA/TCPA for affected targets whenever own state or a target changes. From P5, C-11 checks the anchor watch against own position at every tick (§8.4).
6. C-04 notifies entities, each throttled per NFR-04 (§10.2). A connection change is pushed immediately, without waiting for the next tick.

Reading runs as one long-lived task created in `async_setup_entry` and cancelled in `async_unload_entry`. No polling: `iot_class: local_push`, entities have `should_poll = False`.

## 7. Protocol layer

### 7.1 Common sentence handling (C-02)

- Framing (`check_frame()` in `sentence.py`, called by C-01): printable ASCII only; at most 82 characters, `$`/`!` to checksum inclusive, measured after stripping any NMEA 4.0 tag block. The hub also caps its receive buffer (1 KiB) so a line with no terminator cannot grow without bound. Rejects are counted as framing errors.
- Checksum: XOR of all characters between `$`/`!` and `*`, compared to the two hex digits (upper or lower case). Missing or wrong checksum → reject.
- Talker ID is not significant for routing: `GPRMC`, `GNRMC`, `AIRMC` all decode as RMC; the talker is kept as metadata.
- Empty fields → `None`, never `0`.
- Sentences outside §7.2 (including proprietary `$P…`) are counted and ignored.
- GPS parsing uses our own parsers for the five §7.2 sentences, no third-party dependency (OD-03, resolved v0.5).

### 7.2 Supported GPS sentences (v1)

Final list to be confirmed against X-09.

| Sentence | Content | OwnBoatState fields |
|---|---|---|
| RMC | Position, SOG, COG, UTC date/time, status, magnetic variation | `position`, `sog`, `cog`, `utc`, `variation` |
| GGA | Position, fix quality, satellites, HDOP | `position`, `fix_quality`, `satellites`, `hdop` |
| VTG | COG true, SOG | `cog`, `sog` |
| GSA | Fix mode (2D/3D), DOP | `fix_mode`, `pdop` |
| HDT | True heading (if present) | `heading` |

RMC with status `V` (void) is not applied to position/SOG/COG. GGA with fix quality 0 produces no position. RMC two-digit years map to 20yy. Outputs are frozen dataclasses (`Rmc`, `Gga`, `Vtg`, `Gsa`, `Hdt`) with the units of CLAUDE.md (knots, degrees, decimal degrees N/E positive, variation E positive).

### 7.3 AIS (C-03)

Implemented and delivered as `ais_decoder.py` (X-02). Summary:

- Accepts any talker (`!AI`, `!AB`, `!BS`…) with `VDM` (other vessels) or `VDO` (own ship, flagged `own_ship`).
- Validates checksum and minimum payload length per type (168 bits for 1/2/3/18, 312 for 19), per the spec's warning that about 0.3 % of checksum-valid messages have wrong lengths (X-01).
- Reassembles multi-fragment messages by (talker, channel, sequence ID) with a 5 s timeout.
- Maps "not available" sentinels (lon 181°, lat 91°, SOG 1023, COG 3600, heading 511) to `None`.
- Output: `VesselPosition(mmsi, ais_class, msg_type, latitude, longitude, sog_knots, cog_deg, heading_deg, nav_status, name, own_ship, channel, received_at)`.
- Test suite: 39 tests (38 decoder tests and the NFR-02 import check), including 500 fuzzed messages per type compared against pyais (MIT, test-only dependency).
- Static data (P3, WP11): type 5 (Class A static and voyage data; 424 bits, accepted from 420 bits because many transmitters send 420 or 422), type 24 part A (name, ≥ 160 bits) and part B (ship type, call sign, dimensions, ≥ 168 bits; an auxiliary craft, MMSI 98xxxxxxx, sends its mothership's MMSI instead of dimensions), and the static fields of type 19. Output: `VesselStatic(mmsi, ais_class, msg_type, part, name, callsign, imo, ship_type, to_bow, to_stern, to_port, to_starboard, draught_m, destination, mothership_mmsi, own_ship, channel, received_at)` with `length_m` and `beam_m`; a type 19 `VesselPosition` carries its `static` part. Not available: IMO 0, ship type 0, draught 0, empty text → `None`; a dimension of 0 is kept, and length or beam is `None` only when both of its parts are 0. Type 24 parts 2 and 3 are not defined and are ignored. ETA and EPFD are not decoded (OD-20).
- Ship types are exposed as the ITU code and a category key (OD-17): `wing_in_ground` (20–29), `fishing` (30), `towing` (31, 32), `dredging` (33), `diving` (34), `military` (35), `sailing` (36), `pleasure_craft` (37), `high_speed` (40–49), `pilot` (50), `search_and_rescue` (51), `tug` (52), `port_tender` (53), `law_enforcement` (55), `medical` (58), `passenger` (60–69), `cargo` (70–79), `tanker` (80–89), `other` (every other code).
- The P0 decoder is reused and extended. The hub validates the checksum of `!` lines with C-02 before feeding the decoder, so `checksum_errors` and `ais_rejected` are counted separately (§9.5).

### 7.4 Own-boat source arbitration

When both GPS sentences and `VDO` are present, GPS sentences are preferred (higher rate, fix quality available); `VDO` is used only when GPS data is stale (older than the staleness timeout, §10.1). Arbitration is per field: GPS and VDO values are stored separately with their timestamps. The active position source is exposed as the `own_position_source` diagnostic sensor and as a tracker attribute. Heading is taken from `HDT` first, then `VDO` heading when not 511, else unavailable.

The option `include_own_vdo` (default on) disables VDO entirely; no other priority setting is offered (OD-07, resolved v0.5).

The own MMSI, used to keep the boat out of the target table (§9.4), is learned from `VDO` reports or set with the optional `own_mmsi` option (§11.2). With neither, no MMSI is excluded; a receive-only unit does not receive its own transmissions.

The design is neutral to OD-13: every path works with VDO present or absent.

## 8. Traffic logic (C-05)

### 8.1 Relative geometry

For each target with valid position, SOG and COG, and a valid own position/SOG/COG:

- Both vessels are first dead-reckoned from the time of their last report to now, along their SOG/COG (OD-16, resolved v0.7). A Class B target reporting every 3 min at 10 kn would otherwise be up to 0.5 NM behind its true position. Without SOG/COG a position is used as reported.
- Distance and bearing from own boat (haversine; flat-earth approximation acceptable below 20 NM).
- Positions projected to a local east/north plane in nautical miles around own position (equirectangular, cosine of the mean latitude; longitudes wrapped across 180°).
- Relative position `P = target − own`, relative velocity `V = v_target − v_own` (velocities from SOG/COG).
- `TCPA = −(P·V) / |V|²`. If `|V|` < 0.1 kn, TCPA is undefined (`None`) and CPA = current distance.
- `CPA = |P + V·TCPA|`, reported for TCPA ≥ 0 only. A diverging target (TCPA < 0) reports its negative TCPA and no CPA, and is "no risk".
- Without a position for either vessel there is no result; without SOG/COG for either, distance and bearing only (CPA/TCPA `None`).

### 8.2 Threat classification

A target is a **threat** when `CPA < cpa_threshold` (default 0.5 NM) and `0 ≤ TCPA < tcpa_threshold` (default 15 min). Targets with nav status `moored` or `at_anchor` and SOG < 0.5 kn are excluded from threats by default (option). Class B reports carry no nav status, so Class B targets are never excluded. Thresholds are configurable (§11.2).

The most urgent threat is the one with the smallest TCPA, then the smallest CPA.

`collision_risk` follows the threats with an anti-flapping latch (OD-15, resolved v0.7): it turns on as soon as one threat exists; once on, it stays on until no threat has been seen for 60 s, except that it clears at once when every target that was a threat during the episode has passed its CPA (TCPA < 0). One risk episode therefore triggers an automation once, even when a CPA or TCPA hovers around its threshold.

### 8.3 Limits

CPA/TCPA assume straight-line constant-speed motion from the last report (both vessels are dead-reckoned to now, §8.1). Class B targets report every 30 s to 3 min, so their predictions are coarser; the report age is exposed so the user can judge. This is an aid, not a collision-avoidance system (documented in the README).

### 8.4 Anchor watch (C-11, P5)

Decisions OD-21…OD-26 resolved v0.15. The logic (`anchor.py`) is implemented in WP16 (#49); the entities, services and restore (§9.6, §10.4) in WP17 (#53).

The anchor watch uses own position only (RMC/GGA, VDO fallback, §7.4). It needs no new source and no AIS target. Logic lives in the pure module `anchor.py` (no HA import, NFR-02; mypy strict, coverage gate), driven by the coordinator tick with the injectable clock.

**State.** Disarmed, or armed with: anchor point (latitude, longitude), radius (m), arming time, maximum distance seen since arming, and the alarm (off, or on with a reason).

**Arming ("drop anchor").** The anchor point is the own position at arming (OD-25). A service call may give an explicit latitude and longitude instead, for example the position where the anchor was actually let go, read on the chartplotter. Arming without a valid own position and without explicit coordinates is refused. There is no bow-to-antenna offset: the radius absorbs it. Arming again re-drops the anchor: new point, maximum distance reset, alarm cleared.

**Distance.** At each tick, distance and bearing from the boat to the anchor point with `geo.py` (haversine). The raw own position is used, not the 5 m dead-banded tracker state (§10.2), and it is not dead-reckoned: at anchor SOG is mostly GPS noise.

**Drag alarm.** The boat is *outside* when distance > radius. The alarm turns on with reason `drag` once the boat has been outside continuously for `anchor_confirm` (default 20 s, OD-25). Returning inside before that resets the timer. GPS noise (±5–10 m) and swinging therefore do not raise it while the radius leaves a margin. At the anchor point itself (distance < 1 cm) the bearing is `None`. A drag alarm latches (OD-23): it stays on when the boat comes back inside, until the watch is disarmed or the anchor is re-dropped. Changing the radius while armed applies at once and restarts the drag timer (the boat must then be outside the new radius for `anchor_confirm`); it does not clear a latched alarm.

**Position-loss alarm.** While armed, when no own position has been received for `anchor_position_timeout` (default 60 s, OD-24), the alarm turns on with reason `no_position`. A port disconnect counts the same. This alarm clears by itself when a position returns and the boat is inside. If the position returns outside, the alarm stays on (`no_position`) and the drag timer starts; after `anchor_confirm` outside it becomes a latched `drag` alarm. A position whose fix is older than the timeout counts as no position. The watch must never stay silent because its input is gone.

**Recentering (OD-39, v0.27).** An armed watch's anchor point can be moved to where the anchor really is (the boat had dropped back before the watch was armed): the radius and the arming time are kept, the largest distance restarts from the new point (the only one it is measured from), and so does the drag timer. Refused when disarmed or while an alarm is on, so a recentering never clears a drag alarm: re-dropping the anchor does that, deliberately.

**Clean room (§3.1).** `ha-smart-anchor` (X-06) is prior art only: nothing is read from it or reused.

**Limits.** An aid, not a substitute for an anchor watch kept by the crew (README, as §8.3). The alarm is only as fast as the confirmation time plus one tick. The receiver's GNSS antenna position defines the boat's position.

## 9. Entity model

All entities belong to one HA device per config entry ("the boat"), except watched AIS targets, which get one device each. `has_entity_name = True`, translation keys, entry-scoped unique IDs (`{entry_id}_{key}`). Every attribute has a translated label, and attributes whose values are keys (`nav_status`, `position_source`, `ship_type`) have translated values; the trackers carry a translation key for this while their name comes from their device.

### 9.1 Own-boat sensors

| Key | Name | device_class | Native unit | state_class |
|---|---|---|---|---|
| `sog` | Speed over ground | speed | kn | measurement |
| `cog` | Course over ground | — | ° | measurement_angle |
| `heading` | Heading (true), optional | — | ° | measurement_angle |
| `latitude`, `longitude` | Own position, decimal degrees N/E positive, six decimals (v0.36, #111) | — | ° | — (a position has no meaningful statistics) |
| `position_dm` | Own position as text, degrees and minutes to three decimals with the hemisphere, as on a chartplotter: `43° 30.000′ N 7° 15.500′ E` (point as decimal separator in every language; entity `sensor.<boat>_position`) (v0.38) | — | — | — |
| `fix_quality` | GNSS fix | enum | — | — (diagnostic) |
| `satellites` | Satellites in use | — | — | measurement (diagnostic) |
| `hdop` | Horizontal dilution | — | — | measurement (diagnostic) |

`device_tracker.<boat>` exposes own position (GPS source type) with SOG, COG, heading and position-source attributes. `latitude` and `longitude` give the same position as two sensors, for cards and automations that read states, not attributes; written with the tracker's dead-band (about 5 m, 0.00005° per coordinate) and unavailable when the tracker is.

Angles (OD-10, resolved v0.5): verified in HA 2026.2.3, state class `measurement_angle` exists and requires the unit `°`; the only angle device class, `wind_direction`, does not describe COG or heading, so no device class is set. Long-term statistics then use circular means.

Speed: HA does not convert knots automatically under either the metric or the US unit system. The native unit stays kn; a display unit chosen per entity (km/h, mph, m/s) is converted by HA.

### 9.2 Traffic sensors

| Entity | Content |
|---|---|
| `sensor.ais_targets` | Count of live targets. Attribute `targets`: compact list (MMSI, name, class, lat, lon, SOG, COG, distance, CPA, TCPA, age, and from P3 ship type category and length), capped at the 50 nearest (OD-04). From P6 (WP20) each entry also carries `heading` (true heading, `None` when not reported) and `threat` (true when the target is a threat under §8.2 with the configured thresholds and stationary exclusion; false while own position is unknown) (§9.7, OD-31). Each entry carries `cpa_nm` and `tcpa_min` from the traffic logic (§8.1; `None` when undefined or diverging); distance comes from `geo.py`. The attribute is excluded from the recorder (`_unrecorded_attributes`). The count stays available when own position is unavailable: from the next rebuild of the list (≤ 5 s) distances are `None` and the list is ordered by report age. |
| `sensor.closest_target_distance` | Distance to the nearest target, dead-reckoned to now (device_class distance, native and suggested unit nmi — HA's metric system would otherwise show km —, state_class measurement, dead-band 0.01 NM). Attributes: MMSI, name, bearing, and the target's static data (§9.4). Unavailable without own position or without targets. |
| `sensor.closest_threat_cpa` / `_tcpa` | CPA (nmi, suggested nmi, dead-band 0.01 NM) and TCPA (min, device_class duration, dead-band 0.1 min) of the most urgent threat (§8.2); no state_class, since the underlying target changes. Attributes: MMSI, name, distance, bearing, CPA, TCPA, and the target's static data (§9.4). Unavailable when there is no threat or no own position. A change of target, or of its static data, is always written. |
| `binary_sensor.collision_risk` | On while at least one threat exists, with the anti-flapping latch of §8.2 (device_class safety). **Unavailable** when own position is unavailable: "off" would wrongly reassure. Attributes: `threat_count`, and MMSI, name, `cpa_nm`, `tcpa_min` (v0.34; not recorded: the CPA and TCPA sensors keep the history) and static data (§9.4) of the most urgent threat. Designed to drive automations (notification, buzzer, lights); trigger on `to: "on"`. |

**Phone alerts (WP33, v0.33).** Two blueprints in `blueprints/automation/vigie/`, imported with a button from the README: `collision_alert.yaml` (on `binary_sensor.collision_risk` → `on`: the most urgent target's name or MMSI, its CPA and TCPA) and `anchor_alarm.yaml` (on `binary_sensor.anchor_alarm` → `on`: *Dragging* with the distance against the radius, or *Position lost*). Inputs: the Vigie sensor, the phone (companion app device; its `notify.mobile_app_<device>` action) and a critical alert (on by default). The message reads only the triggering sensor's attributes (v0.34): entity IDs come from the names in Home Assistant's language, or the user's, so finding the boat's other sensors by entity ID failed outside English (#105). No `from: "off"` (the sensor is unavailable until a position is known). The README automations stay as the manual alternative. Blueprints are files for Home Assistant's automation engine, not code of the integration: Vigie still sends nothing itself.

### 9.3 Watched targets

`device_tracker.ais_<mmsi>` exists only for MMSIs in the user's watch list (options flow), for example friends' boats or a tender. Never auto-created for every target.

- Each watched MMSI gets its own device, named "AIS <mmsi>" and linked to the boat's device (`via_device`); unique ID `{entry_id}_ais_<mmsi>`.
- State: the target's last reported position (GPS source type, 5 m dead-band). Attributes: MMSI, name, class, SOG, COG, heading, nav status, report age, static data (§9.4), and — when own position is known — distance, bearing, CPA and TCPA (§8.1). Written on a 5 m move or when its static data changes.
- Unavailable while the target is not in the table: not heard yet, or expired (§9.4). A stale position is never shown (NFR-05). Its availability does not depend on own position.
- Removing an MMSI from the list removes its entity and its device when the entry reloads.

### 9.4 AIS target table

Keyed by MMSI. An entry expires after a timeout (options `expiry_class_a`, default 10 min, and `expiry_class_b`, default 15 min, the latter also applied to Class A targets with nav status `at_anchor` or `moored`). Own-ship `VDO` reports and reports from the own MMSI (§7.4) never enter the table. Names are filled from type 19, and from types 5 and 24 from P3; a known name is kept when later reports carry none.

Static data (§7.3) is kept per MMSI apart from the positions and merged into a target when it is read, so data that arrives before the first position report, or a target that expires and returns, keeps its name and type. Type 24 parts A and B are merged field by field. An MMSI's static data is dropped 30 min after its last static report, and at most 2 000 MMSIs are kept, the oldest dropped first (OD-18). Exposed fields: name, call sign, IMO, ship type (code and category), length, beam, draught and destination (OD-20). Wherever a target's name is shown, the static store's name comes first, then the last name a position report (type 19) carried. On the entities, static data is the attributes `ship_type` (category key of §7.3, translated in the UI), `ship_type_code`, `callsign`, `imo`, `length_m`, `beam_m`, `draught_m` and `destination`, `None` when unknown; the compact `targets` list carries only `ship_type` and `length_m`. Static data is part of what those entities compare before writing, so a name or type that arrives after the position is shown at the next tick.

### 9.5 Diagnostics (entity_category: diagnostic)

`sentences_per_min`, `checksum_errors`, `ais_rejected`, `last_sentence_age`, `own_position_source` (GPS / VDO), and a `connected` binary sensor (device class connectivity). `diagnostics.py` exports config (redacted) and counters for bug reports. From P3 the download also counts static reports (`ais_static`) and the MMSIs held in the static store; from P5 it carries the anchor watch (armed, alarm reason, radius, distance, maximum distance), never the anchor point.

- `checksum_errors` and `ais_rejected` are counters (state class `total_increasing`).
- `sentences_per_min` and `last_sentence_age` change constantly; they are disabled by default and written with a dead-band of 1 unit.
- `connected` and the counters stay available while the port is disconnected, so they can report the outage.
- The diagnostics download also carries the hub's other counters (GPS rejects, framing errors, internal errors, reconnects) and the own-boat fields with their source and age.
- Diagnostics redact the serial port path (by-id paths contain the adapter's serial number), `own_mmsi` and own position.

### 9.6 Anchor watch (P5)

Controls per OD-22 (resolved v0.15); implemented in WP17 (#53). All on the boat's device, translation keys, unique IDs `{entry_id}_{key}`; entity IDs follow the boat's name (`switch.garnet_anchor_watch` for a boat named Garnet).

| Entity | Content |
|---|---|
| `switch.anchor_watch` | On = armed. Turning it on drops the anchor at the current own position with the radius of `number.anchor_radius`; refused (error shown in the UI, stays off) without own position. Turning it off disarms and clears the alarm. Attributes: `anchor_latitude`, `anchor_longitude`, `radius_m`, `armed_at`. Always available. |
| `number.anchor_radius` | Swing radius, m (device_class distance, 10–500, step 5, default 50, OD-25), `entity_category: config`. A change applies at once while armed. Restored after a restart. |
| `binary_sensor.anchor_alarm` | On while the alarm is on (device_class safety). Off when disarmed. Attribute `reason`: `drag` or `no_position` (translated), `None` when off. Attributes `distance_m` (rounded to the metre, written when it moves by 1 m; not recorded, the distance sensor keeps the history) and `radius_m`, `None` when disarmed (v0.34), for the notification. Designed to drive automations (README example; trigger on `to: "on"`). Always available: while armed, a missing position is itself an alarm (§8.4), so "unavailable" is never used to hide one. |
| `sensor.anchor_distance` | Distance from the boat to the anchor point, m (device_class distance, state_class measurement, dead-band 1 m, at most one write per `update_interval`; a new anchor point or radius is written at once). Attributes: `bearing_to_anchor`, `max_distance_m`, `radius_m`, and `latitude`/`longitude` of the anchor point, so the built-in map card can show the anchor. Unavailable when disarmed or without own position. |

Services (registered once for the domain, target a config entry):

- `vigie.drop_anchor`: optional `latitude`, `longitude` (both or none) and `radius` (m). Arms or re-drops (§8.4). With `keep_since: true` (OD-39, v0.27) it recenters an armed watch instead: the point is required, the arming time is kept, the largest distance restarts; refused, with a translated message, when the watch is off or while an alarm is on.
- `vigie.raise_anchor`: disarms and clears the alarm.

Every service field and error has a translated label and description (`strings.json`, `en.json`, `fr.json`). The switch and the distance sensor show an anchor icon, the radius a radius icon (`icons.json`).

Map card: the README documents a built-in map card with the boat and `sensor.<boat>_anchor_distance` (whose `latitude`/`longitude` are the anchor point), with `cluster: false` and `default_zoom: 18`. Without them the card merges the boat and the anchor, metres apart, into one numbered marker (found in the E-07 pre-run).

Phone alert for the anchor alarm: the `anchor_alarm.yaml` blueprint (§9.2, *Phone alerts*).

### 9.7 AIS traffic map card (C-12, P6)

Specified in v0.19. Decisions OD-29…OD-33 resolved v0.20. The Vigie side (`heading` and `threat` in the `targets` rows) is implemented in WP20 (#62); the card itself is built in its own repository (WP21–WP23).

**Purpose.** One map with every AIS target Vigie knows, not only the watch list (§9.3): the built-in map card can only draw entities, and Vigie does not create one entity per target (OD-04). The card is an aid to awareness on a dashboard: who is around, which target is a threat, where the anchor is. It is **not a navigation display**: no chart, no depths, no guarantee of update when the browser sleeps (§2.2, README safety section).

**Where it lives (OD-29).** A Lovelace custom card `custom:vigie-traffic-card`, in its own repository (`ha-vigie-card`, Apache-2.0), installed through HACS as a *Dashboard* (plugin) repository, released and versioned on its own. Vigie itself is unchanged apart from WP20 below: it opens no listener and serves no file (§12).

**Data (OD-31).** The card reads, through the standard `hass` object every card receives, the states it is configured with:

- the own boat: `device_tracker.<boat>` (position; `sog`, `cog`, `heading` attributes);
- the traffic: the `targets` attribute of `sensor.<boat>_ais_targets` (the 50 nearest targets, rebuilt at most every 5 s, §9.2 and §10.2), each row with MMSI, name, class, position, SOG, COG, distance, CPA, TCPA, age, ship type and length;
- optionally `binary_sensor.<boat>_collision_risk` and `sensor.<boat>_anchor_distance` (anchor point and radius, §9.6);
- with `track_hours` (v0.35): Home Assistant's history of `device_tracker.<boat>` for the last `track_hours` (websocket `history/history_during_period`, read only, one request per configuration), then the live updates; it needs the recorder, on by default.

WP20 adds two fields to each `targets` row so that the card applies Vigie's rules instead of re-implementing them: `heading` (true heading when reported) and `threat` (true when the target is a threat under §8.2 with the user's thresholds). The row stays compact and the attribute stays under Home Assistant's size limit (F-PERF-03). No new entity, no new API.

**What the card draws.**

| Element | Rule |
|---|---|
| Own boat | Boat symbol oriented on heading, else COG; COG vector of `vector_minutes` (default 6 min) when SOG ≥ 0.5 kn |
| Targets | Triangle oriented on heading, else COG (circle when neither is known or SOG < 0.5 kn); COG vector of the same length; colour by state: threat red, Class A dark, Class B lighter, stale (age > 3 min) faded |
| Threats | For each `threat` row: a line from the target to its CPA position and a small marker at the CPA point, with CPA (NM) and TCPA (min) in the label |
| Labels | Ship name, else MMSI; shown from a zoom level, always for threats |
| Range rings | 0.5, 1 and 2 NM around the own boat (configurable, can be off) |
| Anchor | When the anchor watch is on: anchor symbol and the swing circle (radius); red when the alarm is on |
| Own track | Option `track_hours` (WP36, #112; 0 = off, the default; at most 24 h): the own boat's positions over the last `track_hours`, a thin line behind the boat; older points drop out; at most 500 points, thinned evenly |
| Details | Tap a target: name, MMSI, ship type, length, SOG, COG, distance, CPA, TCPA, age. Tap the own boat: its position in degrees and minutes and in decimal degrees (`43.501917, 7.250000`: signed, point and six decimals whatever the language, to paste into a charting app or `vigie.drop_anchor`), SOG, COG, heading and the position's state (below) |
| Own boat line | Under the map, always shown (#77): position in degrees and minutes (`43° 30,000′ N 7° 15,000′ E`), SOG, COG, heading (`—` when unknown); *position current* while `device_tracker.<boat>` is available, else *position lost since HH:MM* (the tracker's last change), with the last position the card saw drawn faded |
| View | First view: the outer range ring around the own boat, fitted once the card has a size (Home Assistant lays a card out after its first states); then centred on the own boat (follow mode on by default, off after a manual pan, button to come back, paused while a details popup is open); north-up |

Positions are drawn as received in the list (rebuilt every 5 s); the card does not dead-reckon between rebuilds. Without own position the card shows the targets without distance-based elements and says so; without `sensor.<boat>_ais_targets` it shows a configuration error.

Numbers (CPA, TCPA, speeds, distances, positions) are shown in the user's locale, as Home Assistant does (0,45 NM in French).

**Age of the own position (#77).** Vigie makes the tracker unavailable once the fix is older than the staleness timeout (10 s, NFR-05) and writes it only after a 5 m move (§10.2), so the tracker's update time is not the age of the fix. The cards therefore say *current* or *lost since*, never a number of seconds; a per-second age would need a tracker write every second, against §10.2.

**Configuration** (YAML, or the visual editor: Home Assistant's form with entity pickers limited to Vigie's entities; the YAML keeps only what the user set): `entity` (the `ais_targets` sensor, required), `own` (the boat's tracker, required), `collision_risk`, `anchor` (optional), `vector_minutes`, `rings_nm`, `label_zoom`, `height`, `track_hours` (v0.35), `tiles` and `overlay` (OD-32). Every user-visible string of the card exists in English and French.

**Map engine (OD-30).** Leaflet (BSD-2-Clause, X-13) bundled into the card's single JavaScript file; written in TypeScript with Lit, the framework of Home Assistant's own frontend.

**Base map and offline (OD-32).** OpenStreetMap tiles by default, with a configurable tile URL and an optional OpenSeaMap sea-mark overlay. The boat is online around the clock through Starlink, so tiles normally load; during an outage (no internet) the card still draws the boat, the targets, the vectors and the rings on a plain background; there are no offline tiles in P6. Tile requests (base map and overlay) send the page's origin as `Referer`, never its path: OpenStreetMap's tile usage policy refuses requests without one, and Home Assistant's page sends none to other sites by default (`same-origin`).

**Clean room (§3.1).** No code from other map cards unless permissively licensed and credited; Home Assistant's built-in map card is a reference for behaviour only.

### 9.8 Anchor card (C-13, P7)

Specified in v0.23 (WP24, #74); decisions OD-34…OD-38 resolved v0.24 with the recommended options; built in WP25 (#76) and WP26. Nothing in Vigie changes: the card uses the entities and services of §9.6 as they are.

**Purpose.** One card for the anchor watch, readable at a glance in the cockpit on a phone or tablet, day and night, and usable with wet fingers: is the watch on, how far is the boat from the anchor against the radius, is there an alarm and why, how has the boat swung. Today the watch is used through four entities and the built-in map card (§9.6). Like the watch itself (§8.4), the card is an **aid**: the alert that wakes the crew is the phone notification of the README automation, not the card, which only shows while a screen is on and awake.

**Where it lives (OD-34).** A Lovelace custom card `custom:vigie-anchor-card`: a second card in the `ha-vigie-card` repository and its single JavaScript file, next to the traffic card (C-12): one HACS install, the same Leaflet map, geometry, styles and EN/FR strings, one release.

**Data.** Through the standard `hass` object:

- `switch.<boat>_anchor_watch`: armed or not; `anchor_latitude`, `anchor_longitude`, `radius_m`, `armed_at` (also while the distance is unavailable);
- `sensor.<boat>_anchor_distance`: distance (m), `bearing_to_anchor`, `max_distance_m`, `radius_m`, anchor `latitude`/`longitude`;
- `binary_sensor.<boat>_anchor_alarm`: on/off and `reason` (`drag`, `no_position`);
- `number.<boat>_anchor_radius`: the radius and its limits (10–500 m, step 5);
- `device_tracker.<boat>`: position, `heading`, `cog`, `sog`;
- the swing track: Home Assistant's history of `device_tracker.<boat>` since `armed_at` (websocket `history/history_during_period`, read only), then the live updates (OD-36); it needs the recorder, on by default, to keep the tracker's position.

**What the card shows.**

| Element | Rule |
|---|---|
| Status line | Watch off; *Watching* (inside the radius); *Waiting for position* (amber) while armed without a position, before the 60 s alarm; *Outside the circle* (amber) while outside the radius before the alarm's confirmation delay ends (E-09 pre-run); *Dragging* or *Position lost* when the alarm is on, in red, with the time it started (the alarm's last change). Never the colour of *Watching* while the alarm is on or the position is unknown |
| Distance | Large figures: distance to the anchor against the radius (`32 / 50 m`), and a bar or ring filled to distance / radius, amber from 80 %, red outside; `—` without position |
| Details | Bearing to the anchor, largest distance since the drop, time at anchor (since `armed_at`) |
| Map | North-up, centred on the anchor, zoomed so the swing circle fills the map, and taking in the boat when it is outside the circle (E-09 pre-run); anchor symbol, swing circle (red when the alarm is on), the boat oriented on heading, else COG, and its swing track since the drop (at most the last 6 h, thinned to at most 500 points); same tiles setting as §9.7; with the network cut, everything but the tiles still drawn |
| Watch off | The map centred on the boat, and the control to drop the anchor here |
| Own boat | The own boat line of §9.7 under the map, and the same details on tapping the boat (#77) |

Figures in the user's locale (`32,5 m` in French), as in §9.7; times follow the user's 12/24 h setting in Home Assistant (E-09 pre-run). Large type and high contrast; colours follow the Home Assistant theme (a dark or red night theme is the user's choice in Home Assistant; no theme of its own).

**Controls (OD-35).** The card can arm, disarm and change the radius:

| Control | Effect |
|---|---|
| *Drop anchor here* | `switch.turn_on` on the watch switch: the anchor at the boat's current position, with the current radius (§9.6). Disabled, with the reason, without own position |
| *Raise anchor* | `switch.turn_off`, only after a confirmation in the card (a single tap must never stop the watch); the confirmation names the boat |
| *Drop again here* (WP35, v0.34) | Only while the alarm is *Dragging*: re-drops the anchor without raising it first (§8.4: new point at the boat's position, current radius, alarm cleared, a new swing track). Only after an explicit warning naming the boat, the radius and the distance from the current anchor: "Clear Garnet's drag alarm and centre a new 50 m circle on the boat, 85 m from the current anchor? Only if the anchor holds again." Calls `vigie.drop_anchor` with `config_entry_id` only (found as for recentering). Disabled on *Position lost*, with the reason: there is no position to drop at |
| Radius − / + | `number.set_value` on the radius entity, by its step (5 m), within its limits; the buttons are disabled at the limits. A change applies at once (§8.4: it restarts the drag timer) |

No other service is called: no `vigie.drop_anchor` with typed coordinates (an anchor position from the chartplotter stays in the Actions page or an automation), no notification, no automation. Exceptions: recentering the circle (WP27, OD-39, below) and *Drop again here* (WP35).

**Recentering the circle (OD-39, built in WP27, #81).** The anchor reaches the bottom before the button is pressed, by which time the boat has dropped back: the circle is centred on the boat, not on the anchor. Two buttons under the controls, disabled while the alarm is on:

- *Recenter* (option A): the centre of the circle that best fits the swing track since the drop (least squares, Kåsa) is the anchor. Offered only after 10 min at anchor, with at least 20 track points spanning at least 10 m and covering at least 90° of the circle, a fitted swing radius between 10 m (v0.40; was 3 m) and the watch's radius, and the points on the circle (RMS residual at most 20 % of the radius, v0.40); GPS noise (±3–5 m) around a boat that barely swung covers every angle around itself and fits a circle of a few metres centred on the boat, so it must never pass for a swing (#129); otherwise the card says why (*too soon*, *not enough swing*, *the swing does not fit a circle inside the radius*) and offers to place the anchor by hand.
- *Move the anchor* (option B): the next tap on the map is the anchor.

Either way the proposed circle is drawn dashed on the map and the card asks "Recenter Garnet's circle here? (12 m from the current one)"; only *Recenter* calls Vigie: `vigie.drop_anchor` with `config_entry_id` (found from the switch's device in Home Assistant's registries), `latitude`, `longitude` and `keep_since: true`, nothing else (the fourth call, F-ACARD-10). Vigie then moves the circle, keeps the radius and the arming time, so the swing track and the time at anchor carry on, and restarts the largest distance from the new point (§8.4, §9.6). An alarm, or the watch turned off, ends a recentering in progress.

**Measured swing (v0.41, #131).** Vigie has no chain length: the user sets the watch radius (chain out, boat length, a margin for GPS noise). After a fit (option A) the question also shows the measured swing, the fitted circle's radius, i.e. the distance from the anchor to the GPS antenna (*Measured swing: 32 m*), and offers a second button, *Recenter, radius N m*: N is the swing plus 10 m, rounded up to the radius entity's step and kept within its limits. It sends the same `vigie.drop_anchor` call with `radius` as well (Vigie moves the circle, then applies the radius, §9.6). Not offered when N equals the current radius, nor after *Move the anchor* (option B measures nothing). *Recenter* alone keeps the radius.

**Sound (OD-37).** None. Browsers block sound until the page has been touched, phones and tablets sleep, and the critical phone notification already rings through silent mode; a sound in the card would give a false sense of safety.

**Configuration** (YAML or the visual editor, entity pickers limited to Vigie's entities): `switch` (the watch switch, required); `distance`, `alarm`, `radius` and `own` (derived from the switch's boat name when left out, so a one-line configuration works); `height`, `tiles`, `overlay`, `track_hours` (default 6, 0 for no track). Every user-visible string in English and French.

**Clean room (§3.1).** As §9.7; prior art for anchor alarms (X-06) is a reference for behaviour only.

### 9.9 Vigie dashboard (C-14, P7)

Added in v0.28 (WP28, #87) after the owner's lab finding: installing the cards and configuring them on a dashboard was too hard for a newcomer to Home Assistant. Decision OD-40 (owner): an automatic dashboard rather than a YAML to paste.

**What it is.** A Home Assistant *dashboard strategy* registered by the cards' file (`ll-strategy-dashboard-vigie`): a dashboard whose whole configuration is

```yaml
strategy:
  type: custom:vigie
```

is generated each time it loads. The same file registers the view strategy (`ll-strategy-view-vigie`), so one Vigie view can be added to an existing dashboard (`views: [{title: Boat, strategy: {type: custom:vigie}}]`).

**Finding the boats.** From Home Assistant's entity registry as the frontend has it (`hass.entities`, `hass.devices`): the entities of platform `vigie`, grouped by device, recognised by domain and translation key (`sensor` `ais_targets`, `device_tracker` `position`, `binary_sensor` `collision_risk`, `sensor` `anchor_distance`, `switch` `anchor_watch`, `binary_sensor` `anchor_alarm`, `number` `anchor_radius`), so entity IDs the user renamed still work; watched-target trackers are other devices and are left out. The boat's name is the device's (the user's name for it first). Without the registry, Vigie's default entity IDs (`sensor.<boat>_ais_targets`, `switch.<boat>_anchor_watch`…). Option `boat`: only the boat of that name (case aside, or its view path).

**What it builds.** One *sections* view per boat, in name order, titled with the boat's name: a heading and the traffic map (C-12, §9.7) over two columns, with the boat's targets, tracker, collision risk and anchor distance; a heading and the anchor card (C-13, §9.8) in the third, with each anchor entity given explicitly. On a phone the two stack. A card is left out when the boat lacks its required entities. No Vigie boat (or not the one asked for): one view that says how to set Vigie up, in English or French.

**Limits.** The strategy only reads `hass`: no service call, no request of its own. The generated dashboard is not editable as such; Home Assistant's *Take control* turns it into an ordinary dashboard (no longer generated). Options of the cards themselves (tiles, overlay, heights) keep their defaults until then.

### 9.10 noforeignland track uploader (C-15, P8)

Specified in v0.29 (WP29, #91) after OD-28 was resolved (owner, option b); built in WP30 (#93, ovander/ha-noforeignland#1). Nothing in Vigie changes: the uploader reads the boat's tracker like any other entity.

**Purpose.** Friends and family follow the boat on noforeignland's map (X-12). The track has no gap after an internet outage: positions logged offline are sent when the connection returns (X-12 §8.5, R-1). Power on board is intermittent, so the buffer survives a restart.

**Where it lives (OD-28, OD-41).** A Home Assistant custom integration in its own repository, `ovander/ha-noforeignland`, domain `noforeignland`, shown as *noforeignland tracking*; installed through HACS (category *Integration*) and released on its own. It reads any `device_tracker` with a latitude and longitude, so it is not tied to Vigie. The same engineering rules as Vigie apply (CLAUDE.md): a pure-Python core (sampling, buffer, thinning, chunking, request and response handling) with no `homeassistant` import, `mypy --strict`, coverage ≥ 90 %, translations in English and French. Clean room (§3.1): the reference client `nfl-signalk` (MIT) is a reference for behaviour only.

**Setup (config flow).** One entry per boat:

| Field | Rule |
|---|---|
| Source | A `device_tracker` entity (entity selector); proposes Vigie's own boat tracker when there is one |
| Boat key | The boat's API key from noforeignland's website (X-12 §4.2), obtained by the user; a password field |
| Integration key | The user's own key, obtained from noforeignland (OD-45 as amended v0.39); a password field; **required** while the integration has no built-in key (today), optional otherwise; 8–128 characters without a space (X-12 §4.1 shows UUIDs, but no format is promised). In Reconfigure, an empty field keeps the stored key |

No request is sent during setup: a test send would put a point on the public map. A key is only proved by the first send (status *rejected* otherwise, below). **Whose keys (v0.39, owner):** obtaining both keys from noforeignland is the end user's responsibility, and so is respecting noforeignland's terms, guidelines and rules for their use (keep them private, stay within its fair-use limits, options included); the README and the form say so; the uploader provides neither and never suggests reusing another program's key. **Integration key (OD-45, v0.31):** noforeignland's key identifies the software, not the boat (X-12 §4.1), so it is built into the integration (`protocol.BUILTIN_INTEGRATION_KEY`), as noforeignland's own SignalK plugin ships its key; it is added once noforeignland has issued it and agreed to its publication. Until then setup requires the optional field. Neither the shared key of the SignalK plugin nor any other project's key is used (X-12 OD-8). The boat key and an override stay in the config entry, are never logged and are redacted from diagnostics, which only say which integration key is used (`override`, `built-in` or `none`); sending with no key at all is a rejection.

**Options (OD-43: the reference client's defaults, X-12 §8.1, §8.3, except sending and the stationary point, amended v0.30).**

| Option | Default |
|---|---|
| Sampling period | 60 s |
| Minimum move from the last logged point | 80 m |
| Minimum speed | 1.5 kn |
| Keepalive: one point when none was logged for | 6 h (amended v0.30; the reference client: 24 h) |
| Send every | 60 min (amended v0.30; the reference client: 10 min): the track keeps each minute's detail, the map is at most an hour late |
| Buffer capacity | 10 000 points (about a week under way at one point a minute) |

**Logging.** Every sampling period, and while *Sharing* is on, the source's current position is a candidate point, timed at the sampling (v0.30: the source's last update would be stale for a still boat, whose tracker no longer changes). It is kept when it is at least the minimum move from the last logged point and the speed is at least the minimum speed; the speed is the source's `sog` attribute (knots, Vigie) when present, else the distance from the last logged point over the time between them. A point implying more than 50 m/s from the last logged point is an outlier and dropped. A source unavailable, without position, or with a position out of range logs nothing. The keepalive logs the current position even when stationary. Points go to the buffer first, never straight to the network.

**Buffer (R-1).** Persistent, in Home Assistant's storage (`.storage/noforeignland.<entry_id>`), written at once on every change. Oldest first. When full, the oldest half is thinned (every second point dropped) rather than truncated, so a long passage keeps its shape.

**Sending.** On the send schedule, while *Sharing* is on and the buffer is not empty: the buffer goes oldest first in chunks of at most 1 000 points (X-12 OD-2), one request per chunk, as X-12 §3–§5 (`X-NFL-API-Key` header, `Accept-Encoding: identity`, form body with `boatApiKey`, `timestamp` of the last point, `track`, `pluginVersion` = `ha-noforeignland/<version>`). A chunk leaves the buffer only after a 2xx without an error body (X-12 §6), and the buffer is saved at once, so a 2xx is never repeated (X-12 §7). Network error, timeout or 5xx: up to 3 attempts (timeout 30 s × attempt), then the points wait for the next send. A 4xx or an error body: sending stops, the buffer is kept, the status turns *rejected* with noforeignland's message, and a Repairs issue asks to check the keys; sending resumes after the entry is reconfigured (new keys, its *Reconfigure* step) or reloaded. At most one send runs at a time.

**Entities** (one device per entry, *noforeignland* plus the source's name):

| Entity | Rule |
|---|---|
| `switch` *Sharing* (OD-44) | On by default; restored after a restart. Off: nothing is logged and nothing is sent; the buffer keeps what it has, and sends it once switched on again |
| `sensor` *Status* | Enum: `ok`, `waiting` (buffered points not yet sent, for example offline), `rejected`, `paused` (Sharing off) |
| `sensor` *Buffered points* | Points not yet sent |
| `sensor` *Last point logged*, *Last send* | Timestamps (`device_class: timestamp`) |

Diagnostics: options, counters (points logged, sent, dropped as outliers, thinned; sends and their outcomes), the last error message; keys redacted.

**Limits.** Outbound HTTPS to `www.noforeignland.com` only; no listener. No other noforeignland API (X-12 §1). Positions already sent cannot be deleted from noforeignland (X-12 OD-5): switch *Sharing* off before the position should stay private.

## 10. Runtime behaviour

### 10.1 Availability

Each state field carries its last-update time. Own-boat entities become `unavailable` when their source is older than the staleness timeout (option `stale_timeout`, default 10 s). A port disconnect makes own-boat and traffic entities unavailable immediately; `connected` and the diagnostic counters stay available (§9.5). Entities that depend on own position (closest-target and CPA/TCPA sensors, P2) go unavailable when own position is unavailable (CPA undefined); `sensor.ais_targets` stays available (§9.2).

### 10.2 Throttling and recorder load

- The coordinator runs one tick every `update_interval` (default 1 s). At each tick it expires targets, applies staleness, and each entity decides through its `WriteGate` whether to write. Entities write state at most once per `update_interval`, with the latest value. The tick is internal; HA never polls (`should_poll = False`).
- Dead-bands (0.1 kn, 1°, 0.01 NM, 5 m on own position) suppress insignificant writes. A dead-band compares the new value to the last *written* value, so slow drift is still written once it adds up. Angle dead-bands wrap around (359° → 1° is a 2° change).
- `sensor.ais_targets` attributes are rebuilt at most every 5 s; the README recommends excluding it from the recorder (large attributes).
- `state_class` is set only on true measurements.

### 10.3 Reconnection

Exponential backoff (1, 2, 4 … 60 s max) on serial errors and end-of-stream, logged once per outage (one warning at start, one info line on recovery). The backoff resets after a successful reopen. On first setup with the port unavailable, raise `ConfigEntryNotReady` so HA retries.

### 10.4 Restart (P5)

Power on board can be intermittent (§3.2). The armed state, anchor point, radius, arming time, maximum distance and a latched drag alarm are restored after a Home Assistant restart or an entry reload, not reset (OD-26). They are kept with Home Assistant's storage helper (`.storage/vigie.anchor.<entry_id>`), written about 1 s after each change (the maximum distance per whole metre); `RestoreEntity` is not used, as it saves only every 15 min and a power cut right after anchoring would lose the watch. The file is deleted with the entry; a stored state that fails validation is logged once and the watch starts disarmed. After the restart the position-loss timer starts from zero, so a GPS that does not come back still raises the alarm after `anchor_position_timeout`.

## 11. Configuration

### 11.1 Config flow (setup)

1. Boat name.
2. Serial port, discovered from the system (`/dev/serial/by-id/*`, listed in the executor; preferred for stability), manual entry allowed.
3. Baud rate: 38 400 default, 4 800 and custom offered. Nothing in the code assumes a rate (OD-14 stays open until X-09).
4. Validation: open the port and wait up to 5 s for one valid sentence. With no data, a confirmation step shows `no_data` and lets the user save anyway. If the probe shows only garbage, the form shows `wrong_baud` and suggests the other baud rate.
5. The config entry's unique ID is the serial port; configuring the same port twice is aborted.
6. **Reconfigure** (WP32, v0.32): the port and the baud rate of a configured boat can be changed (⋮ → Reconfigure), with the same form and probe as steps 2–4. The probe is skipped when only the baud rate changes on the port Vigie already holds (it is busy). The entry keeps its ID, so the entities, their history, the options and the anchor watch are kept; its unique ID becomes the new port, and a port already used by another Vigie entry is refused (`port_in_use`). The entry then reloads on the new settings.

### 11.2 Options flow

| Option | Default | Phase |
|---|---|---|
| `update_interval` | 1 s | P1 |
| `stale_timeout` | 10 s | P1 |
| `expiry_class_a` | 10 min | P1 |
| `expiry_class_b` (also anchored/moored) | 15 min | P1 |
| `include_own_vdo` | on | P1 |
| `own_mmsi` | empty (learned from VDO) | P1 |
| `cpa_threshold` | 0.5 NM (0.05–5, step 0.05) | P2 |
| `tcpa_threshold` | 15 min (1–60) | P2 |
| `exclude_stationary` (anchored/moored Class A below 0.5 kn) | on | P2 |
| `watch_list` (9-digit MMSIs, duplicates dropped) | empty | P2 |
| `anchor_confirm` (time continuously outside the radius before the alarm, 5–120 s) | 20 s (OD-25) | P5 |
| `anchor_position_timeout` (no own position while armed before the alarm, 10–600 s) | 60 s (OD-24) | P5 |

Changing an option reloads the entry. The anchor radius is not an option: it changes from one anchorage to the next and is set with `number.anchor_radius` or the `drop_anchor` service (§9.6).

## 12. Quality, packaging, security

- **Tests:** defined in HA-SAIL-TEST-001 (X-10): unit (pure Python, no HA), functional (HA test harness with a fake serial transport), end-to-end (replay bench, in port, under way). NFR traceability and CI gates are specified there.
- **CI:** GitHub Actions running tests, `ruff`, `mypy`, `hassfest`, HACS validation.
- **Packaging:** `manifest.json` with `iot_class: local_push`, `integration_type: hub`, `config_flow: true`, explicit `requirements` (`pyserial-asyncio-fast`). Installed by its GitHub link: Home Assistant's Marketplace from 2026.11 (*Add from link*, pre-releases allowed), a HACS custom repository before. The `nmea/` package can later move to PyPI (HA best practice).
- **Minimum Home Assistant version:** 2026.2.0 (OD-06, resolved v0.5), declared in `hacs.json`. Functional tests run against HA 2026.2.3 via `pytest-homeassistant-custom-component==0.13.316`. HA 2026.x requires Python 3.13; pure modules stay compatible with Python 3.12.
- **Workflow:** GitHub issue → PR → CI → review → versioned release.
- **Security:** no network listener, no credentials, no outbound traffic. Serial input treated as untrusted: bounded line length, strict parsing, exceptions contained per line.
- **Licensing:** Apache-2.0 (OD-11). Clean-room rule from §3.1 applies to all contributors.

## 13. Roadmap

| Phase | Content | Exit criterion |
|---|---|---|
| P0 | AIS decoder (C-03) | **Done** — X-02, 39 tests green |
| P1 | Raw capture (X-09); transport, GPS parsers, coordinator, own-boat entities, AIS target table, `sensor.ais_targets`, diagnostics | Capture replayed; own-boat entities match the receiver/chartplotter display |
| P2 | Traffic logic: CPA/TCPA, closest target/threat, `binary_sensor.collision_risk`, watched-target trackers | Scenario tests green; on-water check against a chartplotter's AIS page |
| P3 | AIS static data (types 5, 24): names, ship type, dimensions; Lovelace map card configuration (built-in map card: own boat and watched targets, OD-19) | U-AIS static tests, U-STA and the F-TRF static checks green; on board, names and ship types of 5 targets match the chartplotter (E-12); the receiver capture (#2) decodes its type 5/24 lines without rejects |
| P5 | Anchor watch (§8.4, §9.6, §10.4): `anchor.py`, switch, radius, alarm, distance, services, restore; independent of P4 (OD-21) | U-ANC and F-ANC green; bench `anchor-drag` scenario raises the alarm where the preset says (E-07); in port, armed overnight at 20 m without a false alarm (E-17); at an anchorage, motoring out of the radius raises the alarm and the phone notification (E-24) |
| P6 | AIS traffic map card (§9.7, C-12): `heading` and `threat` in the `targets` rows (Vigie, done in WP20); custom card `vigie-traffic-card` in its own repository, HACS plugin (OD-29, OD-33) | U-CARD and F-CARD green in the card repository; Vigie's F-TRF/F-PERF checks still green with the new fields; on the bench, every target of `multi-target` and `named-traffic` drawn where `--list` says, threats red with their CPA point (E-08) |
| P7 (OD-38) | Anchor card (§9.8, C-13): `vigie-anchor-card` next to the traffic card (OD-34), with drop / raise / radius controls (OD-35); the ready-made dashboard (§9.9, C-14, OD-40); no Vigie change | U-ACARD and F-ACARD green in the card repository; on the bench, `anchor-drag` driven from the card: drop, radius, swing track, the *Dragging* status where `--list` says, raise only after confirmation (E-09) |
| P8 (OD-42) | Track sharing (§9.10, C-15): the noforeignland uploader in `ha-noforeignland` (OD-28, OD-41), with outage buffering; no Vigie change | U-NFL and F-NFL green in the uploader's repository; on the bench a test boat's track appears on noforeignland after an internet cut without a gap (E-25); under way, the same at sea (E-26) |
| P4 | Optional additional sources if instruments are added (wind, depth, log) and the performance layer (true wind, VMG, polars), via a second port or TCP | Requires new hardware; re-opens §2.2 |

## 14. Open decisions

| ID | Question | Options | Needed by |
|---|---|---|---|
| ~~OD-01~~ | ~~Integration domain name~~ | **Resolved v0.4:** Vigie / `vigie` | — |
| ~~OD-02~~ | ~~Instruments and AIS on one port or several?~~ | **Resolved v0.2:** one port, AIS receiver only (§3.3) | — |
| ~~OD-03~~ | ~~GPS parsing: own parsers or `pynmea2` (MIT)~~ | **Resolved v0.5:** own parsers (five sentences, typed, no dependency) (§7.1) | — |
| ~~OD-04~~ | ~~AIS exposure model~~ | **Resolved v0.7:** aggregate sensor + watch-list trackers + threat entities; no `geo_location` platform (one entity per target would flood the registry and recorder) | — |
| ~~OD-06~~ | ~~Minimum supported HA version~~ | **Resolved v0.5:** HA 2026.2.0; tests pinned to phcc 0.13.316 / HA 2026.2.3 (§12) | — |
| ~~OD-07~~ | ~~Own-boat source priority~~ | **Resolved v0.5:** GPS first, VDO fallback when GPS is stale; `include_own_vdo` option only (§7.4) | — |
| ~~OD-08~~ | ~~Instrument true wind vs computed~~ | **Withdrawn v0.2:** no wind source (§2.2) | — |
| ~~OD-10~~ | ~~Angle entities' device_class/state_class~~ | **Resolved v0.5:** no device class, state class `measurement_angle`, unit ° (§9.1) | — |
| ~~OD-11~~ | ~~License of this project~~ | **Resolved v0.4:** Apache-2.0 | — |
| ~~OD-12~~ | ~~Replay tool for development~~ | **Resolved v0.5:** external replay tool (`tests/tools/replay.py`, own pseudo-TTY or an existing device; `socat` optional); no file source in the integration (TEST §5.1) | — |
| OD-13 | Receiver type: receive-only or Class B transponder? | Determines whether `!AIVDO` exists; design handles both (§7.4) | P1 (from X-09, issue #2) |
| ~~OD-15~~ | ~~`collision_risk` anti-flapping~~ | **Resolved v0.7:** latch — on at the first threat; off after 60 s without a threat, or at once when every threat of the episode has passed its CPA (§8.2) | — |
| ~~OD-16~~ | ~~Positions used for CPA/TCPA~~ | **Resolved v0.7:** dead-reckon own boat and targets from their report times to now (§8.1, §8.3) | — |
| ~~OD-17~~ | ~~Ship type exposure~~ | **Resolved v0.10:** ITU code plus a category key, translated in the UI (§7.3) | — |
| ~~OD-18~~ | ~~Lifetime of static data~~ | **Resolved v0.10:** kept per MMSI 30 min after its last static report, at most 2 000 MMSIs, apart from the target table (§9.4) | — |
| ~~OD-19~~ | ~~Map card~~ | **Resolved v0.10:** document a built-in map card configuration (own boat, watched targets); the full picture stays in the `targets` attribute; a custom card (separate HACS plugin) is left for after v1 (§13) | — |
| ~~OD-20~~ | ~~Static fields exposed~~ | **Resolved v0.10:** name, call sign, IMO, ship type, length, beam, draught, destination; no ETA (no year, often stale), no EPFD (§7.3, §9.4) | — |
| OD-14 | Serial baud rate | 38 400 (typical AIS) vs 4 800; confirmed by X-09 and by the current smart0183serial setting. Baud rate is configurable, the probe suggests the other rate (§11.1) | P1 (from X-09, issue #2) |
| ~~OD-21~~ | ~~Anchor watch: phase~~ | **Resolved v0.15:** new phase P5, after P3 and independent of P4 (§13) | — |
| ~~OD-22~~ | ~~Anchor watch: controls~~ | **Resolved v0.15:** switch + radius number + services `drop_anchor` / `raise_anchor` (§9.6) | — |
| ~~OD-23~~ | ~~Anchor watch: drag alarm latch~~ | **Resolved v0.15:** latched until disarmed or re-dropped (§8.4) | — |
| ~~OD-24~~ | ~~Anchor watch: position lost while armed~~ | **Resolved v0.15:** alarm `no_position` after 60 s without position, cleared when a position inside returns (§8.4) | — |
| ~~OD-25~~ | ~~Anchor watch: anchor point and defaults~~ | **Resolved v0.15:** own position at arming or explicit coordinates, no bow offset; radius 50 m (10–500), 20 s continuously outside (§8.4, §11.2) | — |
| ~~OD-26~~ | ~~Anchor watch: HA restart while armed~~ | **Resolved v0.15:** armed state, anchor point, radius, maximum distance and a latched drag alarm restored (§10.4) | — |
| ~~OD-27~~ | ~~Sharing the boat's track online (tracking site for friends and family)~~ | **Resolved v0.15:** Vigie stays offline (§2.2, §12); Home Assistant uploads `device_tracker.<boat>` with its own automation, documented and tested as a README recipe in a later work package | — |
| ~~OD-28~~ | ~~Sharing the track with outage buffering (X-12 §8.5, R-1): where does the producer live?~~ | **Resolved v0.29** (owner): (b) a separate small integration in its own repository, reading any `device_tracker`, with a persistent buffer; Vigie stays offline (§9.10, C-15). Rejected: (a) Home Assistant YAML only (fragile, size-limited, no thinning), (c) a platform inside Vigie (reverses OD-27), (d) a standalone service outside Home Assistant | — |
| ~~OD-29~~ | ~~Traffic map card: where it lives~~ | **Resolved v0.20:** own repository `ha-vigie-card`, HACS *Dashboard* (plugin) category, released on its own (§9.7) | — |
| ~~OD-30~~ | ~~Traffic map card: map engine~~ | **Resolved v0.20:** Leaflet (BSD-2, X-13) bundled in the card; TypeScript and Lit (§9.7) | — |
| ~~OD-31~~ | ~~Traffic map card: data path~~ | **Resolved v0.20:** the `targets` attribute of `sensor.<boat>_ais_targets`, with `heading` and `threat` in every row (§9.2, §9.7) | — |
| ~~OD-32~~ | ~~Traffic map card: base map and offline~~ | **Resolved v0.20:** OpenStreetMap tiles by default, configurable tile URL, optional OpenSeaMap sea-mark overlay; no offline tiles (boat online through Starlink); during an outage, everything but the tiles still drawn (§9.7) | — |
| ~~OD-33~~ | ~~Traffic map card: phase~~ | **Resolved v0.20:** phase P6, after P5 and independent of P4; Vigie side released with the next Vigie beta, the card with its own first beta (§13) | — |
| ~~OD-34~~ | ~~Anchor card: where it lives~~ | **Resolved v0.24:** a second card `custom:vigie-anchor-card` in `ha-vigie-card`, in the same JavaScript file (§9.8) | — |
| ~~OD-35~~ | ~~Anchor card: controls~~ | **Resolved v0.24:** exactly three calls on the configured entities, `switch.turn_on`, `switch.turn_off` after a confirmation in the card, `number.set_value` on the radius, checked by F-ACARD-10; the traffic card stays read only (§9.8) | — |
| ~~OD-36~~ | ~~Anchor card: swing track source~~ | **Resolved v0.24:** Home Assistant's history of `device_tracker.<boat>` since `armed_at`, then the live updates (§9.8) | — |
| ~~OD-37~~ | ~~Anchor card: sound on alarm~~ | **Resolved v0.24:** no sound; the alert is the critical phone notification (§9.8) | — |
| ~~OD-38~~ | ~~Anchor card: phase~~ | **Resolved v0.24:** new phase P7, after P5 and P6, independent of P4 (§13) | — |
| ~~OD-39~~ | ~~Anchor card: recentering the circle (the boat has dropped back when the button is pressed)~~ | **Resolved v0.26** (owner, options A + B): (A) recenter on the circle fitted to the swing track, (B) move the anchor by tapping the map; confirmation, radius kept, disabled during an alarm; a fourth call `vigie.drop_anchor` with coordinates and `keep_since: true` (amends OD-35, §9.6, §9.8). **Amended v0.27** (owner): the largest distance restarts from the new point; Vigie itself refuses a recentering while an alarm is on (§8.4). Rejected: (C) back in time by a chosen delay, (D) chain length and bearing typed in | — |
| ~~OD-40~~ | ~~A ready-made dashboard with both cards (owner's request, #87)~~ | **Resolved v0.28** (owner): an automatic dashboard, a dashboard strategy `custom:vigie` in the cards' file that finds the boat's entities itself (§9.9, C-14). Rejected: a complete dashboard YAML to paste and edit by hand (entity names to replace, out of date when entities are renamed); a dashboard created by Vigie itself (no supported Home Assistant API for an integration to create a dashboard) | — |
| ~~OD-41~~ | ~~Track uploader: name~~ | **Resolved v0.29** (owner): repository `ovander/ha-noforeignland`, domain `noforeignland`, *noforeignland tracking* (§9.10). Rejected: `ha-vigie-track` (ties a generic uploader to Vigie) | — |
| ~~OD-42~~ | ~~Track uploader: phase~~ | **Resolved v0.29** (owner): new phase P8 *Track sharing*, after P7, independent of P4; #51 moves into it (§13) | — |
| ~~OD-43~~ | ~~Track uploader: sampling and sending defaults~~ | **Resolved v0.29** (owner): the reference client's (X-12 §8.1, §8.3): 60 s, 80 m, 1.5 kn, 24 h keepalive, send every 10 min; buffer 10 000 points; all in the options (§9.10). Rejected: a lighter default (5 min, hourly). **Amended v0.30** (owner): send every 60 min and a stationary point every 6 h; logging stays at one point a minute after 80 m, so the track keeps its detail (rejected: one point an hour, which would cut across headlands) | — |
| ~~OD-44~~ | ~~Track uploader: privacy~~ | **Resolved v0.29** (owner): a *Sharing* switch; off, nothing is logged or sent (§9.10). Rejected: also pausing inside a chosen zone; no control | — |
| ~~OD-45~~ | ~~Track uploader: where noforeignland's integration key lives~~ | **Resolved v0.31** (owner): built into the integration, as noforeignland's SignalK plugin ships its own; an optional override in setup and Reconfigure (§9.10). Publication agreed with noforeignland when the key is requested. **Amended v0.39** (owner): noforeignland issues no key for personal projects, so the user enters their own key, obtained from noforeignland, and is responsible for obtaining both keys; the built-in key stays possible if one is ever issued | — |

(OD-05 and OD-09 from v0.1 were tied to NMEA 2000 and polars; both moved to P4 and are no longer open for v1.)

## 15. Corpus cross-references

| Ref | Document / artefact | Used in |
|---|---|---|
| X-01 | E. S. Raymond, *AIVDM/AIVDO protocol decoding*, gpsd, v1.58 — https://gpsd.gitlab.io/gpsd/AIVDM.html | §7.3, C-03 |
| X-02 | `ais_decoder.py` + `test_ais_decoder.py` (delivered 2026-09-27) | §7.3, P0 |
| X-03 | Code review of `SmartBoatInnovations/ha-smart0183serial` @ `5854e94` (license, sensor.py L334, checksum handling) | §3.1, §3.3 |
| X-04 | Home Assistant developer docs — integration architecture, config flow, DataUpdateCoordinator, entity guidelines — https://developers.home-assistant.io | §5, §9, §11 |
| X-05 | `ludeeus/integration_blueprint` — dev container and HACS layout reference | §12 |
| X-06 | Smart Boat Innovations integrations (ha-smart0183tcp, ha-smart-anchor) — prior art, not reused | §2, §8.4, §9.8 |
| X-08 | pyais (MIT) — test oracle only | §7.3 |
| X-09 | Raw capture of the AIS receiver's serial output (to be produced; ≥ 15 min, ideally in port and under way; tracked in issue #2) | §3.3, §7.2, OD-13, OD-14, tests |
| X-10 | HA-SAIL-TEST-001 — Test protocol (unit, functional, end-to-end) | §12, §13 |
| X-11 | Repository `ha-vigie` — bootstrap kit (skeleton, CI, GitHub setup script) | §5.3, §12 |
| X-12 | NFL-TRACK-API-001 — noforeignland boat tracking API, reverse-engineered contract (`docs/NFL-TRACK-API-001.md`) | §2.2, §9.10, OD-27, OD-28 |
| X-13 | Leaflet (BSD-2-Clause) — https://leafletjs.com — map engine of the traffic card (OD-30) | §9.7, C-12 |
