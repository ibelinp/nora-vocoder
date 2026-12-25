# Putting your NORA station on the map

[hamdv.rfcake.com](https://hamdv.rfcake.com) is a live map of digital voice stations on HF, as they key and unkey, and who hears them.
Any program that sends or receives NORA can report there. It needs a WebSocket and JSON, nothing else.

The protocol is the one the [FreeDV Reporter](https://qso.freedv.org) uses. A program that already reports
[Mondrian](https://github.com/ibelinp/mondrian-vocoder/blob/main/docs/reporting.md) to this map only needs the mode names below.

## Mode names

| Send | For | On screen |
|---|---|---|
| `NORAV1` | NORA V1, 1.4 kHz wide | NORA V1 |
| `NORAV2` | NORA V2, 0.8 kHz wide | NORA V2 |

Always say which one. V1 and V2 cannot hear each other, so "NORA" alone does not tell anybody what to switch to.
Programs from before V2 send `NORA`; that means V1.

Never report NORA as Mondrian, and never send it to the FreeDV Reporter.

## Rules

- **Off until the operator turns it on.** Turning on the FreeDV Reporter is not consent for this map.
  Say that the map is public and shows callsign, locator, frequency and what is heard.
- **Report only while a radio is connected** and NORA is switched on.
- Callsigns are taken on trust. Send your own, and only callsigns your receiver decoded.

## Connecting

    wss://hamdv.rfcake.com/socket.io/?EIO=4&transport=websocket

Socket.IO version 4 over a plain WebSocket. Every message is text: a type number, then JSON.

| Direction | Text | Meaning |
|---|---|---|
| server → you | `0{"sid":...,"pingInterval":25000,...}` | connected |
| you → server | `40{...sign-on...}` | sign on, see below |
| server → you | `40{"sid":...}` then `42["connection_successful"]` | signed on: start reporting |
| server → you | `44{"message":...}` | refused; the server closes the connection |
| server → you | `2` | ping, every 25 s: answer `3` at once |
| you → server | `42["name",{...}]` | a report, see below |

Closing the connection takes the station off the map.

### Sign-on

```json
40{"role":"report_wo","callsign":"W1AW","grid_square":"FN31","version":"MyApp 1.0","rx_only":false,"os":"linux","protocol_version":2}
```

A callsign and a 4 or 6 character locator are required; without them the server refuses.
`version` is shown on the map: name your program.

### Reports

| Name | Fields | When |
|---|---|---|
| `freq_change` | `freq` in Hz, `sideband` `"USB"`, `"LSB"` or `""` | after signing on, and when the dial comes to rest |
| `tx_report` | `mode`, `transmitting` true or false | on keying and unkeying, and when the operator changes between V1 and V2. **Your station appears on the map with the first one** |
| `rx_report` | `callsign` (or `""`), `mode`, `snr` in dB | while receiving, about once a second; counts only after a `tx_report` |
| `message_update` | `message`, up to 100 characters | when the operator changes it |

```
42["freq_change",{"freq":14236000,"sideband":"USB"}]
42["tx_report",{"mode":"NORAV2","transmitting":false}]
42["rx_report",{"callsign":"","mode":"NORAV2","snr":-3.5}]
42["rx_report",{"callsign":"K1ABC","mode":"NORAV2","snr":-3.0}]
```

## What to take from the library

| | V1 | V2 |
|---|---|---|
| Mode | `NORAV1` | `NORAV2` |
| Status | `nora_rx_status` | `nora2_rx_status` |
| Report while | `sync` is 1 | `sync` is 1 |
| `snr` | `snr_db`, already in 3 kHz | `snr_db`, already in 3 kHz |
| Callsign arrives | every 4.8 s | in pauses of the voice and at the end of the over |
| `callsign` when a new signal starts | **still the last station's** | empty until this station's is decoded |

- Send `rx_report` only while `sync` is 1, and not while you transmit or for 2 s after.
- With no callsign yet, send `""`. The map then matches the signal to a station by frequency.
- **V1: report a callsign only when it has changed since this signal was found**; until then send `""`. Otherwise the
  first seconds of an over are put on the previous station.
- V2 often gives the callsign only as the over ends. Read the status after every call of `nora2_rx`, so that you do not miss it.
- If you run both receivers at once, report the one whose sound you play.

## Limits

- 5 messages a second on average, 40 at once; above that the connection is closed.
- 4 connections from one address.
- Messages up to 8 KB.
- If the server hears nothing from you for 50 s it closes the connection, so answer the pings.

## In the log

ADIF has no name for NORA yet. Log the contact with `MODE` `DIGITALVOICE` and write `NORA V1` or `NORA V2` in the comment.

## Trying it

Do not test against the live map: everybody sees your test station. Use a callsign of your own, and keep the
reporting switched off until your program works.
