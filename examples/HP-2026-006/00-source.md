# Source: HOLLOWGRAPH: Turning Microsoft 365 Calendars into Covert Command-and-Control Channels

**URL:** https://www.group-ib.com/blog/hollowgraph-microsoft-365/  
**Date:** July 20, 2026  
**Author:** Javier Castillo (Group-IB Threat Intelligence)  
**TLP:** CLEAR (assumed; not specified)  
**Campaign/Malware:** HOLLOWGRAPH (linked to Cavern framework)  
**Attribution:** High confidence to Cavern backdoor framework; low-confidence potential link to Lyceum (Iranian-nexus / OilRig sub-group)

## Summary

HOLLOWGRAPH is a .NET NativeAOT-compiled DLL that abuses the Microsoft Graph API through a compromised Microsoft 365 account to implement a covert two-way C2 channel. It treats the compromised mailbox’s calendar as a dead-drop: operators plant tasking as calendar events dated 2050-05-13, and the implant exfiltrates data by creating events with encrypted attachments. A secondary DNS tunneling channel over IPv6 AAAA records against cloudlanecdn[.]com refreshes Entra ID credentials. Hybrid RSA-OAEP + AES-256-GCM encryption with separate key pairs for inbound and outbound traffic is used. 12 victims observed (primarily Israeli entities); ~3 actively communicating. Targeted espionage focus.

## Infection / Post-Compromise Operation

- Operates post-compromise (initial vector not detailed; relies on already-compromised M365 / Entra ID credentials).
- Hardcoded embedded configuration written to disk as logAzure.txt on execution (contains tenantId, clientId, clientSecret, mailbox, C2 domain, RSA keys).
- Loader invokes via wide-string command format: `<command>_;;_<arg0>_,_<arg1>_,_<arg2>` (7-character task ID derived for labeling).
- Two primary commands: **get** (retrieve tasking) and **send** (exfiltrate).

## Microsoft Graph API Abuse (Primary C2)

### Get Command (Task Retrieval)
- Queries calendarView for events on 2050-05-13T22:00:00–23:00:00 UTC with subject containing “Event ID: ”.
- Downloads File{n}.txt attachments.
- Decrypts with agent RSA private key (RSA-OAEP-SHA256 unwraps AES-256-GCM key, then GCM decrypts).
- Relevant Graph endpoints:
  - GET /users/{mailbox}/calendarView?startDateTime=2050-05-13T22:00:00&endDateTime=2050-05-13T23:00:00&$filter=contains(subject,'Event ID: ')
  - GET /users/{mailbox}/events/{event-id}
  - GET /users/{mailbox}/events/{event-id}/attachments

### Send Command (Exfiltration)
- Encrypts payload with C2-server RSA public key (RSA-OAEP wraps AES-256-GCM key).
- Creates calendar event on 2050-05-13 (initially empty subject).
- Uploads encrypted chunks as File{n}.txt attachments (contentType application/octet-stream).
- Patches subject to “Boss{..}ID{..}”.
- Relevant Graph endpoints:
  - POST /users/{mailbox}/calendar/events
  - POST /users/{mailbox}/events/{event-id}/attachments
  - PATCH /users/{mailbox}/events/{event-id}

## DNS Tunneling (Credential Refresh)

- IPv6 AAAA queries against cloudlanecdn[.]com.
- Length queries: `{random}.{7charTaskID}.{fieldIndex}.p.cloudlanecdn[.]com` (first 2 bytes of IPv6 = uint16 length).
- Data queries: `{random}.{7charTaskID}.{fieldIndex}.{byteOffset}.q.cloudlanecdn[.]com` (14 payload bytes per IPv6; offset += 14).
- Reassembled UTF-8 payload updates logAzure.txt with refreshed Entra ID credentials (tenantId, clientId, clientSecret, mailbox).
- Uses DnsClient.NET library.

## Encryption

- Hybrid: RSA-OAEP-SHA256 (2048-bit) + AES-256-GCM.
- Separate key pairs: agent private key (decrypt tasking), C2-server public key (encrypt exfil).
- Direction-specific keys prevent key compromise from fully breaking both channels.

## Key Artifacts / IOCs

**Hashes (SHA-256):**
- 75e51774b8f79e5f256eaae639635f911b3e744d4774fd6068dd980255621509
- F3f3006f8304788251b153d53b305322b8acab0c66ec816b8d9f101bcc851da3
- B3d0f6e4e3be395fd7cf9e8101c89963d77216578cbb117a6ac9bc3564485eff

**Domain:**
- cloudlanecdn[.]com (DNS tunneling C2)

**Files:**
- logAzure.txt (on-disk config, written on execution; contains Entra credentials + RSA keys)
- File{n}.txt (calendar event attachments carrying encrypted chunks)

**Calendar Artifacts:**
- Events dated 2050-05-13 22:00–23:00 UTC
- Subjects: “Event ID: <taskID>” (inbound) or “Boss{..}ID{..}” (outbound)
- Attachments named File{n}.txt

**Entra ID / Config Fields (redacted in public report):**
- Client ID, Tenant ID, Client Secret, compromised mailbox (@*.co.il)

## Detection Guidance from Source

- Hunt for cloudlanecdn[.]com and logAzure.txt.
- Monitor Graph API / M365 mailbox audit for anomalous calendar operations (event create/attach/subject change performed by application identity).
- Hunt calendar events dated far future (2050-05-13), GUID-only or “Event ID:” / “Boss…ID…” subjects with File{n}.txt attachments.
- Restrict/audit client-credentials OAuth2 apps; alert on new client secrets.
- DNS monitoring for frequent AAAA queries and high-entropy / long subdomains indicative of tunneling.
- Conditional Access, credential rotation, anomalous-token detection on Entra ID / M365.

## Attribution Notes

- High confidence: Cavern framework (command format, plugin loading, self-commands such as “003_;;__,_” for debug toggle match).
- Low confidence: Possible Lyceum (Iranian-nexus / OilRig) link based on modular .NET plugin architecture similarities.
