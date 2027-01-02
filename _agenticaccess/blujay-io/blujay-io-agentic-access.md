---
acting_count: 47
action_class_counts:
  acting: 47
  connected: 32
api_specs:
- filename: blujay-io-attachments-api-openapi.yml
  format: yaml
  label: Blujay Attachments API
  slug: blujay-io-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-attachments-api-openapi.yml
- filename: blujay-io-auth-api-openapi.yml
  format: yaml
  label: Blujay Auth API
  slug: blujay-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-auth-api-openapi.yml
- filename: blujay-io-calls-api-openapi.yml
  format: yaml
  label: Blujay Calls API
  slug: blujay-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-calls-api-openapi.yml
- filename: blujay-io-capability-api-openapi.yml
  format: yaml
  label: Blujay Capability API
  slug: blujay-io-capability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-capability-api-openapi.yml
- filename: blujay-io-chats-api-openapi.yml
  format: yaml
  label: Blujay Chats API
  slug: blujay-io-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-chats-api-openapi.yml
- filename: blujay-io-contacts-api-openapi.yml
  format: yaml
  label: Blujay Contacts API
  slug: blujay-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-contacts-api-openapi.yml
- filename: blujay-io-messages-api-openapi.yml
  format: yaml
  label: Blujay Messages API
  slug: blujay-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-messages-api-openapi.yml
- filename: blujay-io-partners-api-openapi.yml
  format: yaml
  label: Blujay Partners API
  slug: blujay-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-partners-api-openapi.yml
- filename: blujay-io-phone-numbers-api-openapi.yml
  format: yaml
  label: Blujay Phone Numbers API
  slug: blujay-io-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-phone-numbers-api-openapi.yml
- filename: blujay-io-team-members-api-openapi.yml
  format: yaml
  label: Blujay Team Members API
  slug: blujay-io-team-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-team-members-api-openapi.yml
- filename: blujay-io-vcards-api-openapi.yml
  format: yaml
  label: Blujay V Cards API
  slug: blujay-io-vcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-vcards-api-openapi.yml
- filename: blujay-io-webhooks-api-openapi.yml
  format: yaml
  label: Blujay Webhooks API
  slug: blujay-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-webhooks-api-openapi.yml
- filename: blujay-io-workflows-api-openapi.yml
  format: yaml
  label: Blujay Workflows API
  slug: blujay-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-workflows-api-openapi.yml
