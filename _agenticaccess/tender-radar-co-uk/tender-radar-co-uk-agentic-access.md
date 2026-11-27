---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: tender-radar-co-uk-buyers-api-openapi.yml
  format: yaml
  label: Tender Radar Buyers API
  slug: tender-radar-co-uk-buyers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-radar-co-uk/openapi/tender-radar-co-uk-buyers-api-openapi.yml
- filename: tender-radar-co-uk-contracts-api-openapi.yml
  format: yaml
  label: Tender Radar Contracts API
  slug: tender-radar-co-uk-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-radar-co-uk/openapi/tender-radar-co-uk-contracts-api-openapi.yml
- filename: tender-radar-co-uk-matches-api-openapi.yml
  format: yaml
  label: Tender Radar Matches API
  slug: tender-radar-co-uk-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-radar-co-uk/openapi/tender-radar-co-uk-matches-api-openapi.yml
- filename: tender-radar-co-uk-renewals-api-openapi.yml
  format: yaml
  label: Tender Radar Renewals API
  slug: tender-radar-co-uk-renewals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-radar-co-uk/openapi/tender-radar-co-uk-renewals-api-openapi.yml
- filename: tender-radar-co-uk-suppliers-api-openapi.yml
  format: yaml
  label: Tender Radar Suppliers API
  slug: tender-radar-co-uk-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-radar-co-uk/openapi/tender-radar-co-uk-suppliers-api-openapi.yml
- filename: tender-radar-co-uk-tenders-api-openapi.yml
  format: yaml
  label: Tender Radar Tenders API
  slug: tender-radar-co-uk-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-radar-co-uk/openapi/tender-radar-co-uk-tenders-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tender Radar Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Tender Radar exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tender Radar
provider_slug: tender-radar-co-uk
slug: tender-radar-co-uk-agentic-access
source_filename: tender-radar-co-uk-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/tender-radar-co-uk-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /matches\n  method: get\n  operationId: listMatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /renewals\n  method: get\n  operationId: listRenewals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts\n  method: get\n  operationId: searchContracts\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenders/{ocid}\n  method: get\n  operationId: getTender\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buyers\n  method: get\n  operationId: getBuyer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /suppliers\n  method: get\n  operationId: findSuppliers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tender-radar-co-uk/agentic-access/tender-radar-co-uk-agentic-access.yml
summary_line: 6 operations
tags:
- Company
- Public Sector
- Procurement
- Data Aggregation
- United Kingdom
---
