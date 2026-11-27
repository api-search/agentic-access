---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 16
api_specs:
- filename: getorquesta-com-agent-mesh-api-openapi.yml
  format: yaml
  label: Orquesta Agent Mesh API
  slug: getorquesta-com-agent-mesh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getorquesta-com/openapi/getorquesta-com-agent-mesh-api-openapi.yml
- filename: getorquesta-com-agents-api-openapi.yml
  format: yaml
  label: Orquesta Agents API
  slug: getorquesta-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getorquesta-com/openapi/getorquesta-com-agents-api-openapi.yml
- filename: getorquesta-com-batuta-llm-api-openapi.yml
  format: yaml
  label: Orquesta Batuta LLM API
  slug: getorquesta-com-batuta-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getorquesta-com/openapi/getorquesta-com-batuta-llm-api-openapi.yml
- filename: getorquesta-com-logs-api-openapi.yml
  format: yaml
  label: Orquesta Logs API
  slug: getorquesta-com-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getorquesta-com/openapi/getorquesta-com-logs-api-openapi.yml
- filename: getorquesta-com-projects-api-openapi.yml
  format: yaml
  label: Orquesta Projects API
  slug: getorquesta-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getorquesta-com/openapi/getorquesta-com-projects-api-openapi.yml
- filename: getorquesta-com-prompts-api-openapi.yml
  format: yaml
  label: Orquesta Prompts API
  slug: getorquesta-com-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getorquesta-com/openapi/getorquesta-com-prompts-api-openapi.yml
- filename: getorquesta-com-users-api-openapi.yml
  format: yaml
  label: Orquesta Users API
  slug: getorquesta-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getorquesta-com/openapi/getorquesta-com-users-api-openapi.yml
- filename: getorquesta-com-workstreams-api-openapi.yml
  format: yaml
  label: Orquesta Workstreams API
  slug: getorquesta-com-workstreams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getorquesta-com/openapi/getorquesta-com-workstreams-api-openapi.yml
consequence_counts:
  physical: 1
  read: 16
  safety-critical: 1
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Orquesta Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/projects/{id}/agent-tokens/{tokenId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/projects/{id}/notifications
operation_count: 31
overview: 'Orquesta exposes 31 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 13 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Orquesta
provider_slug: getorquesta-com
slug: getorquesta-com-agentic-access
source_filename: getorquesta-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/getorquesta-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    acting: 15\n    connected: 16\n  by_consequence:\n    write: 13\n    read: 16\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/models\n  method: get\n  operationId: listModels\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompts\n  method: get\n  operationId: listPrompts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompts\n  method: post\n  operationId: createPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/prompts/{id}\n  method: get\n  operationId: getPrompt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompts/{id}\n  method: patch\n  operationId: updatePrompt\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/prompts/{id}/cancel\n  method: post\n  operationId: cancelPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/logs\n  method: get\n  operationId: listLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{id}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{id}/members\n  method: post\n  operationId: addProjectMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{id}/members/{memberId}\n  method: delete\n  operationId: removeProjectMember\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{id}/agent-tokens\n  method: post\n  operationId: createProjectAgentToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{id}/agent-tokens/{tokenId}\n  method: delete\n  operationId: revokeProjectAgentToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /api/v1/projects/{id}/notifications\n  method: post\n  operationId: notifyProjectMember\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents\n  method: get\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{id}/workstreams\n  method: get\n  operationId: listWorkstreams\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{id}/workstreams\n  method: post\n  operationId: createWorkstream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{id}/workstreams/proposals\n  method: get\n  operationId: listWorkstreamProposals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{id}/workstreams/proposals/{proposalId}\n  method: get\n  operationId: getWorkstreamProposal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/projects/{id}/workstreams/{workstreamId}\n  method: get\n  operationId: getWorkstream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{id}/workstreams/{workstreamId}\n  method: patch\n  operationId: updateWorkstream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{id}/workstreams/{workstreamId}\n  method: delete\n  operationId: deleteWorkstream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/organizations/{orgId}/mesh/export\n  method: get\n  operationId: exportMesh\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{orgId}/mesh/plan\n  method: post\n  operationId: planMesh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/{orgId}/mesh/apply\n  method: post\n  operationId: applyMesh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/{orgId}/mesh/plans\n\
  \  method: get\n  operationId: listMeshPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{orgId}/mesh/plans/{planId}\n  method: get\n  operationId: getMeshPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{orgId}/mesh/plans/{planId}\n  method: post\n  operationId: decideMeshPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/getorquesta-com/agentic-access/getorquesta-com-agentic-access.yml
summary_line: 31 operations · 15 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Automation
- Business
- Platform
- Orchestrator
---
