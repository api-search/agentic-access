---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 18
api_specs:
- filename: streetproof-com-alerts-api-openapi.yml
  format: yaml
  label: StreetProof Alerts API
  slug: streetproof-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-alerts-api-openapi.yml
- filename: streetproof-com-cities-api-openapi.yml
  format: yaml
  label: StreetProof Cities API
  slug: streetproof-com-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-cities-api-openapi.yml
- filename: streetproof-com-city-api-openapi.yml
  format: yaml
  label: StreetProof City API
  slug: streetproof-com-city-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-city-api-openapi.yml
- filename: streetproof-com-coverage-status-api-openapi.yml
  format: yaml
  label: StreetProof Coverage Status API
  slug: streetproof-com-coverage-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-coverage-status-api-openapi.yml
- filename: streetproof-com-entity-api-openapi.yml
  format: yaml
  label: StreetProof Entity API
  slug: streetproof-com-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-entity-api-openapi.yml
- filename: streetproof-com-explorer-csv-api-openapi.yml
  format: yaml
  label: StreetProof Explorer.csv API
  slug: streetproof-com-explorer-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-explorer-csv-api-openapi.yml
- filename: streetproof-com-ledger-checkpoints-api-openapi.yml
  format: yaml
  label: StreetProof Ledger Checkpoints API
  slug: streetproof-com-ledger-checkpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-ledger-checkpoints-api-openapi.yml
- filename: streetproof-com-locations-api-openapi.yml
  format: yaml
  label: StreetProof Locations API
  slug: streetproof-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-locations-api-openapi.yml
- filename: streetproof-com-machine-activity-api-openapi.yml
  format: yaml
  label: StreetProof Machine Activity API
  slug: streetproof-com-machine-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-machine-activity-api-openapi.yml
- filename: streetproof-com-methodology-api-openapi.yml
  format: yaml
  label: StreetProof Methodology API
  slug: streetproof-com-methodology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-methodology-api-openapi.yml
- filename: streetproof-com-observations-api-openapi.yml
  format: yaml
  label: StreetProof Observations API
  slug: streetproof-com-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-observations-api-openapi.yml
- filename: streetproof-com-partner-api-openapi.yml
  format: yaml
  label: StreetProof Partner API
  slug: streetproof-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-partner-api-openapi.yml
- filename: streetproof-com-presence-score-api-openapi.yml
  format: yaml
  label: StreetProof Presence Score API
  slug: streetproof-com-presence-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-presence-score-api-openapi.yml
- filename: streetproof-com-pulse-api-openapi.yml
  format: yaml
  label: StreetProof Pulse API
  slug: streetproof-com-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-pulse-api-openapi.yml
- filename: streetproof-com-search-ai-readiness-api-openapi.yml
  format: yaml
  label: StreetProof Search Ai Readiness API
  slug: streetproof-com-search-ai-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-search-ai-readiness-api-openapi.yml
- filename: streetproof-com-search-api-openapi.yml
  format: yaml
  label: StreetProof Search API
  slug: streetproof-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-search-api-openapi.yml
- filename: streetproof-com-status-api-openapi.yml
  format: yaml
  label: StreetProof Status API
  slug: streetproof-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-status-api-openapi.yml
- filename: streetproof-com-taxonomy-api-openapi.yml
  format: yaml
  label: StreetProof Taxonomy API
  slug: streetproof-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetproof-com/openapi/streetproof-com-taxonomy-api-openapi.yml
consequence_counts:
  read: 18
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: StreetProof Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'StreetProof exposes 20 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StreetProof
provider_slug: streetproof-com
slug: streetproof-com-agentic-access
source_filename: streetproof-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/streetproof-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 18\n    acting: 2\n  by_consequence:\n    read: 18\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/search\n  method: get\n  operationId: searchEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entity/{public_id}\n  method: get\n  operationId: getEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entity/{public_id}/evidence\n\
  \  method: get\n  operationId: getEntityEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/presence-score/{public_id}\n  method: get\n  operationId: getPresenceScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/observations/{public_id}\n  method: get\n  operationId: listObservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/city/{city}/index\n  method: get\n  operationId: getCityIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/coverage-status/{city}\n  method: get\n  operationId: getCityCoverageStatus\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/explorer.csv\n  method: get\n  operationId: exportExplorerCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/locations/cities\n  method: get\n  operationId: searchGeoNamesCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/taxonomy/industries\n  method: get\n  operationId: searchIsicIndustries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cities\n  method: get\n  operationId: listCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/status\n  method: get\n  operationId: getPublicSystemStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/methodology/metrics\n  method: get\n  operationId: getMethodologyMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search-ai-readiness\n  method: get\n  operationId: getSearchAiReadiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/machine-activity\n  method: get\n  operationId: getMachineActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pulse/{city}\n  method: get\n  operationId:\
  \ getPulse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alerts/subscribe\n  method: post\n  operationId: subscribeAlerts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ledger-checkpoints\n  method: get\n  operationId: listLedgerCheckpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/partner/portal\n  method: get\n  operationId: getPartnerPortal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/partner/webhooks\n\
  \  method: post\n  operationId: createPartnerWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/streetproof-com/agentic-access/streetproof-com-agentic-access.yml
summary_line: 20 operations · 2 acting
tags:
- Data
- Search
- Artificial Intelligence
- Business
---
