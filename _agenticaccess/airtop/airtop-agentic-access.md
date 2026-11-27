---
acting_count: 136
action_class_counts:
  acting: 136
  connected: 75
api_specs:
- filename: airtop-profiles-api-openapi.yml
  format: yaml
  label: Airtop Profiles API
  slug: airtop-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtop/openapi/airtop-profiles-api-openapi.yml
- filename: airtop-sessions-api-openapi.yml
  format: yaml
  label: Airtop Sessions API
  slug: airtop-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtop/openapi/airtop-sessions-api-openapi.yml
- filename: airtop-windows-api-openapi.yml
  format: yaml
  label: Airtop Windows API
  slug: airtop-windows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtop/openapi/airtop-windows-api-openapi.yml
- filename: airtop-agent-director-api-openapi.yml
  format: yaml
  label: Airtop Agent Director API
  slug: airtop-agent-director-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtop/openapi/airtop-agent-director-api-openapi.yml
- filename: airtop-agent-folders-api-openapi.yml
  format: yaml
  label: Airtop Agent Folders API
  slug: airtop-agent-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtop/openapi/airtop-agent-folders-api-openapi.yml
- filename: airtop-agents-api-openapi.yml
  format: yaml
  label: Airtop Agents API
  slug: airtop-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtop/openapi/airtop-agents-api-openapi.yml
- filename: airtop-automations-api-openapi.yml
  format: yaml
  label: Airtop Automations API
  slug: airtop-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtop/openapi/airtop-automations-api-openapi.yml
- filename: airtop-beta-api-openapi.yml
  format: yaml
  label: Airtop Beta API
  slug: airtop-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtop/openapi/airtop-beta-api-openapi.yml
- filename: airtop-files-api-openapi.yml
  format: yaml
  label: Airtop Files API
  slug: airtop-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtop/openapi/airtop-files-api-openapi.yml
- filename: airtop-gtm-engineer-api-openapi.yml
  format: yaml
  label: Airtop GTM Engineer API
  slug: airtop-gtm-engineer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtop/openapi/airtop-gtm-engineer-api-openapi.yml
- filename: airtop-knowledge-base-api-openapi.yml
  format: yaml
  label: Airtop Knowledge Base API
  slug: airtop-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtop/openapi/airtop-knowledge-base-api-openapi.yml
- filename: airtop-requests-api-openapi.yml
  format: yaml
  label: Airtop Requests API
  slug: airtop-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtop/openapi/airtop-requests-api-openapi.yml
- filename: airtop-sensitive-values-api-openapi.yml
  format: yaml
  label: Airtop Sensitive Values API
  slug: airtop-sensitive-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtop/openapi/airtop-sensitive-values-api-openapi.yml
- filename: airtop-services-api-openapi.yml
  format: yaml
  label: Airtop Services API
  slug: airtop-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtop/openapi/airtop-services-api-openapi.yml
- filename: airtop-team-vault-api-openapi.yml
  format: yaml
  label: Airtop Team Vault API
  slug: airtop-team-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtop/openapi/airtop-team-vault-api-openapi.yml
- filename: airtop-templates-api-openapi.yml
  format: yaml
  label: Airtop Templates API
  slug: airtop-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtop/openapi/airtop-templates-api-openapi.yml
