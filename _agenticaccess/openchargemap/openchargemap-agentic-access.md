---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: openchargemap-comment-api-openapi.yml
  format: yaml
  label: Open Charge Map Comment API
  slug: openchargemap-comment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-comment-api-openapi.yml
- filename: openchargemap-mediaitem-api-openapi.yml
  format: yaml
  label: Open Charge Map Mediaitem API
  slug: openchargemap-mediaitem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-mediaitem-api-openapi.yml
- filename: openchargemap-poi-api-openapi.yml
  format: yaml
  label: Open Charge Map Poi API
  slug: openchargemap-poi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-poi-api-openapi.yml
- filename: openchargemap-profile-api-openapi.yml
  format: yaml
  label: Open Charge Map Profile API
  slug: openchargemap-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-profile-api-openapi.yml
- filename: openchargemap-cdrs-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Cdrs Controller API
  slug: openchargemap-cdrs-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-cdrs-controller-api-openapi.yml
- filename: openchargemap-charging-profiles-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Charging Profiles Controller API
  slug: openchargemap-charging-profiles-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-charging-profiles-controller-api-openapi.yml
- filename: openchargemap-commands-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Commands Controller API
  slug: openchargemap-commands-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-commands-controller-api-openapi.yml
- filename: openchargemap-credentials-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Credentials Controller API
  slug: openchargemap-credentials-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-credentials-controller-api-openapi.yml
- filename: openchargemap-locations-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Locations Controller API
  slug: openchargemap-locations-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-locations-controller-api-openapi.yml
- filename: openchargemap-sessions-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Sessions Controller API
  slug: openchargemap-sessions-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-sessions-controller-api-openapi.yml
- filename: openchargemap-tariffs-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Tariffs Controller API
  slug: openchargemap-tariffs-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-tariffs-controller-api-openapi.yml
- filename: openchargemap-tokens-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Tokens Controller API
  slug: openchargemap-tokens-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-tokens-controller-api-openapi.yml
- filename: openchargemap-versions-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Versions Controller API
  slug: openchargemap-versions-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-versions-controller-api-openapi.yml
- filename: openchargemap-open-api-api-openapi.yml
  format: yaml
  label: Open Charge Map Open API
  slug: openchargemap-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-open-api-api-openapi.yml
- filename: openchargemap-reference-data-api-openapi.yml
  format: yaml
  label: Open Charge Map Reference Data API
  slug: openchargemap-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-reference-data-api-openapi.yml
consequence_counts:
  read: 3
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Open Charge Map Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Open Charge Map exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Open Charge Map
provider_slug: openchargemap
slug: openchargemap-agentic-access
source_filename: openchargemap-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 3\n    acting: 3\n  by_consequence:\n    read: 3\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /poi\n  method: get\n  operationId: get-poi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /referencedata\n  method: get\n  operationId: get-referencedata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profile/authenticate\n  method: post\n  operationId: post-authenticate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /comment\n  method: post\n  operationId: post-comment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mediaitem\n  method: post\n  operationId: post-mediaitem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi\n  method: get\n  operationId:\
  \ get-openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/openchargemap/agentic-access/openchargemap-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- Electric Vehicles
- EV Charging
- Charging Stations
- Points of Interest
- Open Data
- Geospatial
- Transportation
- Clean Energy
- Crowdsourced
- Registry
---
