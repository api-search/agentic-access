---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 17
api_specs:
- filename: tlders-com-account-api-openapi.yml
  format: yaml
  label: TLDers Account API
  slug: tlders-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-account-api-openapi.yml
- filename: tlders-com-availability-api-openapi.yml
  format: yaml
  label: TLDers Availability API
  slug: tlders-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-availability-api-openapi.yml
- filename: tlders-com-bulk-api-openapi.yml
  format: yaml
  label: TLDers Bulk API
  slug: tlders-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-bulk-api-openapi.yml
- filename: tlders-com-domains-api-openapi.yml
  format: yaml
  label: TLDers Domains API
  slug: tlders-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-domains-api-openapi.yml
- filename: tlders-com-promos-api-openapi.yml
  format: yaml
  label: TLDers Promos API
  slug: tlders-com-promos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-promos-api-openapi.yml
- filename: tlders-com-registrars-api-openapi.yml
  format: yaml
  label: TLDers Registrars API
  slug: tlders-com-registrars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-registrars-api-openapi.yml
- filename: tlders-com-tlds-api-openapi.yml
  format: yaml
  label: TLDers TLDs API
  slug: tlders-com-tlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-tlds-api-openapi.yml
consequence_counts:
  read: 17
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TLDers Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'TLDers exposes 18 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TLDers
provider_slug: tlders-com
slug: tlders-com-agentic-access
source_filename: tlders-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/tlders-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 17\n    acting: 1\n  by_consequence:\n    read: 17\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/tlds\n  method: get\n  operationId: listTlds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tlds/{tld}\n  method: get\n  operationId: getTld\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tlds/{tld}/history\n  method: get\n\
  \  operationId: getTldPriceHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare\n  method: get\n  operationId: compareTlds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/registrars\n  method: get\n  operationId: listRegistrars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/registrars/{slug}\n  method: get\n  operationId: getRegistrar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prices\n  method: get\n  operationId: bulkPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/promos\n  method: get\n  operationId: listPromos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/check\n  method: get\n  operationId: checkDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domain/{domain}\n  method: get\n  operationId: domainInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domain/{domain}/whois\n  method: get\n  operationId: domainWhois\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domain/{domain}/dns\n  method: get\n  operationId: domainDns\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domain/{domain}/ssl\n  method: get\n  operationId: domainSsl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domain/{domain}/status\n  method: get\n  operationId: domainStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domains/availability\n  method: post\n  operationId: bulkAvailability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/key\n  method: get\n\
  \  operationId: keyInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/status\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/demo\n  method: get\n  operationId: demo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tlders-com/agentic-access/tlders-com-agentic-access.yml
summary_line: 18 operations · 1 acting
tags:
- Company
- Domain
- Pricing
- Comparison
- TLD
---
