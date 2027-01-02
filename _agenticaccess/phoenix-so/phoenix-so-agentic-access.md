---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 37
api_specs:
- filename: phoenix-so-agents-models-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Agents & models API
  slug: phoenix-so-agents-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-agents-models-api-openapi.yml
- filename: phoenix-so-api-keys-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. API keys API
  slug: phoenix-so-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-api-keys-api-openapi.yml
- filename: phoenix-so-attachments-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Attachments API
  slug: phoenix-so-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-attachments-api-openapi.yml
- filename: phoenix-so-billing-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Billing API
  slug: phoenix-so-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-billing-api-openapi.yml
- filename: phoenix-so-devices-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Devices API
  slug: phoenix-so-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-devices-api-openapi.yml
- filename: phoenix-so-events-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Events API
  slug: phoenix-so-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-events-api-openapi.yml
- filename: phoenix-so-github-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. GitHub API
  slug: phoenix-so-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-github-api-openapi.yml
- filename: phoenix-so-messages-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Messages API
  slug: phoenix-so-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-messages-api-openapi.yml
- filename: phoenix-so-orgs-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Orgs API
  slug: phoenix-so-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-orgs-api-openapi.yml
- filename: phoenix-so-projects-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Projects API
  slug: phoenix-so-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-projects-api-openapi.yml
- filename: phoenix-so-results-artifacts-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Results & artifacts API
  slug: phoenix-so-results-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-results-artifacts-api-openapi.yml
- filename: phoenix-so-saved-agents-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Saved agents API
  slug: phoenix-so-saved-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-saved-agents-api-openapi.yml
- filename: phoenix-so-secrets-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Secrets API
  slug: phoenix-so-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-secrets-api-openapi.yml
- filename: phoenix-so-sessions-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Sessions API
  slug: phoenix-so-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-sessions-api-openapi.yml
