---
acting_count: 50
action_class_counts:
  acting: 50
  connected: 35
api_specs:
- filename: famulor-io-account-api-openapi.yml
  format: yaml
  label: Famulor Account API
  slug: famulor-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-account-api-openapi.yml
- filename: famulor-io-ai-chatbot-api-openapi.yml
  format: yaml
  label: Famulor AI Chatbot API
  slug: famulor-io-ai-chatbot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-ai-chatbot-api-openapi.yml
- filename: famulor-io-ai-replies-api-openapi.yml
  format: yaml
  label: Famulor AI Replies API
  slug: famulor-io-ai-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-ai-replies-api-openapi.yml
- filename: famulor-io-assistants-api-openapi.yml
  format: yaml
  label: Famulor Assistants API
  slug: famulor-io-assistants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-assistants-api-openapi.yml
- filename: famulor-io-automations-api-openapi.yml
  format: yaml
  label: Famulor Automations API
  slug: famulor-io-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-automations-api-openapi.yml
- filename: famulor-io-calls-api-openapi.yml
  format: yaml
  label: Famulor Calls API
  slug: famulor-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-calls-api-openapi.yml
- filename: famulor-io-campaigns-api-openapi.yml
  format: yaml
  label: Famulor Campaigns API
  slug: famulor-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-campaigns-api-openapi.yml
- filename: famulor-io-conversations-api-openapi.yml
  format: yaml
  label: Famulor Conversations API
  slug: famulor-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-conversations-api-openapi.yml
- filename: famulor-io-folders-api-openapi.yml
  format: yaml
  label: Famulor Folders API
  slug: famulor-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-folders-api-openapi.yml
- filename: famulor-io-knowledge-bases-api-openapi.yml
  format: yaml
  label: Famulor Knowledge Bases API
  slug: famulor-io-knowledge-bases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-knowledge-bases-api-openapi.yml
- filename: famulor-io-labels-api-openapi.yml
  format: yaml
  label: Famulor Labels API
  slug: famulor-io-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-labels-api-openapi.yml
- filename: famulor-io-leads-api-openapi.yml
  format: yaml
  label: Famulor Leads API
  slug: famulor-io-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-leads-api-openapi.yml
- filename: famulor-io-mid-call-tools-api-openapi.yml
  format: yaml
  label: Famulor Mid-Call Tools API
  slug: famulor-io-mid-call-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-mid-call-tools-api-openapi.yml
- filename: famulor-io-phone-numbers-api-openapi.yml
  format: yaml
  label: Famulor Phone Numbers API
  slug: famulor-io-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-phone-numbers-api-openapi.yml
- filename: famulor-io-sip-trunks-api-openapi.yml
  format: yaml
  label: Famulor SIP Trunks API
  slug: famulor-io-sip-trunks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-sip-trunks-api-openapi.yml
- filename: famulor-io-sms-api-openapi.yml
  format: yaml
  label: Famulor SMS API
  slug: famulor-io-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-sms-api-openapi.yml
- filename: famulor-io-webhooks-api-openapi.yml
  format: yaml
  label: Famulor Webhooks API
  slug: famulor-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-webhooks-api-openapi.yml
- filename: famulor-io-whats-app-api-openapi.yml
  format: yaml
  label: Famulor Whats App API
  slug: famulor-io-whats-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famulor-io/openapi/famulor-io-whats-app-api-openapi.yml
