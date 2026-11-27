---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 4
api_specs:
- filename: howgooditcanget-com-clarity-os-api-openapi.yml
  format: yaml
  label: How Good It Can Get Clarity OS API
  slug: howgooditcanget-com-clarity-os-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howgooditcanget-com/openapi/howgooditcanget-com-clarity-os-api-openapi.yml
- filename: howgooditcanget-com-clarity-os-mcp-api-openapi.yml
  format: yaml
  label: How Good It Can Get Clarity OS MCP API
  slug: howgooditcanget-com-clarity-os-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howgooditcanget-com/openapi/howgooditcanget-com-clarity-os-mcp-api-openapi.yml
- filename: howgooditcanget-com-health-api-openapi.yml
  format: yaml
  label: How Good It Can Get Health API
  slug: howgooditcanget-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howgooditcanget-com/openapi/howgooditcanget-com-health-api-openapi.yml
- filename: howgooditcanget-com-knowledge-api-openapi.yml
  format: yaml
  label: How Good It Can Get Knowledge API
  slug: howgooditcanget-com-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howgooditcanget-com/openapi/howgooditcanget-com-knowledge-api-openapi.yml
- filename: howgooditcanget-com-mcp-api-openapi.yml
  format: yaml
  label: How Good It Can Get MCP API
  slug: howgooditcanget-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howgooditcanget-com/openapi/howgooditcanget-com-mcp-api-openapi.yml
consequence_counts:
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: How Good It Can Get Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'How Good It Can Get exposes 6 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: How Good It Can Get
provider_slug: howgooditcanget-com
slug: howgooditcanget-com-agentic-access
source_filename: howgooditcanget-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/howgooditcanget-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 2\n    connected: 4\n  by_consequence:\n    write: 2\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /clarity\n  method: post\n  operationId: executeClarityOS\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: getMcpManifest\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: callClarityOsMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge/item/{knowledge_id}\n  method: get\n  operationId: getIndividualHGICGKnowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge/bulk-snapshot\n  method: get\n  operationId: getBulkHGICGKnowledgeSnapshot\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/howgooditcanget-com/agentic-access/howgooditcanget-com-agentic-access.yml
summary_line: 6 operations · 2 acting
tags:
- Company
- Real-Time
- Pattern-Interruption
- Clarity-Protocol
- Business Intelligence
---
