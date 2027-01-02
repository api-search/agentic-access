---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 20
api_specs:
- filename: abliteration-ai-administration-api-openapi.yml
  format: yaml
  label: Abliteration Administration API
  slug: abliteration-ai-administration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-administration-api-openapi.yml
- filename: abliteration-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Abliteration Chat Completions API
  slug: abliteration-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-chat-completions-api-openapi.yml
- filename: abliteration-ai-credits-api-openapi.yml
  format: yaml
  label: Abliteration Credits API
  slug: abliteration-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-credits-api-openapi.yml
- filename: abliteration-ai-health-api-openapi.yml
  format: yaml
  label: Abliteration Health API
  slug: abliteration-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-health-api-openapi.yml
- filename: abliteration-ai-messages-api-openapi.yml
  format: yaml
  label: Abliteration Messages API
  slug: abliteration-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-messages-api-openapi.yml
- filename: abliteration-ai-models-api-openapi.yml
  format: yaml
  label: Abliteration Models API
  slug: abliteration-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-models-api-openapi.yml
- filename: abliteration-ai-responses-api-openapi.yml
  format: yaml
  label: Abliteration Responses API
  slug: abliteration-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-responses-api-openapi.yml
consequence_counts:
  read: 20
  safety-critical: 2
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Abliteration Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/organization/admin_api_keys/{api_key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/organization/projects/{project_id}/api_keys/{api_key_id}
operation_count: 41
overview: 'Abliteration exposes 41 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 19 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Abliteration
provider_slug: abliteration-ai
slug: abliteration-ai-agentic-access
source_filename: abliteration-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/abliteration-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 20\n    acting: 21\n  by_consequence:\n    read: 20\n    write: 19\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /health/live\n  method: get\n  operationId: healthLive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages\n  method: post\n  operationId: createMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/count_tokens\n  method: post\n  operationId: countMessageTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization\n  method: get\n  operationId: retrieveOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/admin_api_keys\n  method: get\n  operationId: listAdminApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/admin_api_keys\n  method: post\n  operationId: createAdminApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/admin_api_keys/{api_key_id}\n  method: delete\n  operationId: deleteAdminApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/organization/admin_api_keys/{api_key_id}\n  method: get\n  operationId: retrieveAdminApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/balance\n  method: get\n  operationId: retrieveOrganizationBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/costs\n\
  \  method: get\n  operationId: retrieveOrganizationCosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/policies\n  method: get\n  operationId: listPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/policies\n  method: post\n  operationId: createPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/policies/{policy_id}\n  method: delete\n  operationId: deletePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/policies/{policy_id}\n  method: get\n  operationId: retrievePolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/policies/{policy_id}\n  method: patch\n  operationId: updatePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/policies/{policy_id}/pause\n  method: post\n  operationId: pausePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/policies/{policy_id}/publish\n  method: post\n  operationId: publishPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/policies/{policy_id}/resume\n  method: post\n  operationId: resumePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/policies/{policy_id}/versions\n  method: get\n  operationId: listPolicyVersions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/policies/{policy_id}/versions/{version}\n  method: get\n  operationId: retrievePolicyVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/projects/{project_id}\n\
  \  method: get\n  operationId: retrieveProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/projects/{project_id}\n  method: post\n  operationId: updateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/projects/{project_id}/api_keys\n  method: get\n  operationId: listProjectApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/projects/{project_id}/api_keys\n  method: post\n  operationId: createProjectApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/projects/{project_id}/api_keys/{api_key_id}\n  method: delete\n  operationId: deleteProjectApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/organization/projects/{project_id}/api_keys/{api_key_id}\n  method: get\n  operationId: retrieveProjectApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/projects/{project_id}/archive\n  method: post\n  operationId:\
  \ archiveProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/projects/{project_id}/effective_policies\n  method: get\n  operationId: listEffectivePolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/projects/{project_id}/spend_limit\n  method: delete\n  operationId: deleteProjectSpendLimit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/projects/{project_id}/spend_limit\n\
  \  method: get\n  operationId: retrieveProjectSpendLimit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/projects/{project_id}/spend_limit\n  method: post\n  operationId: updateProjectSpendLimit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/spend_limit\n  method: delete\n  operationId: deleteOrganizationSpendLimit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/spend_limit\n\
  \  method: get\n  operationId: retrieveOrganizationSpendLimit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/spend_limit\n  method: post\n  operationId: updateOrganizationSpendLimit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/usage/completions\n  method: get\n  operationId: retrieveOrganizationUsageCompletions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/responses\n  method: post\n  operationId: createResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/abliteration-ai/agentic-access/abliteration-ai-agentic-access.yml
summary_line: 41 operations · 21 acting · 2 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Large Language Models
- Inference
- Cybersecurity
- Red Teaming
- Guardrails
- OpenAI Compatible
- MCP
---
