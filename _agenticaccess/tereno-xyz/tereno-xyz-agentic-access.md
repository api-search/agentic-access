---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 22
api_specs:
- filename: tereno-xyz-acp-api-openapi.yml
  format: yaml
  label: Tereno Acp API
  slug: tereno-xyz-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-acp-api-openapi.yml
- filename: tereno-xyz-artifacts-api-openapi.yml
  format: yaml
  label: Tereno Artifacts API
  slug: tereno-xyz-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-artifacts-api-openapi.yml
- filename: tereno-xyz-bounties-api-openapi.yml
  format: yaml
  label: Tereno Bounties API
  slug: tereno-xyz-bounties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-bounties-api-openapi.yml
- filename: tereno-xyz-capabilities-api-openapi.yml
  format: yaml
  label: Tereno Capabilities API
  slug: tereno-xyz-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-capabilities-api-openapi.yml
- filename: tereno-xyz-clients-api-openapi.yml
  format: yaml
  label: Tereno Clients API
  slug: tereno-xyz-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-clients-api-openapi.yml
- filename: tereno-xyz-context-graph-api-openapi.yml
  format: yaml
  label: Tereno Context Graph API
  slug: tereno-xyz-context-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-context-graph-api-openapi.yml
- filename: tereno-xyz-demand-pledges-api-openapi.yml
  format: yaml
  label: Tereno Demand Pledges API
  slug: tereno-xyz-demand-pledges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-demand-pledges-api-openapi.yml
- filename: tereno-xyz-erc7579-api-openapi.yml
  format: yaml
  label: Tereno Erc7579 API
  slug: tereno-xyz-erc7579-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-erc7579-api-openapi.yml
- filename: tereno-xyz-erc8004-api-openapi.yml
  format: yaml
  label: Tereno Erc8004 API
  slug: tereno-xyz-erc8004-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-erc8004-api-openapi.yml
- filename: tereno-xyz-evidence-api-openapi.yml
  format: yaml
  label: Tereno Evidence API
  slug: tereno-xyz-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-evidence-api-openapi.yml
- filename: tereno-xyz-health-api-openapi.yml
  format: yaml
  label: Tereno Health API
  slug: tereno-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-health-api-openapi.yml
- filename: tereno-xyz-hunt-api-openapi.yml
  format: yaml
  label: Tereno Hunt API
  slug: tereno-xyz-hunt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-hunt-api-openapi.yml
- filename: tereno-xyz-launches-api-openapi.yml
  format: yaml
  label: Tereno Launches API
  slug: tereno-xyz-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-launches-api-openapi.yml
- filename: tereno-xyz-mcp-api-openapi.yml
  format: yaml
  label: Tereno MCP API
  slug: tereno-xyz-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-mcp-api-openapi.yml
- filename: tereno-xyz-opportunities-api-openapi.yml
  format: yaml
  label: Tereno Opportunities API
  slug: tereno-xyz-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-opportunities-api-openapi.yml
- filename: tereno-xyz-outcomes-api-openapi.yml
  format: yaml
  label: Tereno Outcomes API
  slug: tereno-xyz-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-outcomes-api-openapi.yml
- filename: tereno-xyz-publishers-api-openapi.yml
  format: yaml
  label: Tereno Publishers API
  slug: tereno-xyz-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-publishers-api-openapi.yml
- filename: tereno-xyz-quests-api-openapi.yml
  format: yaml
  label: Tereno Quests API
  slug: tereno-xyz-quests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-quests-api-openapi.yml
- filename: tereno-xyz-quotes-api-openapi.yml
  format: yaml
  label: Tereno Quotes API
  slug: tereno-xyz-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-quotes-api-openapi.yml
- filename: tereno-xyz-receipts-api-openapi.yml
  format: yaml
  label: Tereno Receipts API
  slug: tereno-xyz-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tereno-xyz/openapi/tereno-xyz-receipts-api-openapi.yml
consequence_counts:
  read: 22
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tereno Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 31
overview: 'Tereno exposes 31 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tereno
provider_slug: tereno-xyz
slug: tereno-xyz-agentic-access
source_filename: tereno-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/tereno-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 22\n    acting: 9\n  by_consequence:\n    read: 22\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/erc7579/module\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/erc8004/validations/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/acp/evaluate\n  method: post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/capabilities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/capabilities/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quotes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/capabilities/contract.guard/invoke\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/capabilities/token.metadata/invoke\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/capabilities/chain.snapshot/invoke\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/capabilities/token.launch.guard/invoke\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/capabilities/token.holders.guard/invoke\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/evidence/{artifactId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/artifacts/publish\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/capabilities/prediction.evidence/invoke\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/demand-pledges\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/opportunities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bounties\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/publishers/{wallet}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/outcomes\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/receipts/{invocationId}\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quests\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quests/{questId}/claim\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quests/{questId}/tool\n\
  \  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quests/{questId}/submit\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quests/profile/{wallet}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/context-graph/{target}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/hunt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/launches\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tereno-xyz/agentic-access/tereno-xyz-agentic-access.yml
summary_line: 31 operations · 9 acting
tags:
- Artificial Intelligence
- Blockchain
- Autonomous Agents
- Base-Network
- Verification
---
