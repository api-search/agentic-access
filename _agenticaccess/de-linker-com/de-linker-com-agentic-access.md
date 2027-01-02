---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: de-linker-com-grid-compliance-api-openapi.yml
  format: yaml
  label: EU Grid Compliance API
  slug: grid-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/de-linker-com/openapi/de-linker-com-grid-compliance-api-openapi.yml
- filename: de-linker-com-commercial-catalog-api-openapi.yml
  format: yaml
  label: EU C&I BESS Equipment Specifications API
  slug: commercial-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/de-linker-com/openapi/de-linker-com-commercial-catalog-api-openapi.yml
- filename: de-linker-com-compatibility-api-openapi.yml
  format: yaml
  label: Inverter-Battery Compatibility API
  slug: compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/de-linker-com/openapi/de-linker-com-compatibility-api-openapi.yml
- filename: de-linker-com-customs-adr-api-openapi.yml
  format: yaml
  label: EU Customs & ADR Classification API
  slug: customs-adr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/de-linker-com/openapi/de-linker-com-customs-adr-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Linker Technology Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Linker Technology exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Linker Technology
provider_slug: de-linker-com
slug: de-linker-com-agentic-access
source_filename: de-linker-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: generated\nsource: openapi/_original/de-linker-com-eu-bess-grid-compliance-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/grid-standards\n  method: get\n  operationId: getGridStandards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customs-adr\n  method:\
  \ get\n  operationId: getCustomsAdrClassification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ci-bess-products\n  method: get\n  operationId: searchCommercialBessProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compatibility\n  method: get\n  operationId: checkInverterBatteryCompatibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/de-linker-com/agentic-access/de-linker-com-agentic-access.yml
summary_line: 5 operations
tags:
- Energy
- Solar
- Storage
- Inverters
- Batteries
- Battery Energy Storage
- Grid Compliance
- Regulatory
- MCP
---