- filename: phoenix-so-webhooks-api-openapi.yml
  format: yaml
  label: Phoenix Horizon, Inc. Webhooks API
  slug: phoenix-so-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix-so/openapi/phoenix-so-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 37
  safety-critical: 1
  write: 29
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Phoenix Horizon, Inc. Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /o/{org}/api-keys/{key}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /o/{org}/sessions/{session}/messages
operation_count: 68
overview: 'Phoenix Horizon, Inc. exposes 68 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 37 read, 29 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Phoenix Horizon, Inc.
provider_slug: phoenix-so
slug: phoenix-so-agentic-access
source_filename: phoenix-so-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/phoenix-so-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 68\n  by_action_class:\n    connected: 37\n    acting: 31\n  by_consequence:\n    read: 37\n    write: 29\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /o/{org}/p\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/p\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/p/{project}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/p/{project}\n  method: patch\n  operationId: updateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/sessions\n  method: get\n  operationId: listSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/sessions\n  method: post\n  operationId: createSession\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/sessions/{session}\n  method: get\n  operationId: getSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/sessions/{session}/cancel\n  method: post\n  operationId: cancelSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/sessions/{session}/events\n  method: get\n  operationId: streamSession\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/sessions/{session}/messages\n  method: get\n  operationId: getSessionMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/sessions/{session}/messages\n  method: post\n  operationId: postSessionMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/sessions/{session}/artifacts/{name}\n  method: get\n  operationId: getSessionArtifact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /o/{org}/sessions/{session}/attachments/{id}\n  method: get\n  operationId: getSessionAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/p/{project}/sessions\n  method: get\n  operationId: listProjectSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/p/{project}/sessions\n  method: post\n  operationId: createProjectSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/p/{project}/sessions/{session}/changes\n  method: get\n  operationId: getSessionChanges\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/p/{project}/sessions/{session}/artifacts\n  method: get\n  operationId: listSessionArtifacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/p/{project}/sessions/{session}/turns\n  method: get\n  operationId: listTurns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/p/{project}/sessions/{session}/turns/{turn}\n  method: get\n  operationId: getTurn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/api-keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/api-keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/api-keys/{key}\n  method: patch\n  operationId: updateApiKeyWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/api-keys/{key}\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /o/{org}/api-keys/{key}/rotate\n  method: post\n  operationId: rotateApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/agents/available\n  method: get\n  operationId: getAgentsAvailable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/audit-logs\n  method: get\n  operationId: listOrgAuditLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /o/{org}/billing\n  method: get\n  operationId: getOrgBilling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/agents\n  method: get\n  operationId: listSavedAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/agents\n  method: post\n  operationId: createSavedAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/agents/{agent}\n  method: get\n  operationId: getSavedAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /o/{org}/agents/{agent}\n  method: patch\n  operationId: updateSavedAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/agents/{agent}\n  method: delete\n  operationId: deleteSavedAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/agents/{agent}/connections\n  method: get\n  operationId: listAgentConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/agents/{agent}/connections\n\
  \  method: post\n  operationId: createAgentConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/agents/{agent}/connections/{connection}\n  method: get\n  operationId: getAgentConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/agents/{agent}/connections/{connection}\n  method: delete\n  operationId: deleteAgentConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/secrets\n\
  \  method: get\n  operationId: listSecrets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/secrets\n  method: post\n  operationId: createSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/secrets/{secret}\n  method: patch\n  operationId: updateSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/secrets/{secret}\n  method: delete\n  operationId: deleteSecret\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/files\n  method: post\n  operationId: createFiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/github\n  method: get\n  operationId: getGithubConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/automations\n  method: get\n  operationId: listOrgAutomations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/p/{project}/automations\n  method: get\n  operationId: listAutomations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/p/{project}/automations\n  method: post\n  operationId: createAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/p/{project}/automations/{automation}\n  method: get\n  operationId: getAutomation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/p/{project}/automations/{automation}\n  method: patch\n  operationId: updateAutomation\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/p/{project}/automations/{automation}\n  method: delete\n  operationId: deleteAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/p/{project}/automations/{automation}/triggers\n  method: post\n  operationId: createAutomationTrigger\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/p/{project}/automations/{automation}/triggers/{trigger}\n  method: patch\n  operationId: updateAutomationTrigger\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/p/{project}/automations/{automation}/triggers/{trigger}\n  method: delete\n  operationId: deleteAutomationTrigger\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/p/{project}/automations/{automation}/triggers/{trigger}/secret\n  method: post\n  operationId: rotateAutomationTriggerSecret\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/agents/community/{agent}\n  method: get\n  operationId: getCommunityAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/agents/community\n  method: get\n  operationId: listCommunityAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/devices/{name}\n  method: delete\n  operationId: removeDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/devices\n  method: get\n  operationId: listDevices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /community/agents/{agent}\n  method: get\n  operationId: getPublicCommunityAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /community/agents\n  method: get\n  operationId: listPublicCommunityAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /community/projects/{project}\n  method: get\n  operationId: getPublicCommunityProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /community/projects\n  method: get\n  operationId: listPublicCommunityProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/agents/{agent}/skills/{name}\n  method: get\n  operationId: getAgentSkill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/agents/{agent}/skills/{name}\n  method: put\n  operationId: putAgentSkill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/agents/{agent}/skills/{name}\n  method: delete\n  operationId: deleteAgentSkill\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/agents/{agent}/skills\n  method: get\n  operationId: listAgentSkills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/agents/{agent}/preferences\n  method: get\n  operationId: getAgentPreferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/agents/{agent}/preferences\n  method: put\n  operationId: putAgentPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /o/{org}/p/{project}/goal-events\n  method: get\n  operationId: listGoalEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/{org}/p/{project}/goal-events\n  method: post\n  operationId: createGoalEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/phoenix-so/agentic-access/phoenix-so-agentic-access.yml
summary_line: 68 operations · 31 acting · 1 human-in-the-loop
tags:
- AI
- Platform
- Agentic
- Governance
- Startup
---
