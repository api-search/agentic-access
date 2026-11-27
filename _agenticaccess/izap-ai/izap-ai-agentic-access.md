---
acting_count: 50
action_class_counts:
  acting: 50
  connected: 27
api_specs:
- filename: izap-ai-api-tokens-api-openapi.yml
  format: yaml
  label: iZap.ai API Tokens API
  slug: izap-ai-api-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-api-tokens-api-openapi.yml
- filename: izap-ai-business-library-api-openapi.yml
  format: yaml
  label: iZap.ai Business Library API
  slug: izap-ai-business-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-business-library-api-openapi.yml
- filename: izap-ai-businesses-api-openapi.yml
  format: yaml
  label: iZap.ai Businesses API
  slug: izap-ai-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-businesses-api-openapi.yml
- filename: izap-ai-chats-api-openapi.yml
  format: yaml
  label: iZap.ai Chats API
  slug: izap-ai-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-chats-api-openapi.yml
- filename: izap-ai-contacts-api-openapi.yml
  format: yaml
  label: iZap.ai Contacts API
  slug: izap-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-contacts-api-openapi.yml
- filename: izap-ai-menus-api-openapi.yml
  format: yaml
  label: iZap.ai Menus API
  slug: izap-ai-menus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-menus-api-openapi.yml
- filename: izap-ai-messages-api-openapi.yml
  format: yaml
  label: iZap.ai Messages API
  slug: izap-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-messages-api-openapi.yml
- filename: izap-ai-transmissions-api-openapi.yml
  format: yaml
  label: iZap.ai Transmissions API
  slug: izap-ai-transmissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-transmissions-api-openapi.yml
- filename: izap-ai-webhooks-api-openapi.yml
  format: yaml
  label: iZap.ai Webhooks API
  slug: izap-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-webhooks-api-openapi.yml
- filename: izap-ai-whatsapp-cloud-api-openapi.yml
  format: yaml
  label: iZap.ai Whatsapp Cloud API
  slug: izap-ai-whatsapp-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-whatsapp-cloud-api-openapi.yml
- filename: izap-ai-whatsapp-templates-api-openapi.yml
  format: yaml
  label: iZap.ai Whatsapp Templates API
  slug: izap-ai-whatsapp-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-whatsapp-templates-api-openapi.yml
