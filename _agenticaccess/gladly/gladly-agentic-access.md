---
acting_count: 40
action_class_counts:
  acting: 40
  connected: 41
api_specs:
- filename: gladly-agents-api-openapi.yml
  format: yaml
  label: Gladly Agents API
  slug: gladly-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-agents-api-openapi.yml
- filename: gladly-answer-management-api-openapi.yml
  format: yaml
  label: Gladly Answer Management API
  slug: gladly-answer-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-answer-management-api-openapi.yml
- filename: gladly-audiences-api-openapi.yml
  format: yaml
  label: Gladly Audiences API
  slug: gladly-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-audiences-api-openapi.yml
- filename: gladly-business-hours-api-openapi.yml
  format: yaml
  label: Gladly Business Hours API
  slug: gladly-business-hours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-business-hours-api-openapi.yml
- filename: gladly-communications-api-openapi.yml
  format: yaml
  label: Gladly Communications API
  slug: gladly-communications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-communications-api-openapi.yml
- filename: gladly-conversations-api-openapi.yml
  format: yaml
  label: Gladly Conversations API
  slug: gladly-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-conversations-api-openapi.yml
- filename: gladly-customers-api-openapi.yml
  format: yaml
  label: Gladly Customers API
  slug: gladly-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-customers-api-openapi.yml
- filename: gladly-events-api-openapi.yml
  format: yaml
  label: Gladly Events API
  slug: gladly-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-events-api-openapi.yml
- filename: gladly-export-api-openapi.yml
  format: yaml
  label: Gladly Export API
  slug: gladly-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-export-api-openapi.yml
- filename: gladly-freeform-topics-api-openapi.yml
  format: yaml
  label: Gladly Freeform Topics API
  slug: gladly-freeform-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-freeform-topics-api-openapi.yml
- filename: gladly-inboxes-api-openapi.yml
  format: yaml
  label: Gladly Inboxes API
  slug: gladly-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-inboxes-api-openapi.yml
- filename: gladly-organization-api-openapi.yml
  format: yaml
  label: Gladly Organization API
  slug: gladly-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-organization-api-openapi.yml
- filename: gladly-payloads-api-openapi.yml
  format: yaml
  label: Gladly Payloads API
  slug: gladly-payloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-payloads-api-openapi.yml
- filename: gladly-proactive-conversations-api-openapi.yml
  format: yaml
  label: Gladly Proactive Conversations API
  slug: gladly-proactive-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-proactive-conversations-api-openapi.yml
- filename: gladly-public-answer-api-openapi.yml
  format: yaml
  label: Gladly Public Answer API
  slug: gladly-public-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-public-answer-api-openapi.yml
- filename: gladly-reports-api-openapi.yml
  format: yaml
  label: Gladly Reports API
  slug: gladly-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-reports-api-openapi.yml
- filename: gladly-tasks-api-openapi.yml
  format: yaml
  label: Gladly Tasks API
  slug: gladly-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-tasks-api-openapi.yml
- filename: gladly-teams-api-openapi.yml
  format: yaml
  label: Gladly Teams API
  slug: gladly-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-teams-api-openapi.yml
- filename: gladly-topics-api-openapi.yml
  format: yaml
  label: Gladly Topics API
  slug: gladly-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-topics-api-openapi.yml
- filename: gladly-user-identity-api-openapi.yml
  format: yaml
  label: Gladly User Identity API
  slug: gladly-user-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-user-identity-api-openapi.yml
