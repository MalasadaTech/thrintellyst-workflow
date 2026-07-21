# Source: North Korean Hackers Hide OTTERCOOKIE Malware in SVG Images to Backdoor Developers

**URL:** https://www.cryptika.com/north-korean-hackers-hide-ottercookie-malware-in-svg-images-to-backdoor-developers/  
**Date:** July 20, 2026  
**Author:** Blog Writer (Cryptika Cybersecurity; original reporting from cybersecuritynews.com / Elastic Security Labs + StepSecurity)  
**TLP:** CLEAR (assumed; not specified)  
**Campaign tracking:** REF9403 / Contagious Interview operation  
**Attribution:** North Korean-linked (state-sponsored)

## Summary

North Korean-linked hackers are hiding OTTERCOOKIE-aligned malware inside ordinary SVG flag images, turning a familiar part of a web project into a concealed delivery channel. The operation targets software developers who believe they are completing a coding test for a job opportunity. The victims receive a working e-commerce project through social-engineering messages, then are asked to run it locally. Although the application appears legitimate, its assets contain fragments of malicious code that are quietly rebuilt when the server starts.

StepSecurity analysts and Elastic Security Labs track the activity as REF9403, linked to the long-running Contagious Interview operation. Impact is severe because developer machines often hold browser sessions, source-code access, cloud keys, and cryptocurrency wallets.

## Infection Chain

- Social engineering via job messages posted in community Slack channels, followed by direct contact and a request to finish a coding assessment.
- Victim receives a working e-commerce project (archives such as next-ecommerce-private-main.zip, shopping-platform-main.zip, ecommerce-platform.zip, etc.).
- Project is run locally; on server startup, malicious code executes.
- SVG files (AE.svg, AF.svg and similar country-flag assets) in the project’s assets folder contain Base64-encoded payload fragments inside HTML comment blocks.
- JavaScript file `serverValidation.js` reads the SVG files, joins the fragments, and executes the recovered code (dynamic execution, e.g. via eval() patterns).
- The project remains functionally legitimate, masking the backdoor.

## Malware Capabilities (OTTERCOOKIE-aligned toolkit)

Four main components:
1. Browser credential and cryptocurrency-wallet stealer
2. File stealer
3. Clipboard collector
4. Remote-access component using Socket.IO

Together these collect sensitive information and enable remote command execution.

## Key Files / Archives

- AE.svg, AF.svg (and similar flag SVGs) — contain Base64 payload fragments in HTML comments
- serverValidation.js — reconstructs and executes payload on server start
- next-ecommerce-private-main.zip
- shopping-platform-main.zip
- ecommerce-platform.zip
- ecommerce-platform-main.zip
- shopping-platform.rar
- shop-main.zip
- ecommerce-main.zip

## Infrastructure

- rightwidth[.]dev (malicious infrastructure cluster)
- ldb.rightwidth[.]dev
- upload.rightwidth[.]dev
- controller.rightwidth[.]dev
- file.rightwidth[.]dev

## Defensive Notes from Source

- Treat unsolicited coding tasks as untrusted software.
- Review server startup files and asset directories for dynamic code execution (eval()) or code that reads image files.
- Inspect SVG comments for unusual encoded content.
- Monitor/restrict connections to rightwidth[.]dev infrastructure.
- Search for known archive names and serverValidation.js.
- Rotate exposed credentials, API keys, SSH keys, cloud credentials, GitHub/npm tokens, and review browser-stored credentials / wallet extensions after exposure.

## References in Source

- Elastic Security Labs + StepSecurity reporting shared with Cyber Security News
- Contagious Interview / REF9403
- Related North Korean npm / developer-targeted campaigns
