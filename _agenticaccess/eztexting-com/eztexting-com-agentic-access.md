---
acting_count: 33
action_class_counts:
  acting: 33
  connected: 24
api_specs:
- filename: eztexting-com-blocks-api-openapi.yml
  format: yaml
  label: EZ Texting Blocks API
  slug: eztexting-com-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-blocks-api-openapi.yml
- filename: eztexting-com-contact-fields-api-openapi.yml
  format: yaml
  label: EZ Texting Contact Fields API
  slug: eztexting-com-contact-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-contact-fields-api-openapi.yml
- filename: eztexting-com-contact-groups-api-openapi.yml
  format: yaml
  label: EZ Texting Contact Groups API
  slug: eztexting-com-contact-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-contact-groups-api-openapi.yml
- filename: eztexting-com-contacts-api-openapi.yml
  format: yaml
  label: EZ Texting Contacts API
  slug: eztexting-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-contacts-api-openapi.yml
- filename: eztexting-com-conversations-api-openapi.yml
  format: yaml
  label: EZ Texting Conversations API
  slug: eztexting-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-conversations-api-openapi.yml
- filename: eztexting-com-credits-api-openapi.yml
  format: yaml
  label: EZ Texting Credits API
  slug: eztexting-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-credits-api-openapi.yml
- filename: eztexting-com-keywords-api-openapi.yml
  format: yaml
  label: EZ Texting Keywords API
  slug: eztexting-com-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-keywords-api-openapi.yml
- filename: eztexting-com-media-files-api-openapi.yml
  format: yaml
  label: EZ Texting Media Files API
  slug: eztexting-com-media-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-media-files-api-openapi.yml
- filename: eztexting-com-message-reports-api-openapi.yml
  format: yaml
  label: EZ Texting Message Reports API
  slug: eztexting-com-message-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-message-reports-api-openapi.yml
- filename: eztexting-com-message-templates-api-openapi.yml
  format: yaml
  label: EZ Texting Message Templates API
  slug: eztexting-com-message-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-message-templates-api-openapi.yml
- filename: eztexting-com-messages-api-openapi.yml
  format: yaml
  label: EZ Texting Messages API
  slug: eztexting-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-messages-api-openapi.yml
- filename: eztexting-com-tokens-api-openapi.yml
  format: yaml
  label: EZ Texting Tokens API
  slug: eztexting-com-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-tokens-api-openapi.yml
- filename: eztexting-com-webhooks-api-openapi.yml
  format: yaml
  label: EZ Texting Webhooks API
  slug: eztexting-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 24
  safety-critical: 1
  write: 30
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: EZ Texting Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/tokens/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/credits/purchase
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/keywords/{keyword}/purchase
operation_count: 57
overview: 'EZ Texting exposes 57 API operations that an AI agent could call, of which 33 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 30 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EZ Texting
provider_slug: eztexting-com
slug: eztexting-com-agentic-access
source_filename: eztexting-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/eztexting-com-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 57\n  by_action_class:\n    acting: 33\n    connected: 24\n  by_consequence:\n    write: 30\n    read: 24\n    physical: 2\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/blocks\n  method: post\n  operationId: blockOutboundTexts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/campaign-info\n  method:\
  \ get\n  operationId: listCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/contact-fields\n  method: get\n  operationId: list_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/contact-fields\n  method: post\n  operationId: create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/contact-fields/{id}\n  method: put\n  operationId: update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/contact-fields/{id}\n  method: delete\n  operationId: delete_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/contact-groups\n  method: get\n  operationId: list_2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/contact-groups\n  method: post\n  operationId: create_1\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/contact-groups/{id}\n  method: get\n  operationId: get_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/contact-groups/{id}\n  method: put\n  operationId: update_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/contact-groups/{id}\n  method: delete\n  operationId: delete_2\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/contact-groups/{id}/contacts\n  method: post\n  operationId: contactsAdd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/contact-groups/{id}/contacts\n  method: delete\n  operationId: contactsRemove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/contacts\n  method: get\n  operationId: list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/contacts\n  method: post\n  operationId: createOrUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/contacts/batch\n  method: post\n  operationId: createOrUpdateBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/contacts/{phoneNumber}\n  method: get\n  operationId: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/contacts/{phoneNumber}\n  method: delete\n  operationId: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/conversations\n  method: get\n  operationId: list_3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/conversations/conversation/{userNumber}/{contactNumber}\n\
  \  method: get\n  operationId: messageList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/conversations/conversation/{userNumber}/{contactNumber}/archive\n  method: post\n  operationId: archive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/conversations/conversation/{userNumber}/{contactNumber}/restore\n  method: post\n  operationId: restore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/conversations/messages/read\n  method: post\n  operationId: messageRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/conversations/messages/unread\n  method: post\n  operationId: messageUnread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/credits\n  method: get\n  operationId: creditBalance\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/credits/purchase\n  method: post\n  operationId: purchaseCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/keywords\n  method: get\n  operationId: list_4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/keywords/{keyword}\n  method: get\n  operationId: get_2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/keywords/{keyword}\n  method: put\n  operationId: updateSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/keywords/{keyword}/acquire\n  method: post\n  operationId: acquire\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/keywords/{keyword}/check\n  method: get\n  operationId: check\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/keywords/{keyword}/purchase\n  method: post\n  operationId: acquire_1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/keywords/{keyword}/release\n  method: delete\n  operationId: release\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/media-files\n  method:\
  \ get\n  operationId: list_5\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/media-files\n  method: post\n  operationId: create_2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/media-files/{id}\n  method: get\n  operationId: get_3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/media-files/{id}\n  method: delete\n  operationId: delete_3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/message-details/{id}\n  method: get\n  operationId: details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/message-reports/{id}\n  method: get\n  operationId: get_4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/message-reports/{id}/responses/delivery\n  method: get\n  operationId: listResponsesDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n\
  \    - read\n    - write\n- path: /v1/message-reports/{id}/responses/engagement\n  method: get\n  operationId: listResponsesEngagement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/message-reports/{id}/responses/link\n  method: get\n  operationId: listResponsesLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/message-templates\n  method: get\n  operationId: list_7\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/message-templates\n  method: post\n  operationId: create_4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/message-templates/{id}\n  method: get\n  operationId: get_5\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/message-templates/{id}\n  method: put\n  operationId: update_2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/message-templates/{id}\n  method: delete\n  operationId: delete_5\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/messages\n  method: get\n  operationId: list_6\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/messages\n  method: post\n  operationId: create_3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/messages\n  method: delete\n  operationId: delete_4\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/tokens/create\n  method: post\n  operationId: create_5\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/tokens/refresh\n  method: post\n  operationId: refresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n\
  \    - read\n    - write\n- path: /v1/tokens/revoke\n  method: post\n  operationId: revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/webhooks/subscriptions\n  method: get\n  operationId: list_8\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/webhooks/subscriptions\n  method: post\n  operationId: create_6\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/webhooks/subscriptions/{id}\n  method: get\n  operationId: get_6\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /v1/webhooks/subscriptions/{id}\n  method: delete\n  operationId: delete_6\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n"
source_yaml_url: https://artifacts.apis.io/eztexting-com/agentic-access/eztexting-com-agentic-access.yml
summary_line: 57 operations · 33 acting · 1 human-in-the-loop
tags:
- SMS
- Marketing
- Communications
- Text Messaging
---
