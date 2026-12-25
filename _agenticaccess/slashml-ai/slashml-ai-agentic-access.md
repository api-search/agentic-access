---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 17
api_specs:
- filename: slashml-ai-batch-operations-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Batch Operations API
  slug: slashml-ai-batch-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-batch-operations-api-openapi.yml
- filename: slashml-ai-consolidation-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Consolidation API
  slug: slashml-ai-consolidation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-consolidation-api-openapi.yml
- filename: slashml-ai-embodied-robotics-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Embodied Robotics API
  slug: slashml-ai-embodied-robotics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-embodied-robotics-api-openapi.yml
- filename: slashml-ai-health-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Health API
  slug: slashml-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-health-api-openapi.yml
- filename: slashml-ai-mem0-compatible-memories-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Mem0-Compatible Memories API
  slug: slashml-ai-mem0-compatible-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-mem0-compatible-memories-api-openapi.yml
- filename: slashml-ai-ml-native-engine-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) / ml Native Engine API
  slug: slashml-ai-ml-native-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-ml-native-engine-api-openapi.yml
- filename: slashml-ai-platform-control-plane-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Platform Control Plane API
  slug: slashml-ai-platform-control-plane-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-platform-control-plane-api-openapi.yml
- filename: slashml-ai-redaction-per-agent-access-control-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Redaction & Per-Agent Access Control API
  slug: slashml-ai-redaction-per-agent-access-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-redaction-per-agent-access-control-api-openapi.yml
- filename: slashml-ai-stateful-decisions-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Stateful Decisions API
  slug: slashml-ai-stateful-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-stateful-decisions-api-openapi.yml
- filename: slashml-ai-swarm-memory-guardrails-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Swarm Memory & Guardrails API
  slug: slashml-ai-swarm-memory-guardrails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-swarm-memory-guardrails-api-openapi.yml
consequence_counts:
  read: 17
  safety-critical: 13
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 13
kind: agentic-access
layout: agentic-access
method: generated
name: SlashML (/ ml) Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/orgs/organizations/
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/orgs/organizations/{org_id}/projects/
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/webhooks/projects/{project_id}/webhooks/
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/agents/
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/agents/revoke-all
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/agents/{agent_id}/
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/agents/{agent_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/exports/
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/feedback/
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/memory/purge
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/memory/redact
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/memory/redact/policy
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/memory/undo
operation_count: 49
overview: 'SlashML (/ ml) exposes 49 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 19 write, and 13 safety-critical.


  13 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SlashML (/ ml)
provider_slug: slashml-ai
slug: slashml-ai-agentic-access
source_filename: slashml-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/slashml-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 49\n  by_action_class:\n    connected: 17\n    acting: 32\n  by_consequence:\n    read: 17\n    write: 19\n    safety-critical: 13\n  human_in_the_loop_required: 13\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memory/ingest\n  method: post\n  operationId: slashmlIngest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/query\n  method: post\n  operationId: slashmlQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/forget\n  method: post\n  operationId: slashmlForgetPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/forget\n  method: delete\n  operationId: slashmlForget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/intervene\n  method: post\n  operationId: slashmlIntervene\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/status\n  method: get\n  operationId: slashmlStatusGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memory/status\n  method: post\n  operationId: slashmlStatusPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/redact\n  method: post\n  operationId: slashmlRedactMemory\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/memory/redact/policy\n  method: get\n  operationId: getRedactionPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memory/redact/policy\n  method: put\n  operationId: updateRedactionPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/memory/redact/preview\n  method: post\n  operationId: previewRedactionPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memory/purge\n  method: post\n  operationId: slashmlPurgeMemories\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/memory/undo\n  method: post\n  operationId: slashmlUndoLifecycleMutation\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange:\
  \ true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/agents/\n  method: get\n  operationId: listAgentPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/\n  method: post\n  operationId: upsertAgentPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/agents/{agent_id}/\n  method: delete\n  operationId: deleteAgentPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange:\
  \ true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/memories/\n  method: post\n  operationId: addMemories\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/\n  method: get\n  operationId: listMemories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memories/\n  method: delete\n  operationId: deleteAllMemories\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /v2/memories/search/\n  method: post\n  operationId: searchMemoriesV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memories/{memory_id}/\n  method: get\n  operationId: getMemory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memories/{memory_id}/\n  method: put\n  operationId: updateMemory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/{memory_id}/\n  method: delete\n  operationId: deleteMemory\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/{memory_id}/history/\n  method: get\n  operationId: getMemoryHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batch/\n  method: put\n  operationId: batchUpdateMemories\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batch/\n  method: delete\n  operationId: batchDeleteMemories\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orgs/organizations/\n  method: post\n  operationId: createOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/orgs/organizations/\n  method: get\n  operationId: listOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/organizations/{org_id}/projects/\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/orgs/organizations/{org_id}/projects/\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/\n  method: get\n  operationId: listEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/projects/{project_id}/webhooks/\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n\
  \    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/webhooks/projects/{project_id}/webhooks/\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exports/\n  method: post\n  operationId: createExport\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/exports/\n  method: get\n  operationId: getExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feedback/\n  method: post\n  operationId: submitFeedback\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/memories/consolidate/\n  method: post\n  operationId: consolidateMemories\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robotics/observations\n  method: post\n  operationId: roboticsAddObservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/robotics/where_is/{object_name}\n  method: get\n  operationId: roboticsWhereIs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robotics/trajectory/{object_name}\n  method: get\n  operationId: roboticsTrajectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robotics/affordance/{action}\n  method: get\n  operationId: roboticsAffordance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robotics/search\n  method: post\n  operationId: roboticsSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}/tokens\n  method: post\n  operationId: mintAgentToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}/revoke\n  method: post\n  operationId: revokeAgentTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/agents/revoke-all\n  method: post\n  operationId: revokeAllAgentTokens\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/memory/promote\n  method: post\n  operationId: promoteSwarmRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decide\n  method: post\n  operationId: decideStateful\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/systemone\n  method: post\n  operationId:\
  \ decideSystemOne\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/slashml-ai/agentic-access/slashml-ai-agentic-access.yml
summary_line: 49 operations · 32 acting · 13 human-in-the-loop
tags:
- Company
- AI Agents
- Agent Memory
- Context Engineering
- Model Context Protocol
- Redaction
- Code Search
- Developer Tools
---
