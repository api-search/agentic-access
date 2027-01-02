---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 15
api_specs:
- filename: getcoherence-io-activity-api-openapi.yml
  format: yaml
  label: Coherence Activity API
  slug: getcoherence-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-activity-api-openapi.yml
- filename: getcoherence-io-agents-api-openapi.yml
  format: yaml
  label: Coherence Agents API
  slug: getcoherence-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-agents-api-openapi.yml
- filename: getcoherence-io-identity-api-openapi.yml
  format: yaml
  label: Coherence Identity API
  slug: getcoherence-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-identity-api-openapi.yml
- filename: getcoherence-io-meta-api-openapi.yml
  format: yaml
  label: Coherence Meta API
  slug: getcoherence-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-meta-api-openapi.yml
- filename: getcoherence-io-modules-api-openapi.yml
  format: yaml
  label: Coherence Modules API
  slug: getcoherence-io-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-modules-api-openapi.yml
- filename: getcoherence-io-records-api-openapi.yml
  format: yaml
  label: Coherence Records API
  slug: getcoherence-io-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-records-api-openapi.yml
- filename: getcoherence-io-references-api-openapi.yml
  format: yaml
  label: Coherence References API
  slug: getcoherence-io-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-references-api-openapi.yml
- filename: getcoherence-io-search-api-openapi.yml
  format: yaml
  label: Coherence Search API
  slug: getcoherence-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-search-api-openapi.yml
consequence_counts:
  read: 15
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Coherence Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Coherence exposes 21 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Coherence
provider_slug: getcoherence-io
slug: getcoherence-io-agentic-access
source_filename: getcoherence-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/getcoherence-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 15\n    acting: 6\n  by_consequence:\n    read: 15\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: getIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules\n  method: get\n  operationId:\
  \ listModules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleSlug}/fields\n  method: get\n  operationId: listModuleFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleSlug}\n  method: get\n  operationId: getModuleSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleSlug}/views\n  method: get\n  operationId: listModuleViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleSlug}/records\n  method: get\n  operationId: listRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleSlug}/records\n  method: post\n  operationId: createRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleSlug}/records/{recordId}\n  method: get\n  operationId: getRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleSlug}/records/{recordId}\n  method: patch\n  operationId: updateRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /modules/{moduleSlug}/records/{recordId}\n  method: delete\n  operationId: deleteRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleSlug}/records/bulk\n  method: post\n  operationId: bulkUpdateRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleSlug}/records/bulk-delete\n  method: post\n  operationId: bulkDeleteRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleSlug}/references\n  method: get\n  operationId: listModuleReferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleSlug}/references/{referenceSlug}/records/{recordId}\n  method: get\n  operationId: getLinkedRecordIds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleSlug}/references/{referenceSlug}/picker\n  method: get\n  operationId: getReferencePicker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  operationId: search\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /activity\n  method: get\n  operationId: listWorkspaceActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleSlug}/activity\n  method: get\n  operationId: listModuleActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleSlug}/records/{recordId}/activity\n  method: get\n  operationId: listRecordActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/messages\n  method: post\n  operationId: chatWithAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/getcoherence-io/agentic-access/getcoherence-io-agentic-access.yml
summary_line: 21 operations · 6 acting
tags:
- Company
- CRM
- XRM
- Customer Operations
- AI Agents
- Email
- Calendar
- Workflow Automation
- MCP
- No-Code
---
