---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 7
api_specs:
- filename: microsoft-365-copilot-connectors-api-openapi.yml
  format: yaml
  label: Microsoft 365 Copilot Connectors API
  slug: microsoft-365-copilot-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-365-copilot/openapi/microsoft-365-copilot-connectors-api-openapi.yml
- filename: microsoft-365-copilot-external-items-api-openapi.yml
  format: yaml
  label: Microsoft 365 Copilot External Items API
  slug: microsoft-365-copilot-external-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-365-copilot/openapi/microsoft-365-copilot-external-items-api-openapi.yml
- filename: microsoft-365-copilot-search-api-openapi.yml
  format: yaml
  label: Microsoft 365 Copilot Search API
  slug: microsoft-365-copilot-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-365-copilot/openapi/microsoft-365-copilot-search-api-openapi.yml
- filename: microsoft-365-copilot-user-content-api-openapi.yml
  format: yaml
  label: Microsoft 365 Copilot User Content API
  slug: microsoft-365-copilot-user-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-365-copilot/openapi/microsoft-365-copilot-user-content-api-openapi.yml
- filename: microsoft-365-copilot-copilot-aiinteractionhistory-api-openapi.yml
  format: yaml
  label: Microsoft 365 Copilot Copilot.ai Interaction History API
  slug: microsoft-365-copilot-copilot-aiinteractionhistory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-365-copilot/openapi/microsoft-365-copilot-copilot-aiinteractionhistory-api-openapi.yml
- filename: microsoft-365-copilot-copilot-aiuser-api-openapi.yml
  format: yaml
  label: Microsoft 365 Copilot Copilot.ai User API
  slug: microsoft-365-copilot-copilot-aiuser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-365-copilot/openapi/microsoft-365-copilot-copilot-aiuser-api-openapi.yml
- filename: microsoft-365-copilot-copilot-copilotadmin-api-openapi.yml
  format: yaml
  label: Microsoft 365 Copilot Copilot.copilot Admin API
  slug: microsoft-365-copilot-copilot-copilotadmin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-365-copilot/openapi/microsoft-365-copilot-copilot-copilotadmin-api-openapi.yml
- filename: microsoft-365-copilot-copilot-copilotreportroot-api-openapi.yml
  format: yaml
  label: Microsoft 365 Copilot Copilot.copilot Report Root API
  slug: microsoft-365-copilot-copilot-copilotreportroot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-365-copilot/openapi/microsoft-365-copilot-copilot-copilotreportroot-api-openapi.yml
- filename: microsoft-365-copilot-copilot-copilotroot-actions-api-openapi.yml
  format: yaml
  label: Microsoft 365 Copilot Copilot.copilot Root.Actions API
  slug: microsoft-365-copilot-copilot-copilotroot-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-365-copilot/openapi/microsoft-365-copilot-copilot-copilotroot-actions-api-openapi.yml
- filename: microsoft-365-copilot-copilot-copilotroot-api-openapi.yml
  format: yaml
  label: Microsoft 365 Copilot Copilot.copilot Root API
  slug: microsoft-365-copilot-copilot-copilotroot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-365-copilot/openapi/microsoft-365-copilot-copilot-copilotroot-api-openapi.yml
consequence_counts:
  read: 7
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Microsoft 365 Copilot Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Microsoft 365 Copilot exposes 13 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Microsoft 365 Copilot
provider_slug: microsoft-365-copilot
slug: microsoft-365-copilot-agentic-access
source_filename: microsoft-365-copilot-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/microsoft-365-copilot-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 7\n    acting: 6\n  by_consequence:\n    read: 7\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/messages\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/drive/root/children\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/connections\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/connections\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /external/connections/{connection-id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /external/connections/{connection-id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /external/connections/{connection-id}/schema\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/connections/{connection-id}/schema\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /external/connections/{connection-id}/items/{item-id}\n  method: put\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /external/connections/{connection-id}/items/{item-id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search/query\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/microsoft-365-copilot/agentic-access/microsoft-365-copilot-agentic-access.yml
summary_line: 13 operations · 6 acting
tags:
- Artificial Intelligence
- Copilot
- Enterprise
- LLM
- Microsoft 365
- Natural Language Processing
- Productivity
---
