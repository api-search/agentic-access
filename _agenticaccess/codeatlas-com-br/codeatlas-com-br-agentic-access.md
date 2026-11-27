---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 8
api_specs:
- filename: codeatlas-com-br-contact-api-openapi.yml
  format: yaml
  label: CodeAtlas Contact API
  slug: codeatlas-com-br-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeatlas-com-br/openapi/codeatlas-com-br-contact-api-openapi.yml
- filename: codeatlas-com-br-discovery-api-openapi.yml
  format: yaml
  label: CodeAtlas Discovery API
  slug: codeatlas-com-br-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeatlas-com-br/openapi/codeatlas-com-br-discovery-api-openapi.yml
- filename: codeatlas-com-br-exports-api-openapi.yml
  format: yaml
  label: CodeAtlas Exports API
  slug: codeatlas-com-br-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeatlas-com-br/openapi/codeatlas-com-br-exports-api-openapi.yml
- filename: codeatlas-com-br-oauth-api-openapi.yml
  format: yaml
  label: CodeAtlas OAuth API
  slug: codeatlas-com-br-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeatlas-com-br/openapi/codeatlas-com-br-oauth-api-openapi.yml
- filename: codeatlas-com-br-system-api-openapi.yml
  format: yaml
  label: CodeAtlas System API
  slug: codeatlas-com-br-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeatlas-com-br/openapi/codeatlas-com-br-system-api-openapi.yml
consequence_counts:
  read: 8
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: CodeAtlas Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth2/revoke
operation_count: 14
overview: 'CodeAtlas exposes 14 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 5 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CodeAtlas
provider_slug: codeatlas-com-br
slug: codeatlas-com-br-agentic-access
source_filename: codeatlas-com-br-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/codeatlas-com-br-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 8\n    acting: 6\n  by_consequence:\n    read: 8\n    write: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /services\n  method: get\n  operationId: listServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /services/{slug}\n  method: get\n  operationId: getService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n\
  \  method: get\n  operationId: getApiHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /services/batch\n  method: post\n  operationId: batchGetServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact-requests\n  method: post\n  operationId: createContactRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exports\n  method: post\n  operationId: createExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exports/{id}\n  method: get\n  operationId: getExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports/{id}/download\n  method: get\n  operationId: downloadExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth2/register\n  method: post\n  operationId: registerOAuthClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /oauth2/token\n  method: post\n  operationId: issueAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth2/revoke\n  method: post\n  operationId: revokeAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /agent/identity\n  method: get\n  operationId: getAgentIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /agent/identity\n  method: post\n  operationId: registerServiceAuth\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/auth\n  method: get\n  operationId: getAgentAuth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/codeatlas-com-br/agentic-access/codeatlas-com-br-agentic-access.yml
summary_line: 14 operations · 6 acting · 1 human-in-the-loop
tags:
- Company
- Software Development
- Developer Tools
- AI Agents
- MCP
- Custom Software
- Brazil
---
