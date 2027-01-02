---
acting_count: 0
action_class_counts:
  connected: 15
api_specs:
- filename: phishunt-io-analyze-api-openapi.yml
  format: yaml
  label: phishunt Analyze API
  slug: phishunt-io-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-analyze-api-openapi.yml
- filename: phishunt-io-brands-api-openapi.yml
  format: yaml
  label: phishunt Brands API
  slug: phishunt-io-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-brands-api-openapi.yml
- filename: phishunt-io-campaigns-api-openapi.yml
  format: yaml
  label: phishunt Campaigns API
  slug: phishunt-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-campaigns-api-openapi.yml
- filename: phishunt-io-certs-api-openapi.yml
  format: yaml
  label: phishunt Certs API
  slug: phishunt-io-certs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-certs-api-openapi.yml
- filename: phishunt-io-domains-api-openapi.yml
  format: yaml
  label: phishunt Domains API
  slug: phishunt-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-domains-api-openapi.yml
- filename: phishunt-io-enrich-api-openapi.yml
  format: yaml
  label: phishunt Enrich API
  slug: phishunt-io-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-enrich-api-openapi.yml
- filename: phishunt-io-feed-csv-api-openapi.yml
  format: yaml
  label: phishunt Feed.csv API
  slug: phishunt-io-feed-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-feed-csv-api-openapi.yml
- filename: phishunt-io-feed-json-api-openapi.yml
  format: yaml
  label: phishunt Feed.json API
  slug: phishunt-io-feed-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-feed-json-api-openapi.yml
- filename: phishunt-io-feed-txt-api-openapi.yml
  format: yaml
  label: phishunt Feed.txt API
  slug: phishunt-io-feed-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-feed-txt-api-openapi.yml
- filename: phishunt-io-search-json-api-openapi.yml
  format: yaml
  label: phishunt Search.json API
  slug: phishunt-io-search-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-search-json-api-openapi.yml
- filename: phishunt-io-stix-api-openapi.yml
  format: yaml
  label: phishunt Stix API
  slug: phishunt-io-stix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-stix-api-openapi.yml
consequence_counts:
  read: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: phishunt Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'phishunt exposes 15 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: phishunt
provider_slug: phishunt-io
slug: phishunt-io-agentic-access
source_filename: phishunt-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/phishunt-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 15\n  by_consequence:\n    read: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/domains\n  method: get\n  operationId: getDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domains/{uuid}/related\n  method: get\n  operationId: getDomainRelated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns\n  method: get\n  operationId:\
  \ getCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{id}\n  method: get\n  operationId: getCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{id}/export\n  method: get\n  operationId: exportCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/brands/{slug}.json\n  method: get\n  operationId: getBrandMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/certs/{cert}.json\n  method: get\n  operationId: getCertMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search.json\n  method: get\n  operationId: searchDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/enrich/{uuid}/\n  method: get\n  operationId: getDomainEnrichment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analyze\n  method: get\n  operationId: analyzeUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analyze/deep\n  method: get\n  operationId: analyzeUrlDeep\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed.json\n  method: get\n  operationId:\
  \ getFeedJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed.csv\n  method: get\n  operationId: getFeedCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed.txt\n  method: get\n  operationId: getFeedTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stix/bundle.json\n  method: get\n  operationId: getStixBundle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/phishunt-io/agentic-access/phishunt-io-agentic-access.yml
summary_line: 15 operations
tags:
- Security
- Threat Intelligence
- Phishing
- Open Source
- Real-Time
- Community
---
