---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 7
api_specs:
- filename: newspacemarket-com-openapi.json
  format: json
  label: NewSpace Market MRD API
  slug: newspace-market-mrd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newspacemarket-com/openapi/newspacemarket-com-openapi.json
consequence_counts:
  read: 7
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NewSpace Market Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'NewSpace Market exposes 9 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NewSpace Market
provider_slug: newspacemarket-com
slug: newspacemarket-com-agentic-access
source_filename: newspacemarket-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/newspacemarket-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 7\n    acting: 2\n  by_consequence:\n    read: 7\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /kls/v1/mrd-match\n  method: get\n  operationId: matchComponents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kls/v1/mrd-console\n  method: post\n  operationId: askConsole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kls/v1/mrd-props\n  method: get\n  operationId: explainProperties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kls/v1/mrd-specs\n  method: get\n  operationId: getComponentSpecs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kls/v1/mrd-digest\n  method: get\n  operationId: getDatasheetDigest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kls/v1/mrd-facts\n  method: get\n  operationId: searchDatasheetFacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kls/v1/mrd-datasheet\n\
  \  method: get\n  operationId: askDatasheet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kls/v1/mrd-gaps\n  method: get\n  operationId: findDataGaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kls/v1/mrd-design\n  method: post\n  operationId: designStack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/newspacemarket-com/agentic-access/newspacemarket-com-agentic-access.yml
summary_line: 9 operations · 2 acting
tags:
- Launch Services
- Rideshare
- Satellite marketplace
- Orbital access
- Spacecraft integration
- Launch providers
- Satellite hardware
---
