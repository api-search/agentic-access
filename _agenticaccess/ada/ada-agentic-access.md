---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 26
api_specs:
- filename: ada-channels-api-openapi.yml
  format: yaml
  label: Ada Channels API
  slug: ada-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-channels-api-openapi.yml
- filename: ada-conversations-api-openapi.yml
  format: yaml
  label: Ada Conversations API
  slug: ada-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-conversations-api-openapi.yml
- filename: ada-custominstructions-api-openapi.yml
  format: yaml
  label: Ada Custom Instructions API
  slug: ada-custominstructions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-custominstructions-api-openapi.yml
- filename: ada-deletechatterdata-api-openapi.yml
  format: yaml
  label: Ada Delete Chatter Data API
  slug: ada-deletechatterdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-deletechatterdata-api-openapi.yml
- filename: ada-getdeletionjob-api-openapi.yml
  format: yaml
  label: Ada Get Deletion Job API
  slug: ada-getdeletionjob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-getdeletionjob-api-openapi.yml
- filename: ada-knowledge-api-openapi.yml
  format: yaml
  label: Ada Knowledge API
  slug: ada-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-knowledge-api-openapi.yml
- filename: ada-knowledge-articles-api-openapi.yml
  format: yaml
  label: Ada knowledge > articles API
  slug: ada-knowledge-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-knowledge-articles-api-openapi.yml
- filename: ada-knowledge-sources-api-openapi.yml
  format: yaml
  label: Ada knowledge > sources API
  slug: ada-knowledge-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-knowledge-sources-api-openapi.yml
- filename: ada-knowledge-tags-api-openapi.yml
  format: yaml
  label: Ada knowledge > tags API
  slug: ada-knowledge-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-knowledge-tags-api-openapi.yml
- filename: ada-messages-api-openapi.yml
  format: yaml
  label: Ada Messages API
  slug: ada-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-messages-api-openapi.yml
- filename: ada-persona-api-openapi.yml
  format: yaml
  label: Ada Persona API
  slug: ada-persona-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-persona-api-openapi.yml
- filename: ada-platformintegrations-api-openapi.yml
  format: yaml
  label: Ada Platform Integrations API
  slug: ada-platformintegrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-platformintegrations-api-openapi.yml
- filename: ada-submitdeletionrequest-api-openapi.yml
  format: yaml
  label: Ada Submit Deletion Request API
  slug: ada-submitdeletionrequest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-submitdeletionrequest-api-openapi.yml
- filename: ada-variables-api-openapi.yml
  format: yaml
  label: Ada Variables API
  slug: ada-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-variables-api-openapi.yml
- filename: ada-audit-log-api-openapi.yml
  format: yaml
  label: Ada Audit Log API
  slug: ada-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-audit-log-api-openapi.yml
- filename: ada-end-users-api-openapi.yml
  format: yaml
  label: Ada End Users API
  slug: ada-end-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-end-users-api-openapi.yml
- filename: ada-webhook-management-api-openapi.yml
  format: yaml
  label: Ada Webhook Management API
  slug: ada-webhook-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-webhook-management-api-openapi.yml