- filename: gladly-webhooks-api-openapi.yml
  format: yaml
  label: Gladly Webhooks API
  slug: gladly-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gladly/openapi/gladly-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 41
  write: 38
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Gladly Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/communications/email
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/communications/sms
operation_count: 81
overview: 'Gladly exposes 81 API operations that an AI agent could call, of which 40 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 41 read, 38 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gladly
provider_slug: gladly
slug: gladly-agentic-access
source_filename: gladly-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/gladly-agents-api-openapi.yml, openapi/gladly-answer-management-api-openapi.yml,\n  openapi/gladly-audiences-api-openapi.yml, openapi/gladly-business-hours-api-openapi.yml, openapi/gladly-communications-api-openapi.yml,\n  openapi/gladly-conversations-api-openapi.yml, openapi/gladly-customers-api-openapi.yml, openapi/gladly-events-api-openapi.yml,\n  openapi/gladly-export-api-openapi.yml, openapi/gladly-freeform-topics-api-openapi.yml, openapi/gladly-inboxes-api-openapi.yml,\n  openapi/gladly-organization-api-openapi.yml, openapi/gladly-payloads-api-openapi.yml, openapi/gladly-proactive-conversations-api-openapi.yml,\n  openapi/gladly-public-answer-api-openapi.yml, openapi/gladly-reports-api-openapi.yml, openapi/gladly-tasks-api-openapi.yml,\n  openapi/gladly-teams-api-openapi.yml, openapi/gladly-topics-api-openapi.yml, openapi/gladly-user-identity-api-openapi.yml,\n  openapi/gladly-webhooks-api-openapi.yml\ndescription:\
  \ Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 81\n  by_action_class:\n    connected: 41\n    acting: 40\n  by_consequence:\n    read: 41\n    write: 38\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/agents\n  method: get\n  operationId: getAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agentId}\n  method: get\n  operationId: getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agentId}/call-recorder\n  method: get\n  operationId: getAgentCallRecording\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agentId}/call-recorder\n  method: patch\n  operationId: updateAgentCallRecording\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/answers\n  method: post\n  operationId: addAnswer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/answers/{answerId}\n  method: get\n  operationId: getAnswerById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/answers/{answerId}\n  method: patch\n  operationId: updateAnswer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/answers/{answerId}\n  method: delete\n  operationId: deleteAnswer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/answers/{answerId}/languages/{language}/type/{type}\n  method: get\n  operationId: getAnswerContentByLanguageAndType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/answers/{answerId}/languages/{language}/type/{type}\n  method: put\n  operationId: addAnswerContentByLanguageAndType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/answers/{answerId}/languages/{language}/type/{type}\n  method: delete\n  operationId: deleteAnswerContentByLanguageAndType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/audiences\n  method: get\n  operationId: getAudiences\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/business-hours\n  method: get\n  operationId: getBusinessHours\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/business-hours\n  method: post\n  operationId: createBusinessHours\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/business-hours/{businessHoursId}\n  method: get\n  operationId: getBusinessHoursById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/business-hours/{businessHoursId}\n  method:\
  \ put\n  operationId: updateBusinessHours\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/business-hours/{businessHoursId}\n  method: delete\n  operationId: deleteBusinessHours\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/communications/sms\n  method: post\n  operationId: sendSMS\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/communications/email\n  method: post\n  operationId: sendEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/customers/{customerId}/conversations\n  method: get\n  operationId: getConversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{conversationId}\n  method: get\n  operationId: getConversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/conversations/{conversationId}\n  method: patch\n  operationId: patchConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversation-items\n  method: post\n  operationId: createItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversation-items/{itemId}\n  method: get\n  operationId: getItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversation-items/{itemId}\n\
  \  method: delete\n  operationId: deleteItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversation-items/{itemId}/media/recording\n  method: get\n  operationId: getMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversation-items/{itemId}/voice-transcript\n  method: get\n  operationId: getVoiceTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversation-items/{itemId}/attachments/{attachmentId}\n  method: get\n  operationId: getAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/customers/{customerId}/conversation-items\n  method: post\n  operationId: createCustomerItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/customers/{customerId}/conversation-items/{itemId}\n  method: delete\n  operationId: deleteCustomerItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{conversationId}/items\n  method: get\n  operationId: getConversationItems\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{conversationId}/topics\n  method: post\n  operationId: addTopicToConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{conversationId}/topics/{topicId}\n  method: delete\n  operationId: deleteTopicFromConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/customer-history/{customerId}/conversations/{conversationId}/custom-attributes\n  method:\
  \ post\n  operationId: postApiV1CustomerHistoryByCustomerIdConversationsByConversationIdCustomAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{conversationId}/notes\n  method: post\n  operationId: addNoteToConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{conversationId}/notes/{noteId}\n  method: get\n  operationId: getNoteFromConversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /api/v1/conversation-items/{itemId}/reply\n  method: post\n  operationId: replyToMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversation-items/{itemId}/redact\n  method: post\n  operationId: redactContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/customer-profiles\n  method: post\n  operationId: createCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/customer-profiles\n  method: get\n  operationId: findCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/customer-profiles/{customerId}\n  method: get\n  operationId: getCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/customer-profiles/{customerId}\n  method: patch\n  operationId: updateCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/customer-profiles/{customerId}\n\
  \  method: delete\n  operationId: deleteCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/events\n  method: get\n  operationId: getApiV1Events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/schedules\n  method: get\n  operationId: findSchedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/jobs\n  method: get\n  operationId: findJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/jobs/{jobId}\n\
  \  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/jobs/{jobId}\n  method: delete\n  operationId: deleteJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/export/jobs/{jobId}/files/{filename}\n  method: get\n  operationId: getFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/custom-attributes/:customAttributeId\n  method: get\n  operationId: getCustomAttribute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /api/v1/inboxes\n  method: get\n  operationId: getInboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/inboxes/{inboxId}\n  method: get\n  operationId: getInbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/organization\n  method: get\n  operationId: getOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gladly/webhook\n  method: post\n  operationId: Events\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/campaigns/{campaignId}/recipient-collections\n  method: post\n  operationId: createRecipientCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orgs/{orgId}/answers-search?q=search+terms\n  method: get\n  operationId: searchAnswers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/{orgId}/answers?lng={lng}&audienceId={audienceId}\n  method: get\n  operationId: listAnswers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/{orgId}/help-center/{helpCenterId}/answer-titles?lng={lng}&audienceId={audienceId}\n\
  \  method: get\n  operationId: getAnswerTitles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orgs/{orgId}/answers/{answerId}\n  method: get\n  operationId: getAnswer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports\n  method: post\n  operationId: postApiV1Reports\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reports/work-session-events\n  method: post\n  operationId: postApiV1ReportsWorkSessionEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tasks\n  method: post\n  operationId: createTaskAndCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/customers/{customerId}/tasks\n  method: post\n  operationId: createTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/customers/{customerId}/tasks\n  method: get\n  operationId: getTasks\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tasks/{taskId}\n  method: patch\n  operationId: updateTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tasks/{taskId}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tasks/{taskId}/comments\n  method: post\n  operationId: createTaskComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tasks/{taskId}/comments\n  method: get\n  operationId: getTaskComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tasks/{taskId}/comments/{commentId}\n  method: get\n  operationId: getTaskComment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams\n  method: get\n  operationId: getTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{teamId}\n  method: get\n  operationId: getTeam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/topics\n  method: get\n\
  \  operationId: getTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/topics\n  method: post\n  operationId: addTopic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/topics/{topicId}\n  method: get\n  operationId: getTopic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/topics/{topicId}\n  method: patch\n  operationId: updateTopic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/user-identity-jwt\n  method: post\n  operationId: createUserIdentityJWT\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks\n  method: get\n  operationId: getWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/webhooks/{webhookId}\n  method: patch\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{webhookId}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{webhookId}\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gladly/agentic-access/gladly-agentic-access.yml
summary_line: 81 operations · 40 acting
tags:
- Customer Service
- Customer Experience
- Contact Center
- AI Customer Service
- Conversations
- Sidekick AI
- Hero
- Voice
- Chat
- SMS
- Email
- Help Center
- Webhook
- Knowledge Base
---
