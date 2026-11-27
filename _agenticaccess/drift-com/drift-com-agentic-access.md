---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 22
api_specs:
- filename: drift-com-accounts-api-openapi.yml
  format: yaml
  label: Drift Accounts API
  slug: drift-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-accounts-api-openapi.yml
- filename: drift-com-app-admin-api-openapi.yml
  format: yaml
  label: Drift App Admin API
  slug: drift-com-app-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-app-admin-api-openapi.yml
- filename: drift-com-contacts-api-openapi.yml
  format: yaml
  label: Drift Contacts API
  slug: drift-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-contacts-api-openapi.yml
- filename: drift-com-conversations-and-messages-api-openapi.yml
  format: yaml
  label: Drift Conversations and Messages API
  slug: drift-com-conversations-and-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-conversations-and-messages-api-openapi.yml
- filename: drift-com-data-privacy-api-openapi.yml
  format: yaml
  label: Drift Data Privacy API
  slug: drift-com-data-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-data-privacy-api-openapi.yml
- filename: drift-com-playbooks-api-openapi.yml
  format: yaml
  label: Drift Playbooks API
  slug: drift-com-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-playbooks-api-openapi.yml
- filename: drift-com-scim-api-api-openapi.yml
  format: yaml
  label: Drift SCIM API
  slug: drift-com-scim-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-scim-api-api-openapi.yml
- filename: drift-com-teams-api-openapi.yml
  format: yaml
  label: Drift Teams API
  slug: drift-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-teams-api-openapi.yml
- filename: drift-com-users-api-openapi.yml
  format: yaml
  label: Drift Users API
  slug: drift-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drift-com/openapi/drift-com-users-api-openapi.yml
consequence_counts:
  physical: 1
  read: 22
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Drift Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /scim/Users
operation_count: 41
overview: 'Drift exposes 41 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 18 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Drift
provider_slug: drift-com
slug: drift-com-agentic-access
source_filename: drift-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/drift-com-accounts-api-openapi.yml, openapi/drift-com-app-admin-api-openapi.yml,\n  openapi/drift-com-contacts-api-openapi.yml, openapi/drift-com-conversations-and-messages-api-openapi.yml,\n  openapi/drift-com-data-privacy-api-openapi.yml, openapi/drift-com-playbooks-api-openapi.yml,\n  openapi/drift-com-scim-api-api-openapi.yml, openapi/drift-com-teams-api-openapi.yml, openapi/drift-com-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    acting: 19\n    connected: 22\n  by_consequence:\n    write: 18\n    read: 22\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /accounts/create\n  method: post\n  operationId: postAccountsCreate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{id}\n  method: get\n  operationId: getAccountsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{id}\n  method: delete\n  operationId: deleteAccountsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts\n  method: get\n  operationId: getAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/update\n  method: patch\n  operationId: patchAccountsUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /app/uninstall\n  method: post\n  operationId: postAppUninstall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /app/token_info\n  method: post\n  operationId: postAppTokenInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts\n  method: post\n  operationId: postContacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts\n  method: get\n  operationId: getContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{id}\n  method: patch\n  operationId: patchContactsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /contacts/{id}\n  method: get\n  operationId: getContactsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{id}\n  method: post\n  operationId: postContactsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/normalize\n  method: patch\n  operationId: patchContactsNormalize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/\n  method: get\n  operationId: getContacts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emails/unsubscribe\n  method: post\n  operationId: postEmailsUnsubscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/timeline\n  method: post\n  operationId: postContactsTimeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/attributes\n  method: get\n  operationId: getContactsAttributes\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/{id}/messages\n  method: post\n  operationId: postConversationsByIdMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversations/{id}/messages\n  method: get\n  operationId: getConversationsByIdMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/{id}\n  method: get\n  operationId: getConversationsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/{id}/transcript\n  method: get\n\
  \  operationId: getConversationsByIdTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/{id}/json_transcript\n  method: get\n  operationId: getConversationsByIdJsonTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /attachments/{id}/data\n  method: get\n  operationId: getAttachmentsByIdData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/new\n  method: post\n  operationId: postConversationsNew\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /conversations/stats\n  method: get\n  operationId: getConversationsStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/list\n  method: get\n  operationId: getConversationsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gdpr/retrieve\n  method: post\n  operationId: postGdprRetrieve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gdpr/delete\n  method: post\n  operationId: postGdprDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /playbooks/list\n  method: get\n  operationId: getPlaybooksList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playbooks/clp\n  method: get\n  operationId: getPlaybooksClp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scim/Users\n  method: get\n  operationId: getScimUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scim/Users\n  method: post\n  operationId: postScimUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scim/Users\n  method: put\n  operationId: putScimUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scim/Users\n  method: delete\n  operationId: deleteScimUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scim/Users/{id}\n  method: get\n  operationId: getScimUsersById\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/org\n  method: get\n  operationId: getTeamsOrg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/users/{id}\n  method: get\n  operationId: getTeamsUsersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}\n  method: get\n  operationId: getUsersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/list\n  method: get\n  operationId: getUsersList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /users/update\n  method: patch\n  operationId: patchUsersUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/meetings/org\n  method: get\n  operationId: getUsersMeetingsOrg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/drift-com/agentic-access/drift-com-agentic-access.yml
summary_line: 41 operations · 19 acting
tags:
- Conversational Marketing
- Chatbots
- Sales
- Messaging
- Customer Engagement
- Revenue Orchestration
- AI Chat
- Conversational AI
---