consequence_counts:
  physical: 2
  read: 32
  safety-critical: 1
  write: 44
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Blujay Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/chats/{chat_id}/typing
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/chats
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/chats/{chat_id}/messages
operation_count: 79
overview: 'Blujay exposes 79 API operations that an AI agent could call, of which 47 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read, 44 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Blujay
provider_slug: blujay-io
slug: blujay-io-agentic-access
source_filename: blujay-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/blujay-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 79\n  by_action_class:\n    connected: 32\n    acting: 47\n  by_consequence:\n    read: 32\n    physical: 2\n    write: 44\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/me\n  method: get\n  operationId: getPublicApiMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chats\n  method: get\n  operationId: listPublicChats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/chats\n  method: post\n  operationId: createPublicChat\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chats/{chat_id}\n  method: get\n  operationId: getPublicChat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chats/{chat_id}\n  method: patch\n  operationId: updatePublicChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chats/{chat_id}/icon\n\
  \  method: get\n  operationId: downloadPublicChatIcon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chats/{chat_id}/leave\n  method: post\n  operationId: leavePublicGroupChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chats/{chat_id}/participants\n  method: get\n  operationId: listPublicChatParticipants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chats/{chat_id}/participants\n  method: post\n  operationId: addPublicChatParticipant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chats/{chat_id}/participants\n  method: delete\n  operationId: removePublicChatParticipant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chats/{chat_id}/messages\n  method: get\n  operationId: listPublicChatMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chats/{chat_id}/messages\n  method: post\n  operationId: createPublicChatMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages\n  method: get\n  operationId: listPublicMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages/{message_id}\n  method: get\n  operationId: getPublicMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages/{message_id}\n  method: patch\n  operationId: updatePublicMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /v1/messages/{message_id}/thread\n  method: get\n  operationId: listPublicMessageThread\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages/{message_id}/unsend\n  method: post\n  operationId: unsendPublicMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/phone-numbers\n  method: get\n  operationId: listPublicPhoneNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/phone-numbers\n  method: post\n  operationId: assignPartnerCustomerPhoneNumber\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/phone-numbers/{phone_number_id}\n  method: get\n  operationId: getPublicPhoneNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/phone-numbers/{phone_number_id}\n  method: delete\n  operationId: releasePartnerCustomerPhoneNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/capability/evaluate_service\n  method: post\n  operationId: evaluatePublicCapabilityService\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/phone-numbers/{phone_number_id}/contact-card\n  method: get\n  operationId: getPublicPhoneNumberContactCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/phone-numbers/{phone_number_id}/contact-card\n  method: put\n  operationId: putPublicPhoneNumberContactCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/phone-numbers/{phone_number_id}/contact-card\n  method: delete\n \
  \ operationId: deletePublicPhoneNumberContactCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/phone-numbers/{phone_number_id}/contact-card/photo\n  method: get\n  operationId: getPublicPhoneNumberContactCardPhoto\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/team-members/assignable\n  method: get\n  operationId: listPublicAssignableTeamMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/team-members\n  method: post\n  operationId: createPartnerCustomerTeamMember\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embed/sessions\n  method: post\n  operationId: createPartnerEmbedSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/customers\n  method: get\n  operationId: listPartnerCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/customers\n  method: post\n  operationId: createPartnerCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/customers/{customer_id}\n  method: get\n  operationId: getPartnerCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/webhook-subscriptions\n  method: get\n  operationId: listPartnerWebhookSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/webhook-subscriptions\n  method: post\n  operationId: createPartnerWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/partner/webhook-subscriptions/{subscription_id}\n  method: get\n  operationId: getPartnerWebhookSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/webhook-subscriptions/{subscription_id}\n  method: patch\n  operationId: updatePartnerWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/webhook-subscriptions/{subscription_id}\n  method: delete\n  operationId: deletePartnerWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/webhook-subscriptions/{subscription_id}/rotate-secret\n  method: post\n  operationId: rotatePartnerWebhookSigningSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/webhook-subscriptions/{subscription_id}/deliveries\n  method: get\n  operationId: listPartnerWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/webhook-subscriptions/{subscription_id}/events/{event_id}/replay\n  method: post\n  operationId: replayPartnerWebhookEvent\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workflows\n  method: get\n  operationId: listPublicWorkflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workflows/{workflow_id}/enrollments\n  method: post\n  operationId: triggerPublicWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts\n  method: get\n  operationId: listPublicContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts\n  method: post\n  operationId: createPublicContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/import\n  method: post\n  operationId: importPublicContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/search\n  method: get\n  operationId: searchPublicContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{contact_id}\n\
  \  method: get\n  operationId: getPublicContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{contact_id}\n  method: patch\n  operationId: updatePublicContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}\n  method: delete\n  operationId: deletePublicContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/tags\n  method: post\n  operationId: addPublicContactTag\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/notes\n  method: get\n  operationId: listPublicContactNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{contact_id}/notes\n  method: post\n  operationId: addPublicContactNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/stage\n  method: patch\n  operationId: setPublicContactCompletedStage\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/assignee\n  method: patch\n  operationId: assignPublicContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}/suppress\n  method: post\n  operationId: suppressPublicContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/contacts/{contact_id}/unsuppress\n  method: post\n  operationId: unsuppressPublicContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/suppressions\n  method: post\n  operationId: createPublicContactSuppression\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/attachments\n  method: post\n  operationId: createPublicAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/attachments/{attachment_id}\n  method: get\n  operationId: getPublicAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attachments/{attachment_id}\n  method: delete\n  operationId: deletePublicAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/attachments/{attachment_id}/content\n  method: get\n  operationId: downloadPublicAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls/{call_id}/recording\n\
  \  method: get\n  operationId: downloadPublicCallRecording\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vcards\n  method: get\n  operationId: listPublicVcards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vcards\n  method: post\n  operationId: createPublicVcard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vcards/{vcard_id}\n  method: get\n  operationId: getPublicVcard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vcards/{vcard_id}\n\
  \  method: patch\n  operationId: updatePublicVcard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vcards/{vcard_id}\n  method: delete\n  operationId: deletePublicVcard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-subscriptions\n  method: get\n  operationId: listPublicWebhookSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-subscriptions\n  method: post\n  operationId: createPublicWebhookSubscription\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-subscriptions/{subscription_id}\n  method: get\n  operationId: getPublicWebhookSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-subscriptions/{subscription_id}\n  method: patch\n  operationId: updatePublicWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-subscriptions/{subscription_id}\n  method: delete\n\
  \  operationId: deletePublicWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-subscriptions/{subscription_id}/deliveries\n  method: get\n  operationId: listPublicWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-subscriptions/{subscription_id}/events/{event_id}/replay\n  method: post\n  operationId: replayPublicWebhookEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/messages/{message_id}/reactions\n  method: post\n  operationId: createPublicMessageReaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/{message_id}/reactions/{type}\n  method: delete\n  operationId: deletePublicMessageReaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chats/{chat_id}/typing\n  method: post\n  operationId: startPublicTypingIndicator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chats/{chat_id}/typing\n  method: delete\n  operationId: stopPublicTypingIndicator\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/chats/{chat_id}/read\n  method: post\n  operationId: markPublicChatRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/blujay-io/agentic-access/blujay-io-agentic-access.yml
summary_line: 79 operations · 47 acting · 1 human-in-the-loop
tags:
- Company
- Messaging
- I Message
- SMS
- RCS
- Sales
- CRM
- Webhook
- MCP
---
