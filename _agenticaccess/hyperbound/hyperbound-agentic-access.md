---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 27
api_specs:
- filename: hyperbound-activity-api-openapi.yml
  format: yaml
  label: Hyperbound Activity API
  slug: hyperbound-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-activity-api-openapi.yml
- filename: hyperbound-calls-api-openapi.yml
  format: yaml
  label: Hyperbound Calls API
  slug: hyperbound-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-calls-api-openapi.yml
- filename: hyperbound-deals-api-openapi.yml
  format: yaml
  label: Hyperbound Deals API
  slug: hyperbound-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-deals-api-openapi.yml
- filename: hyperbound-learning-modules-api-openapi.yml
  format: yaml
  label: Hyperbound Learning Modules API
  slug: hyperbound-learning-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-learning-modules-api-openapi.yml
- filename: hyperbound-lms-api-openapi.yml
  format: yaml
  label: Hyperbound LMS API
  slug: hyperbound-lms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-lms-api-openapi.yml
- filename: hyperbound-organization-api-openapi.yml
  format: yaml
  label: Hyperbound Organization API
  slug: hyperbound-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-organization-api-openapi.yml
- filename: hyperbound-real-calls-api-openapi.yml
  format: yaml
  label: Hyperbound Real Calls API
  slug: hyperbound-real-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-real-calls-api-openapi.yml
- filename: hyperbound-simulated-calls-api-openapi.yml
  format: yaml
  label: Hyperbound Simulated calls API
  slug: hyperbound-simulated-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-simulated-calls-api-openapi.yml
- filename: hyperbound-users-api-openapi.yml
  format: yaml
  label: Hyperbound Users API
  slug: hyperbound-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-users-api-openapi.yml
consequence_counts:
  read: 27
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hyperbound Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 35
overview: 'Hyperbound exposes 35 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hyperbound
provider_slug: hyperbound
slug: hyperbound-agentic-access
source_filename: hyperbound-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/hyperbound-external-legacy-openapi.yml, openapi/hyperbound-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 27\n    acting: 8\n  by_consequence:\n    read: 27\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /external/calls/get-calls\n  method: post\n  operationId: ECallController_getOrgCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/calls/{id}/coaching\n  method: get\n  operationId: ECallController_getOrgCallsCoaching\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/calls/{id}/audio\n  method: get\n  operationId: ECallController_getStreamAudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/calls/{id}\n  method: get\n  operationId: ECallController_getCall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/learning-modules\n  method: post\n  operationId: ExternalLearningModuleController_listLearningModules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/learning-modules/v2\n  method: post\n  operationId: ExternalLearningModuleV2Controller_listModules\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/learning-modules/v2/{id}/assignees\n  method: post\n  operationId: ExternalLearningModuleV2Controller_listAssignees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/learning-modules/v2/{id}/bot-completions\n  method: post\n  operationId: ExternalLearningModuleV2Controller_listBotCompletions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/learning-modules/v2/{id}/attempts\n  method: post\n  operationId: ExternalLearningModuleV2Controller_listAttempts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/lms/magic-link\n  method: post\n  operationId: LMSController_createMagicLink\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /external/lms/create-user\n  method: post\n  operationId: LMSController_createUserIfNecessary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /external/real-calls/get-calls\n  method: post\n  operationId: ERealCallController_getRealCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/real-calls/{id}\n  method: get\n  operationId: ERealCallController_getRealCall\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - recordings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/real-calls/media/get-upload-url\n  method: post\n  operationId: ERealCallController_getMediaUploadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /external/real-calls/new-real-call\n  method: post\n  operationId: ERealCallController_newRealCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /external/users\n  method:\
  \ get\n  operationId: ExternalUserController_listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/deals\n  method: get\n  operationId: ExternalDealController_listDeals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization\n  method: get\n  operationId: getOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /simulated-calls\n  method: get\n  operationId: listSimulatedCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /simulated-calls/{id}\n  method: get\n  operationId: getSimulatedCall\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /simulated-calls/{id}/coaching\n  method: get\n  operationId: getSimulatedCallCoaching\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /real-calls\n  method: get\n  operationId: listRealCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /real-calls\n  method: post\n  operationId: importRealCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /real-calls/{id}\n  method: get\n  operationId: getRealCall\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - recordings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /real-calls/upload-urls\n  method: post\n  operationId: createRealCallUploadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /real-calls/imports/{importId}\n  method: get\n  operationId: getRealCallImport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /learning-modules\n  method: get\n  operationId: listLearningModules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /learning-modules/{id}/assignees\n\
  \  method: get\n  operationId: listLearningModuleAssignees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /learning-modules/{id}/bot-completions\n  method: get\n  operationId: listLearningModuleBotCompletions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /learning-modules/{id}/attempts\n  method: get\n  operationId: listLearningModuleAttempts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lms/users\n  method: post\n  operationId: createLmsUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /lms/magic-links\n  method: post\n  operationId: createLmsMagicLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /activity-events\n  method: get\n  operationId: listActivityEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deals\n  method: get\n  operationId: listDeals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hyperbound/agentic-access/hyperbound-agentic-access.yml
summary_line: 35 operations · 8 acting
tags:
- Company
- Sales Enablement
- Sales Coaching
- Artificial Intelligence
- Conversational Intelligence
- Roleplay
- Webhooks
---