consequence_counts:
  read: 26
  write: 32
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ada Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 58
overview: 'Ada exposes 58 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read and 32 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ada
provider_slug: ada
slug: ada-agentic-access
source_filename: ada-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/ada-audit-log-api-openapi.yml, openapi/ada-channels-api-openapi.yml, openapi/ada-conversations-api-openapi.yml,\n  openapi/ada-custominstructions-api-openapi.yml, openapi/ada-deletechatterdata-api-openapi.yml,\n  openapi/ada-end-users-api-openapi.yml, openapi/ada-getdeletionjob-api-openapi.yml, openapi/ada-knowledge-articles-api-openapi.yml,\n  openapi/ada-knowledge-sources-api-openapi.yml, openapi/ada-knowledge-tags-api-openapi.yml,\n  openapi/ada-messages-api-openapi.yml, openapi/ada-persona-api-openapi.yml, openapi/ada-platformintegrations-api-openapi.yml,\n  openapi/ada-submitdeletionrequest-api-openapi.yml, openapi/ada-variables-api-openapi.yml,\n  openapi/ada-webhook-management-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment.\
  \ See research/curity/agentic-governance/.\nsummary:\n  operations: 58\n  by_action_class:\n    connected: 26\n    acting: 32\n  by_consequence:\n    read: 26\n    write: 32\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/analytics/audit-log/events/\n  method: get\n  operationId: list-audit-log-events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/channels/\n  method: get\n  operationId: get-channels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/channels/\n  method: post\n  operationId: create-channel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v2/channels/{channel_id}\n  method: patch\n  operationId: update-channel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/export/conversations\n  method: get\n  operationId: get-conversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data_api/v1.4/conversations\n  method: get\n  operationId: return-conversations-matching-the-parameters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/conversations/email/\n  method: post\n  operationId: create-email-conversation\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/conversations/\n  method: post\n  operationId: create-conversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/conversations/{conversation_id}/\n  method: get\n  operationId: get-conversation-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/conversations/{conversation_id}/\n  method: patch\n  operationId: patch-conversation-by-id\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/conversations/{conversation_id}/messages/\n  method: get\n  operationId: fetch-conversation-messages-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/conversations/{conversation_id}/messages/\n  method: post\n  operationId: create-message\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/conversations/{conversation_id}/end/\n  method: post\n  operationId: end-conversation\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/conversations/{conversation_id}/end-handoff/\n  method: post\n  operationId: end-handoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/conversations/{conversation_id}/attachments/\n  method: post\n  operationId: upload-attachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v2/custom-instructions/\n  method: get\n  operationId: list-custom-instructions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/custom-instructions/\n  method: post\n  operationId: create-custom-instruction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/custom-instructions/{custom_instruction_id}\n  method: get\n  operationId: get-custom-instruction-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/custom-instructions/{custom_instruction_id}\n  method: delete\n  operationId: delete-custom-instruction\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/custom-instructions/{custom_instruction_id}\n  method: patch\n  operationId: update-custom-instruction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/data-subject-request\n  method: post\n  operationId: delete-all-data-associated-with-a-chatters-email-address\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /v2/end-users/{end_user_id}\n  method: get\n  operationId: get-end-user-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/end-users/{end_user_id}\n  method: patch\n  operationId: patch-end-user-by-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/end-users/\n  method: get\n  operationId: get-end-users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/end-users/\n  method: post\n  operationId: create-end-user\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/jobs/{job_id}\n  method: get\n  operationId: get-a-deletion-job\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/knowledge/articles/\n  method: get\n  operationId: list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/knowledge/articles/\n  method: delete\n  operationId: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v2/knowledge/articles/{id}\n  method: get\n  operationId: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/knowledge/articles/{id}\n  method: delete\n  operationId: delete-by-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/knowledge/bulk/articles/\n  method: post\n  operationId: bulk-upsert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/knowledge/sources/\n  method: get\n  operationId:\
  \ list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/knowledge/sources/\n  method: post\n  operationId: create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/knowledge/sources/{id}\n  method: delete\n  operationId: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/knowledge/sources/{id}\n  method: patch\n  operationId: update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/knowledge/tags/\n  method: get\n  operationId: list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/knowledge/tags/{id}\n  method: delete\n  operationId: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/knowledge/bulk/tags/\n  method: post\n  operationId: upsert-multiple\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/export/messages\n  method: get\n  operationId: get-messages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data_api/v1.4/messages\n  method: get\n  operationId: return-messages-matching-the-parameters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/persona/\n  method: get\n  operationId: get-persona\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/persona/\n  method: patch\n  operationId: update-persona\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/platform-integrations/\n  method: get\n  operationId: get-platform-integrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/platform-integrations/\n  method: post\n  operationId: create-platform-integration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/platform-integrations/{id}\n  method: patch\n  operationId: update-single-platform-integration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/platform-integrations/{id}/installations/self\n  method: get\n  operationId: get-platform-integration-installation-self\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/platform-integrations/{platform_integration_id}/installations/{installation_id}\n  method: patch\n  operationId: update-platform-integration-installation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/end-users/delete\n  method: post\n  operationId: submit-a-bulk-end-user-deletion-request\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/variables/\n  method: get\n  operationId: list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/variables/{id}\n  method: get\n  operationId: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhooks/\n  method: get\n  operationId: list-webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhooks/\n  method: post\n  operationId: create-webhook\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhooks/{id}\n  method: get\n  operationId: get-webhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhooks/{id}\n  method: delete\n  operationId: delete-webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhooks/{id}\n  method: patch\n  operationId: update-webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhooks/{id}/secret/\n  method: get\n  operationId: get-webhook-secret\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhooks/{id}/secret/rotate/\n  method: post\n  operationId: rotate-webhook-secret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhooks/event-types/\n  method: get\n  operationId: list-webhook-event-types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ada/agentic-access/ada-agentic-access.yml
summary_line: 58 operations · 32 acting
tags:
- Artificial Intelligence
- Customer Service
- Chatbots
- Automation
- Conversational AI
- Help Desk
- CRM
- Integration
- Knowledge Management
- Data Export
- Canada
---
