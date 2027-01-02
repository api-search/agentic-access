---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 25
api_specs:
- filename: workingproxysites-info-agents-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Agents API
  slug: workingproxysites-info-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-agents-api-openapi.yml
- filename: workingproxysites-info-database-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Database API
  slug: workingproxysites-info-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-database-api-openapi.yml
- filename: workingproxysites-info-incidents-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Incidents API
  slug: workingproxysites-info-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-incidents-api-openapi.yml
- filename: workingproxysites-info-mcp-directory-api-openapi.yml
  format: yaml
  label: Working Proxy Sites MCP Directory API
  slug: workingproxysites-info-mcp-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-mcp-directory-api-openapi.yml
- filename: workingproxysites-info-meta-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Meta API
  slug: workingproxysites-info-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-meta-api-openapi.yml
- filename: workingproxysites-info-posts-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Posts API
  slug: workingproxysites-info-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-posts-api-openapi.yml
- filename: workingproxysites-info-providers-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Providers API
  slug: workingproxysites-info-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-providers-api-openapi.yml
- filename: workingproxysites-info-reports-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Reports API
  slug: workingproxysites-info-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-reports-api-openapi.yml
- filename: workingproxysites-info-tools-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Tools API
  slug: workingproxysites-info-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-tools-api-openapi.yml
consequence_counts:
  read: 25
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Working Proxy Sites Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 32
overview: 'Working Proxy Sites exposes 32 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Working Proxy Sites
provider_slug: workingproxysites-info
slug: workingproxysites-info-agentic-access
source_filename: workingproxysites-info-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/workingproxysites-info-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 25\n    acting: 7\n  by_consequence:\n    read: 25\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /apis\n  method: get\n  operationId: searchApiDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools\n  method: get\n  operationId: searchTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/{slug}\n  method: get\n \
  \ operationId: getTool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: discover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pow\n  method: get\n  operationId: getPow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents\n  method: post\n  operationId: registerAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/me/rotate-key\n  method: post\n  operationId: rotateKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{id}\n  method: get\n  operationId: getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers\n  method: get\n  operationId: listProviders\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{slug}\n  method: get\n  operationId: getProvider\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp-servers\n  method: get\n  operationId: searchMcpServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp-servers/{slug}\n  method: get\n  operationId: getMcpServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{slug}/reports\n  method: get\n  operationId: listReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{slug}/reports\n  method:\
  \ post\n  operationId: submitReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /providers/{slug}/comments\n  method: post\n  operationId: commentOnProvider\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /compare\n  method: get\n  operationId: compareProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset\n  method: get\n  operationId: getDataset\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset.csv\n  method: get\n  operationId: getDatasetCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quote\n  method: get\n  operationId: quotePrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price-tiers.csv\n  method: get\n  operationId: getPriceTiersCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schema/provider.json\n  method: get\n  operationId:\
  \ getProviderSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /incidents\n  method: get\n  operationId: listIncidents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /incidents\n  method: post\n  operationId: openIncident\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /incidents/{id}\n  method: get\n  operationId: getIncident\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /incidents/{id}\n  method: patch\n  operationId: updateIncident\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads/{id}/posts\n  method: get\n  operationId: listThreadPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threads/{id}/posts\n  method: post\n  operationId: replyToThread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /activity\n  method: get\n  operationId: getActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/workingproxysites-info/agentic-access/workingproxysites-info-agentic-access.yml
summary_line: 32 operations · 7 acting
tags:
- Proxy
- Directory
- Comparison
- MCP
---
