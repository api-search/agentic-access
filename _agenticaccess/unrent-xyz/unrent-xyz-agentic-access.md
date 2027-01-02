---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: unrent-xyz-embed-api-openapi.yml
  format: yaml
  label: UNRENT Embed API
  slug: unrent-xyz-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unrent-xyz/openapi/unrent-xyz-embed-api-openapi.yml
- filename: unrent-xyz-portfolio-api-openapi.yml
  format: yaml
  label: UNRENT Portfolio API
  slug: unrent-xyz-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unrent-xyz/openapi/unrent-xyz-portfolio-api-openapi.yml
- filename: unrent-xyz-reclaim-api-openapi.yml
  format: yaml
  label: UNRENT Reclaim API
  slug: unrent-xyz-reclaim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unrent-xyz/openapi/unrent-xyz-reclaim-api-openapi.yml
- filename: unrent-xyz-rent-status-api-openapi.yml
  format: yaml
  label: UNRENT Rent Status API
  slug: unrent-xyz-rent-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unrent-xyz/openapi/unrent-xyz-rent-status-api-openapi.yml
- filename: unrent-xyz-scan-api-openapi.yml
  format: yaml
  label: UNRENT Scan API
  slug: unrent-xyz-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unrent-xyz/openapi/unrent-xyz-scan-api-openapi.yml
consequence_counts:
  read: 3
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: UNRENT Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'UNRENT exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: UNRENT
provider_slug: unrent-xyz
slug: unrent-xyz-agentic-access
source_filename: unrent-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/unrent-xyz-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 3\n    acting: 4\n  by_consequence:\n    read: 3\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /rent-status\n  method: get\n  operationId: getRentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scan\n  method: post\n  operationId: scanWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio\n  method: post\n  operationId: scanPortfolio\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reclaim/build\n  method: post\n  operationId: buildReclaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reclaim/submit\n  method: post\n  operationId: submitReclaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embed/scan\n  method: post\n  operationId: embedScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embed/build\n  method: post\n  operationId: embedBuild\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/unrent-xyz/agentic-access/unrent-xyz-agentic-access.yml
summary_line: 7 operations · 4 acting
tags:
- Blockchain
- Solana
- Finance
- Cryptocurrency
- Reclamation
---