consequence_counts:
  physical: 5
  read: 35
  safety-critical: 4
  write: 41
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Famulor Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /automate/conversations/{uuid}/disable-ai
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /user/assistants/disable-conversation-ended-webhook
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /user/assistants/disable-inbound-webhook
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /user/assistants/disable-webhook
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /conversations/{uuid}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /user/phone-numbers/purchase
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /user/sms
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /user/whatsapp/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /user/whatsapp/send-freeform
operation_count: 85
overview: 'Famulor exposes 85 API operations that an AI agent could call, of which 50 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 35 read, 41 write, 5 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Famulor
provider_slug: famulor-io
slug: famulor-io-agentic-access
source_filename: famulor-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/famulor-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 85\n  by_action_class:\n    acting: 50\n    connected: 35\n  by_consequence:\n    safety-critical: 4\n    write: 41\n    read: 35\n    physical: 5\n  human_in_the_loop_required: 4\noperations:\n- path: /automate/conversations/{uuid}/disable-ai\n  method: post\n  operationId: disableAI\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /automate/conversations/{uuid}/enable-ai\n\
  \  method: post\n  operationId: enableAI\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversations\n  method: post\n  operationId: createConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversations/{uuid}\n  method: get\n  operationId: getConversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/{uuid}/messages\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/ai/generate-reply\n  method: post\n  operationId: generateAIReply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/assistant\n  method: post\n  operationId: createAssistants\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /user/assistant/{id}\n  method: delete\n  operationId: deleteAssistant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/assistant/{id}\n  method: put\n  operationId: updateAssistant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/assistants/disable-conversation-ended-webhook\n  method: post\n  operationId: disableConversationEndedWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /user/assistants/disable-inbound-webhook\n  method: post\n  operationId: disableAssistantInboundWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /user/assistants/disable-webhook\n  method: post\n  operationId: disableAssistantWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit:\
  \ required\n- path: /user/assistants/enable-conversation-ended-webhook\n  method: post\n  operationId: enableConversationEndedWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/assistants/enable-inbound-webhook\n  method: post\n  operationId: enableAssistantInboundWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/assistants/get\n  method: get\n  operationId: listAssistants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /user/assistants/languages\n  method: get\n  operationId: retrieveAvailableLanguages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/assistants/models\n  method: get\n  operationId: retrieveAvailableModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/assistants/outbound\n  method: get\n  operationId: getOutboundAssistants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/assistants/phone-numbers\n  method: get\n  operationId: retrieveAvailablePhoneNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/assistants/synthesizer-providers\n\
  \  method: get\n  operationId: listSynthesizerProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/assistants/transcriber-providers\n  method: get\n  operationId: listTranscriberProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/assistants/voices\n  method: get\n  operationId: retrieveAvailableVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/automate/flows\n  method: post\n  operationId: createAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /user/automate/flows\n  method: get\n  operationId: listAutomations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/automate/flows/{id}\n  method: delete\n  operationId: deleteAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/automate/flows/{id}\n  method: get\n  operationId: getAutomation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/automate/flows/{id}\n  method: put\n  operationId: updateAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/automate/flows/{id}/restore\n  method: post\n  operationId: restorePreviousVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/automate/flows/{id}/runs\n  method: get\n  operationId: listAutomationRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/automate/flows/{id}/runs/{run_id}/retry\n  method: post\n  operationId: retryAutomationRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/automate/templates\n  method: get\n  operationId: listAutomationTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/automate/templates/{key}\n  method: post\n  operationId: applyAutomationTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/calls\n  method: get\n  operationId: listCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /user/calls/{id}\n  method: get\n  operationId: getCall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/calls/{id}\n  method: delete\n  operationId: deleteCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/campaign\n  method: post\n  operationId: createCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/campaign/{id}\n  method: delete\n  operationId: deleteCampaign\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/campaign/{id}\n  method: get\n  operationId: getCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/campaigns\n  method: get\n  operationId: listCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/campaigns/update-status\n  method: post\n  operationId: updateCampaignStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/conversations\n  method: get\n  operationId: listConversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/folder\n  method: post\n  operationId: createFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/folder/{id}\n  method: delete\n  operationId: deleteFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /user/folder/{id}\n  method: put\n  operationId: updateFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/folders\n  method: get\n  operationId: listFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/knowledgebases\n  method: post\n  operationId: createKnowledgeBase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/knowledgebases\n  method: get\n  operationId: listKnowledgeBases\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/knowledgebases/{id}\n  method: delete\n  operationId: deleteKnowledgeBase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/knowledgebases/{id}\n  method: get\n  operationId: getKnowledgeBase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/knowledgebases/{id}\n  method: put\n  operationId: updateKnowledgeBase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/knowledgebases/{knowledgebaseId}/documents\n  method: post\n  operationId: createDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/knowledgebases/{knowledgebaseId}/documents\n  method: get\n  operationId: listDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/knowledgebases/{knowledgebaseId}/documents/{documentId}\n  method: delete\n  operationId: deleteDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/knowledgebases/{knowledgebaseId}/documents/{documentId}\n  method: get\n  operationId: getDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/knowledgebases/{knowledgebaseId}/documents/{documentId}\n  method: put\n  operationId: updateDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/label\n  method: post\n  operationId: createLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/label/{id}\n  method: delete\n  operationId: deleteLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/label/{id}\n  method: put\n  operationId: updateLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/labels\n  method: get\n  operationId: listLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/lead\n\
  \  method: post\n  operationId: createLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/leads\n  method: get\n  operationId: listLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/leads/{id}\n  method: delete\n  operationId: deleteLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/leads/{id}\n  method: put\n  operationId: updateLead\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/make_call\n  method: post\n  operationId: makeCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/me\n  method: get\n  operationId: getUserInformation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/phone-numbers/{id}\n  method: delete\n  operationId: releasePhoneNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/phone-numbers/{id}\n  method: put\n  operationId: updatePhoneNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/phone-numbers/all\n  method: get\n  operationId: listPhoneNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/phone-numbers/purchase\n  method: post\n  operationId: purchasePhoneNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/phone-numbers/search\n  method: get\n  operationId: searchAvailablePhoneNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/phone-numbers/sip-trunks\n  method: post\n  operationId: createSIPTrunk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/phone-numbers/sip-trunks\n  method: get\n  operationId: listSIPTrunks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/phone-numbers/sip-trunks/{id}\n\
  \  method: get\n  operationId: getSIPTrunk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/phone-numbers/sip-trunks/{id}\n  method: put\n  operationId: updateSIPTrunk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/sms\n  method: post\n  operationId: sendSMS\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/tools\n  method: post\n  operationId:\
  \ createMidCallAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/tools\n  method: get\n  operationId: listMidCallActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/tools/{id}\n  method: delete\n  operationId: deleteMidCallAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/tools/{id}\n  method: get\n  operationId: getMidCallAction\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/tools/{id}\n  method: put\n  operationId: updateMidCallAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/whatsapp/send\n  method: post\n  operationId: sendWhatsAppTemplateMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/whatsapp/send-freeform\n  method: post\n  operationId: sendWhatsAppFreeformMessage\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/whatsapp/senders\n  method: get\n  operationId: getWhatsAppSenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/whatsapp/senders/{senderId}/templates\n  method: get\n  operationId: getWhatsAppTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/whatsapp/session-status\n  method: get\n  operationId: getWhatsAppSessionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n"
source_yaml_url: https://artifacts.apis.io/famulor-io/agentic-access/famulor-io-agentic-access.yml
summary_line: 85 operations · 50 acting · 4 human-in-the-loop
tags:
- Artificial Intelligence
- Voice
- Telephony
- No-Code
- GDPR
---
