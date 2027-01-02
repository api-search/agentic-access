---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: pokt-agent-com-health-api-openapi.yml
  format: yaml
  label: POKT Agent tools Health API
  slug: pokt-agent-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokt-agent-com/openapi/pokt-agent-com-health-api-openapi.yml
- filename: pokt-agent-com-network-api-openapi.yml
  format: yaml
  label: POKT Agent tools Network API
  slug: pokt-agent-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokt-agent-com/openapi/pokt-agent-com-network-api-openapi.yml
- filename: pokt-agent-com-settlement-api-openapi.yml
  format: yaml
  label: POKT Agent tools Settlement API
  slug: pokt-agent-com-settlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokt-agent-com/openapi/pokt-agent-com-settlement-api-openapi.yml
- filename: pokt-agent-com-supplier-api-openapi.yml
  format: yaml
  label: POKT Agent tools Supplier API
  slug: pokt-agent-com-supplier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokt-agent-com/openapi/pokt-agent-com-supplier-api-openapi.yml
- filename: pokt-agent-com-version-api-openapi.yml
  format: yaml
  label: POKT Agent tools Version API
  slug: pokt-agent-com-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokt-agent-com/openapi/pokt-agent-com-version-api-openapi.yml
consequence_counts:
  read: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: POKT Agent tools Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'POKT Agent tools exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: POKT Agent tools
provider_slug: pokt-agent-com
slug: pokt-agent-com-agentic-access
source_filename: pokt-agent-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/pokt-agent-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 5\n    acting: 1\n  by_consequence:\n    read: 5\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/version\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settlement\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/supplier/{operator}/economics\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/network/suppliers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/supplier/{operator}/ops\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pokt-agent-com/agentic-access/pokt-agent-com-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Company
- Blockchain
- Settlement
- Agent
- Infrastructure
- API
---