consequence_counts:
  physical: 4
  read: 27
  safety-critical: 3
  write: 43
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: iZap.ai Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/businesses/whatsapp_cloud/numbers/{number_id}/disconnect
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/me/api-tokens/{token_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/transmissions/{transmission_id}/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/businesses/whatsapp_cloud/send_catalog
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/chats/{chat_id}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/chats/{chat_id}/messages/sticker
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/chats/{chat_id}/messages/template
operation_count: 77
overview: 'iZap.ai exposes 77 API operations that an AI agent could call, of which 50 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read, 43 write, 4 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: iZap.ai
provider_slug: izap-ai
slug: izap-ai-agentic-access
source_filename: izap-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/izap-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 77\n  by_action_class:\n    connected: 27\n    acting: 50\n  by_consequence:\n    read: 27\n    write: 43\n    safety-critical: 3\n    physical: 4\n  human_in_the_loop_required: 3\noperations:\n- path: /api/v1/auth/token/introspect\n  method: get\n  operationId: introspectToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/businesses\n  method: post\n  operationId: createBusiness\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/chatbots/{chatbot_id}/contact-filter\n  method: get\n  operationId: getAssistantContactFilter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/businesses/chatbots/{chatbot_id}/contact-filter\n  method: put\n  operationId: setAssistantContactFilterMode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/chatbots/{chatbot_id}/contact-filter/entries\n  method: post\n  operationId: addAssistantContactFilterEntries\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/chatbots/{chatbot_id}/contact-filter/entries/{entry_id}\n  method: delete\n  operationId: deleteAssistantContactFilterEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/current\n  method: get\n  operationId: getCurrentBusiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/businesses/current\n  method: patch\n  operationId: updateCurrentBusiness\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/hours\n  method: get\n  operationId: getCurrentBusinessHours\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/businesses/hours\n  method: put\n  operationId: updateCurrentBusinessHours\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/library/documents\n  method: get\n  operationId: listBusinessLibraryDocuments\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/businesses/library/documents\n  method: post\n  operationId: uploadBusinessLibraryDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/library/documents/{document_id}\n  method: delete\n  operationId: deleteBusinessLibraryDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/library/images\n  method: get\n  operationId: listBusinessLibraryImages\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/businesses/library/images\n  method: post\n  operationId: uploadBusinessLibraryImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/library/images/{image_id}\n  method: delete\n  operationId: deleteBusinessLibraryImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/library/stickers\n  method: get\n  operationId: listBusinessLibraryStickers\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/businesses/library/stickers\n  method: post\n  operationId: uploadBusinessLibrarySticker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/library/stickers/{sticker_id}\n  method: delete\n  operationId: deleteBusinessLibrarySticker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/menus\n  method: get\n  operationId: listBusinessMenus\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/businesses/menus\n  method: post\n  operationId: createBusinessMenu\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/menus/{menu_id}\n  method: put\n  operationId: updateBusinessMenu\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/whatsapp_cloud/numbers\n  method: get\n  operationId: listCurrentWhatsAppNumbers\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/businesses/whatsapp_cloud/numbers/{number_id}\n  method: delete\n  operationId: deleteCurrentWhatsAppNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/whatsapp_cloud/numbers/{number_id}/assistant\n  method: put\n  operationId: setCurrentWhatsAppNumberAssistant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/whatsapp_cloud/numbers/{number_id}/disconnect\n\
  \  method: post\n  operationId: disconnectCurrentWhatsAppNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/businesses/whatsapp_cloud/numbers/{number_id}/live\n  method: get\n  operationId: getCurrentWhatsAppNumberLiveStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/businesses/whatsapp_cloud/register\n  method: post\n  operationId: registerCurrentWhatsAppNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/businesses/whatsapp_cloud/register/tasks/{task_id}\n  method: get\n  operationId: getCurrentWhatsAppNumberRegistrationTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/businesses/whatsapp_cloud/send_catalog\n  method: post\n  operationId: sendCurrentWhatsAppCatalog\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/whatsapp_cloud/waba_info\n  method: get\n  operationId: getCurrentWhatsAppBusinessAccountInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/chats\n  method: get\n  operationId: listCurrentBusinessChats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/chats\n  method: post\n  operationId: createChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chats/template-conversations\n  method: post\n  operationId: startTemplateConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chats/{chat_id}\n\
  \  method: delete\n  operationId: deleteChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chats/{chat_id}/messages\n  method: get\n  operationId: listChatMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/chats/{chat_id}/messages\n  method: post\n  operationId: sendChatMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chats/{chat_id}/messages/sticker\n\
  \  method: post\n  operationId: sendChatStickerMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chats/{chat_id}/messages/template\n  method: post\n  operationId: sendChatTemplateMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chats/{chat_id}/messages/{message_id}\n  method: post\n  operationId: getCurrentBusinessChatMessageDetails\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/chats/{chat_id}/pause\n  method: post\n  operationId: pauseChatAssistant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chats/{chat_id}/pause-status\n  method: get\n  operationId: getChatPauseStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/chats/{chat_id}/read\n  method: put\n  operationId: markChatRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chats/{chat_id}/snooze\n  method: put\n  operationId: snoozeChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chats/{chat_id}/status\n  method: put\n  operationId: setChatStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chats/{chat_id}/unpause\n  method: post\n  operationId: resumeChatAssistant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chats/{chat_id}/upload\n  method: post\n  operationId: uploadChatAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contacts\n  method: get\n  operationId: listContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts\n  method: post\n  operationId: createContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contacts/import\n  method: post\n  operationId: importContacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contacts/tags\n  method: get\n  operationId: listContactTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts/{contact_id}\n  method: get\n  operationId: getContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts/{contact_id}\n  method: patch\n  operationId: updateContact\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/api-tokens\n  method: get\n  operationId: listApiTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/api-tokens\n  method: post\n  operationId: createApiToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/api-tokens/{token_id}\n  method: delete\n  operationId: revokeApiToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/transmissions\n  method: get\n  operationId: listTransmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transmissions/preview\n  method: post\n  operationId: previewTransmission\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transmissions/{transmission_id}\n  method: get\n  operationId: getTransmission\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transmissions/{transmission_id}/archive\n  method: post\n\
  \  operationId: archiveTransmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transmissions/{transmission_id}/cancel\n  method: post\n  operationId: cancelTransmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transmissions/{transmission_id}/confirm\n  method: post\n  operationId: confirmTransmission\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/transmissions/{transmission_id}/release\n  method: post\n  operationId: releaseTransmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook-endpoints\n  method: get\n  operationId: listCurrentWebhookEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhook-endpoints\n  method: post\n  operationId: createCurrentWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook-endpoints/deliveries/{delivery_id}/resend\n  method: post\n  operationId: resendCurrentWebhookDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook-endpoints/{endpoint_id}\n  method: delete\n  operationId: deleteCurrentWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook-endpoints/{endpoint_id}\n  method: patch\n  operationId: updateCurrentWebhookEndpoint\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook-endpoints/{endpoint_id}/deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhook-endpoints/{endpoint_id}/rotate-secret\n  method: post\n  operationId: rotateCurrentWebhookSigningSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/whatsapp_templates\n  method: get\n  operationId:\
  \ listWhatsAppTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/whatsapp_templates\n  method: post\n  operationId: createWhatsAppTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/whatsapp_templates/sync\n  method: post\n  operationId: syncWhatsAppTemplates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/whatsapp_templates/{template_id}\n  method: delete\n  operationId: deleteWhatsAppTemplate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/whatsapp_templates/{template_id}\n  method: get\n  operationId: getWhatsAppTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/whatsapp_templates/{template_id}\n  method: patch\n  operationId: updateWhatsAppTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/whatsapp_templates/{template_id}/submit\n  method: post\n  operationId: submitWhatsAppTemplate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/izap-ai/agentic-access/izap-ai-agentic-access.yml
summary_line: 77 operations · 50 acting · 3 human-in-the-loop
tags:
- WhatsApp
- Restaurant
---
