# Organization Profile / Technology Inventory

This file provides **local** organization-specific context used by agents (especially the Relevance Classifier) to determine whether incoming intelligence applies.

It is **not** copied wholesale into each hunt package. Packages reference category-level data sources and optional `affected_products` / `asset_classes`; this profile is the living inventory used for relevance judgment.

Update this file as your environment changes. Keep entries concise.

## Affected Products & Technologies

List vendor + product (add version range or CPE when known). These are used to match CVE/product-scoped intelligence.

- Example: Ivanti Connect Secure
- Example: Cisco ASA / FTD
- Example: Microsoft Exchange

## Asset Classes

High-level environment segments that help scope behavioral relevance.

- Network edge devices
- VPN / remote access infrastructure
- Identity and access management systems
- Cloud control plane
- Endpoint / workstation fleet

## Scope Notes

Optional high-level guidance or exclusions (e.g., “We do not run on-prem email”, “OT networks are out of scope for this package pipeline”).

- _(Add org-specific notes here.)_
