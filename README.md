# Cold store | Modbus/TCP alert investigation

**Scope** · Guided OT cybersecurity home lab using a supplied synthetic packet capture. Investigated industrial network communications in Wireshark, documented findings and evaluated potential security concerns against maintenance records.

## Case context

File: `cold-store.pcap`. Capture starts 17 November 2026 at 10:00:00 UTC. The historian (.10) and engineering laptop (.30) read a controller (.20) on the 192.0.2.0/24 documentation network. CHG-17 permits one read by ENG-2 of unit 1, input register 100, at +12 to +28 seconds. In this scenario, temperature in °C = (raw ÷ 10) − 40.

## Packet evidence

HIST-1 requests: 8. Poll interval: 10 seconds.

| Read | Request frame | Reply frame | Time (+s) | Transaction | Raw | °C | Scope |
|---|---:|---:|---:|---:|---:|---:|---|
| A | 13 | 14 | 15 | 481 | 196 | -20.4 | Within approved scope |
| B | 35 | 36 | 55 | 512 | 202 | -19.8 | Outside approved scope |

## How I investigated

I used Wireshark to analyse simulated Modbus TCP traffic between a historian, an engineering laptop and a refrigeration controller. I applied display filters to isolate communications over TCP port 502, established a baseline of eight requests at ten-second intervals and investigated two additional requests to read input register 100.

## Earlier read · decision

Frames 13 and 14 show a successful temperature reading of −20.4°C within the approved CHG-17 maintenance window. The activity was consistent with the authorised work, so I would document the evidence and close the alert.

## Later read · decision

Frames 35 and 36 show a second reading of −19.8°C, occurring 27 seconds after the authorised maintenance window expired. I would raise a low-priority escalation to the senior analyst and site operations team to verify whether further access was authorised.

## Operational impact and uncertainty

Drawing on my experience in cold-storage operations, accurate temperature monitoring is important for maintaining product quality. The reported temperature increased by only 0.6°C, but the acceptable operating range is unknown. The capture shows read-only activity and does not establish malicious intent. An engineer may simply have been double-checking the temperature.

## Customer update

We identified an additional temperature reading from the engineering laptop outside its authorised maintenance window, with no evidence of refrigeration settings being changed. Could you confirm whether the engineer received authorisation to perform this additional check?

## Alert improvement

I would propose correlating engineering laptop activity with approved maintenance tickets to reduce unnecessary alerts. I would test the detection logic against both readings to ensure that the authorised request is recognised while unexpected or additional requests remain visible.

## Optional · MITRE ATT&CK for ICS

This investigation relates to MITRE ATT&CK for ICS technique T0801, Monitor Process State, because the laptop accessed information about an industrial process. Further evidence concerning the user's identity, authorisation and intent would be required before associating the activity with an adversary.

## References

- [Wireshark Modbus display fields](https://www.wireshark.org/docs/dfref/m/modbus.html)
- [Modbus Application Protocol, section 6.4](https://www.modbus.org/file/secure/modbusprotocolspecification.pdf#page=16)
- [MITRE ATT&CK for ICS, T0801](https://attack.mitre.org/techniques/T0801/)