consequence_counts:
  physical: 2
  read: 75
  safety-critical: 4
  write: 130
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Airtop Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/gtm-engineer/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/sessions/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/agents/triggers/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/sessions/{sessionId}/model-config-override
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/agents/{id}/invocations/{invocationId}/publish-message
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/agents/{id}/transfer-ownership
operation_count: 211
overview: 'Airtop exposes 211 API operations that an AI agent could call, of which 136 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 75 read, 130 write, 2 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Airtop
provider_slug: airtop
slug: airtop-agentic-access
source_filename: airtop-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/airtop-agent-director-api-openapi.yml, openapi/airtop-agent-folders-api-openapi.yml,\n  openapi/airtop-agents-api-openapi.yml, openapi/airtop-automations-api-openapi.yml, openapi/airtop-beta-api-openapi.yml,\n  openapi/airtop-files-api-openapi.yml, openapi/airtop-gtm-engineer-api-openapi.yml, openapi/airtop-knowledge-base-api-openapi.yml,\n  openapi/airtop-profiles-api-openapi.yml, openapi/airtop-requests-api-openapi.yml, openapi/airtop-sensitive-values-api-openapi.yml,\n  openapi/airtop-services-api-openapi.yml, openapi/airtop-sessions-api-openapi.yml, openapi/airtop-team-vault-api-openapi.yml,\n  openapi/airtop-templates-api-openapi.yml, openapi/airtop-windows-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\n\
  summary:\n  operations: 211\n  by_action_class:\n    connected: 75\n    acting: 136\n  by_consequence:\n    read: 75\n    write: 130\n    safety-critical: 4\n    physical: 2\n  human_in_the_loop_required: 4\noperations:\n- path: /v1/agent-director/messages\n  method: get\n  operationId: agent-director-harness-messages-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent-director/messages\n  method: post\n  operationId: agent-director-harness-message-submit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agent-folders\n  method: get\n  operationId: agent-folders-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agent-folders\n  method: post\n  operationId: agent-folder-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agent-folders/{id}\n  method: delete\n  operationId: agent-folder-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agent-folders/{id}\n  method: patch\n  operationId: agent-folder-update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/folder\n  method: post\n  operationId: agent-move-to-folder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{id}/pre-share-summary\n  method: get\n  operationId: agent-pre-share-summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{id}/profile\n  method: get\n  operationId: agent-profile-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{id}/profile-setup-session\n\
  \  method: post\n  operationId: agent-profile-setup-session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{id}/profile-setup-session/complete\n  method: post\n  operationId: agent-profile-setup-session-complete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{id}/share\n  method: post\n  operationId: agent-share\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{id}/versions/{version}/requirements\n  method: get\n  operationId: agent-requirements-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{id}/vibe-coding/current-user-attachable-session\n  method: get\n  operationId: agents-current-user-attachable-vibe-coding-session-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agent-deploy-limit-status\n  method: get\n  operationId: agents-deploy-limit-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agent-templates/{id}/knowledge-base\n  method: get\n  operationId: template-knowledge-base-list\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agent-templates/{id}/knowledge-base/{documentId}\n  method: get\n  operationId: template-knowledge-base-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agent-templates/{id}/knowledge-base/{documentId}\n  method: put\n  operationId: template-knowledge-base-update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents\n  method: delete\n  operationId: agents-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents\n  method: get\n  operationId: agents-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents\n  method: post\n  operationId: agent-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/profile-agents\n  method: post\n  operationId: profile-agents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/triggers/count\n  method: post\n  operationId: agents-trigger-count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/triggers/disable\n  method: post\n  operationId: agents-trigger-disable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/agents/{id}\n  method: get\n  operationId: agent-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}\n  method: patch\n  operationId: agent-update\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/attached-sensitive-value-fields\n  method: get\n  operationId: agent-sensitive-value-fields-attached-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/attached-sensitive-value-fields\n  method: put\n  operationId: agent-sensitive-value-fields-attached-replace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/avarice-runs\n  method: post\n \
  \ operationId: agent-avarice-run-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/avarice-runs/latest\n  method: get\n  operationId: agent-avarice-run-latest-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/avarice-runs/{runId}\n  method: get\n  operationId: agent-avarice-run-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/avarice-runs/{runId}\n  method: patch\n  operationId: agent-avarice-run-update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/duplicate\n  method: post\n  operationId: agent-duplicate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/events\n  method: get\n  operationId: agent-events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/invocations\n  method: get\n  operationId: agent-invocations-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /v2/agents/{id}/invocations\n  method: post\n  operationId: agent-invocation-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/invocations/{invocationId}\n  method: delete\n  operationId: agent-invocation-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/invocations/{invocationId}\n  method: get\n  operationId: agent-invocation-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v2/agents/{id}/invocations/{invocationId}\n  method: post\n  operationId: agent-invocation-update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/invocations/{invocationId}/append-log\n  method: post\n  operationId: agent-invocation-append-log\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/invocations/{invocationId}/publish-message\n  method: post\n  operationId: agent-invocation-post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/invocations/{invocationId}/telemetry\n  method: post\n  operationId: agent-invocation-append-telemetry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/parameters\n  method: patch\n  operationId: agent-parameters-update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /v2/agents/{id}/published\n  method: get\n  operationId: get-published-agent-template\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/rename\n  method: put\n  operationId: agent-rename\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/repl/{sessionId}\n  method: delete\n  operationId: agent-repl-destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v2/agents/{id}/repl/{sessionId}\n  method: get\n  operationId: agent-repl-status-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/repl/{sessionId}\n  method: post\n  operationId: agent-repl-evaluate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/schedule\n  method: get\n  operationId: agent-schedule-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/schedule\n  method: patch\n  operationId: agent-schedule-update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/self-healing-repair\n  method: get\n  operationId: agent-self-healing-repair-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/self-healing-repair\n  method: post\n  operationId: agent-self-healing-repair-start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/sensitive-value-bindings/repair\n  method: post\n  operationId: agent-sensitive-value-bindings-repair\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/sensitive-value-catalog\n  method: get\n  operationId: agent-sensitive-value-catalog-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/sensitive-value-entries\n  method: post\n  operationId: agent-sensitive-value-entry-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/sensitive-value-field-tombstones/lookup\n  method: post\n  operationId: agent-sensitive-value-field-tombstones-lookup\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/transfer-ownership\n  method: post\n  operationId: agent-transfer-ownership\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/transfer-preflight\n  method: get\n  operationId: agent-transfer-preflight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/trigger\n  method:\
  \ delete\n  operationId: agent-trigger-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/triggers/fire\n  method: post\n  operationId: agent-trigger-fire\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/version/{version}/template\n  method: get\n  operationId: get-agent-template-by-version\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/version/{version}/template/diagram/regenerate\n\
  \  method: post\n  operationId: agent-template-diagram-regenerate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/versions\n  method: get\n  operationId: agent-versions-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/versions/current\n  method: get\n  operationId: agent-current-version-data-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/versions/draft\n  method: post\n  operationId: agent-draft-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/versions/publish\n  method: post\n  operationId: agent-draft-publish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/versions/{version}\n  method: delete\n  operationId: agent-draft-version-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/versions/{version}\n  method:\
  \ get\n  operationId: agent-version-data-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/versions/{version}\n  method: patch\n  operationId: agent-version-data-update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/versions/{version}/browser-login-origins\n  method: post\n  operationId: agent-version-browser-login-origins-set\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/versions/{version}/diagram\n\
  \  method: get\n  operationId: agent-version-diagram-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/versions/{version}/diagram/regenerate\n  method: post\n  operationId: agent-version-diagram-regenerate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/versions/{version}/templates\n  method: post\n  operationId: agent-template-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v2/agents/{id}/versions/{version}/triggers\n  method: get\n  operationId: agent-version-triggers-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/versions/{version}/triggers\n  method: post\n  operationId: agent-version-trigger-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/versions/{version}/triggers/{triggerId}\n  method: delete\n  operationId: agent-version-trigger-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v2/agents/{id}/versions/{version}/triggers/{triggerId}\n  method: put\n  operationId: agent-version-trigger-update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/vice/{viceChatId}/assets-upload-url\n  method: get\n  operationId: agent-vice-chat-asset-upload-url-create\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/vice/{viceChatId}/auth\n  method: post\n  operationId: agent-vice-chat-auth-validate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{id}/vice/{viceChatId}/notifications\n\
  \  method: post\n  operationId: agent-vice-notification-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/vice/{viceChatId}/required-login-origins\n  method: post\n  operationId: agent-vice-required-login-origins-add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/vice/{viceChatId}/update-source-vice-s3-id\n  method: post\n  operationId: update-source-vice-s3-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{id}/webhooks\n  method: get\n  operationId: agent-webhooks-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/organization/agents/events\n  method: get\n  operationId: org-agent-events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/templates/{id}/request-publication\n  method: post\n  operationId: request-agent-template-publication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/automations\n  method: get\n  operationId: automations-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/automations/description\n  method: put\n  operationId: automations-update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/automations/{automationId}\n  method: delete\n  operationId: automations-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/automations/{automationId}\n  method:\
  \ get\n  operationId: automations-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{sessionId}/test-cases\n  method: post\n  operationId: createTestCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sessions/{sessionId}/model-config-override\n  method: post\n  operationId: ModelConfigOverride\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/files\n  method:\
  \ get\n  operationId: files-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files\n  method: post\n  operationId: files-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{id}\n  method: delete\n  operationId: files-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{id}\n  method: get\n  operationId: files-get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files/{id}/push\n  method: post\n  operationId: files-push\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gtm-engineer\n  method: post\n  operationId: gtm-engineer-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gtm-engineer/chat\n  method: delete\n  operationId: gtm-engineer-chat-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gtm-engineer/{id}\n  method: delete\n  operationId: gtm-engineer-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/gtm-engineer/{id}\n  method: get\n  operationId: gtm-engineer-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (67 KB total) ---\n# Full source: https://artifacts.apis.io/airtop/agentic-access/airtop-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/airtop/agentic-access/airtop-agentic-access.yml
summary_line: 211 operations · 136 acting · 4 human-in-the-loop
tags:
- Browser Automation
- AI Agents
- Cloud Browser
- Web Scraping
- Headless Chrome
---
