---
acting_count: 49
action_class_counts:
  acting: 49
  connected: 44
api_specs:
- filename: agentphone-agent-webhooks-api-openapi.yml
  format: yaml
  label: AgentPhone Agent Webhooks API
  slug: agentphone-agent-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-agent-webhooks-api-openapi.yml
- filename: agentphone-agents-api-openapi.yml
  format: yaml
  label: AgentPhone Agents API
  slug: agentphone-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-agents-api-openapi.yml
- filename: agentphone-calls-api-openapi.yml
  format: yaml
  label: AgentPhone Calls API
  slug: agentphone-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-calls-api-openapi.yml
- filename: agentphone-contacts-api-openapi.yml
  format: yaml
  label: AgentPhone Contacts API
  slug: agentphone-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-contacts-api-openapi.yml
- filename: agentphone-conversations-api-openapi.yml
  format: yaml
  label: AgentPhone Conversations API
  slug: agentphone-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-conversations-api-openapi.yml
- filename: agentphone-location-api-openapi.yml
  format: yaml
  label: AgentPhone Location API
  slug: agentphone-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-location-api-openapi.yml
- filename: agentphone-messages-api-openapi.yml
  format: yaml
  label: AgentPhone Messages API
  slug: agentphone-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-messages-api-openapi.yml
- filename: agentphone-numbers-api-openapi.yml
  format: yaml
  label: AgentPhone Numbers API
  slug: agentphone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-numbers-api-openapi.yml
- filename: agentphone-registration-api-openapi.yml
  format: yaml
  label: AgentPhone Registration API
  slug: agentphone-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-registration-api-openapi.yml
- filename: agentphone-usage-api-openapi.yml
  format: yaml
  label: AgentPhone Usage API
  slug: agentphone-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-usage-api-openapi.yml
- filename: agentphone-webhooks-api-openapi.yml
  format: yaml
  label: AgentPhone Webhooks API
  slug: agentphone-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-webhooks-api-openapi.yml
- filename: agentphone-agent-signup-api-openapi.yml
  format: yaml
  label: AgentPhone Agent Signup API
  slug: agentphone-agent-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-agent-signup-api-openapi.yml
- filename: agentphone-contact-cards-api-openapi.yml
  format: yaml
  label: AgentPhone contact cards API
  slug: agentphone-contact-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-contact-cards-api-openapi.yml
- filename: agentphone-feedback-api-openapi.yml
  format: yaml
  label: AgentPhone Feedback API
  slug: agentphone-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-feedback-api-openapi.yml
- filename: agentphone-integrations-api-openapi.yml
  format: yaml
  label: AgentPhone Integrations API
  slug: agentphone-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-integrations-api-openapi.yml
- filename: agentphone-sip-trunks-api-openapi.yml
  format: yaml
  label: AgentPhone Sip Trunks API
  slug: agentphone-sip-trunks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-sip-trunks-api-openapi.yml
- filename: agentphone-verification-api-openapi.yml
  format: yaml
  label: AgentPhone Verification API
  slug: agentphone-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-verification-api-openapi.yml
- filename: agentphone-whatsapp-api-openapi.yml
  format: yaml
  label: AgentPhone WhatsApp API
  slug: agentphone-whatsapp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-whatsapp-api-openapi.yml
- filename: agentphone-caller-name-api-openapi.yml
  format: yaml
  label: AgentPhone caller name API
  slug: agentphone-caller-name-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-caller-name-api-openapi.yml
- filename: agentphone-subaccounts-api-openapi.yml
  format: yaml
  label: AgentPhone Subaccounts API
  slug: agentphone-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-subaccounts-api-openapi.yml
consequence_counts:
  physical: 4
  read: 44
  write: 45
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AgentPhone Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/conversations/{conversation_id}/typing
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/messages/{message_id}/reactions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/verify/send
operation_count: 93
overview: 'AgentPhone exposes 93 API operations that an AI agent could call, of which 49 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 44 read, 45 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AgentPhone
provider_slug: agentphone
slug: agentphone-agentic-access
source_filename: agentphone-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/agentphone-agent-signup-api-openapi.yml, openapi/agentphone-agent-webhooks-api-openapi.yml,\n  openapi/agentphone-agents-api-openapi.yml, openapi/agentphone-calls-api-openapi.yml, openapi/agentphone-contact-cards-api-openapi.yml,\n  openapi/agentphone-contactcards-api-openapi.yml, openapi/agentphone-contacts-api-openapi.yml,\n  openapi/agentphone-conversations-api-openapi.yml, openapi/agentphone-feedback-api-openapi.yml,\n  openapi/agentphone-integrations-api-openapi.yml, openapi/agentphone-location-api-openapi.yml,\n  openapi/agentphone-messages-api-openapi.yml, openapi/agentphone-numbers-api-openapi.yml, openapi/agentphone-registration-api-openapi.yml,\n  openapi/agentphone-sip-trunks-api-openapi.yml, openapi/agentphone-subaccounts-api-openapi.yml,\n  openapi/agentphone-usage-api-openapi.yml, openapi/agentphone-verification-api-openapi.yml,\n  openapi/agentphone-webhooks-api-openapi.yml, openapi/agentphone-whatsapp-api-openapi.yml\n\
  description: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 93\n  by_action_class:\n    acting: 49\n    connected: 44\n  by_consequence:\n    write: 45\n    read: 44\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v0/agent/sign-up\n  method: post\n  operationId: agent_sign_up_v0_agent_sign_up_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/agent/verify\n  method: post\n  operationId: agent_verify_v0_agent_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}/webhook\n  method: get\n  operationId: get-agent-webhook-v-1-agents-agent-id-webhook-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agent_id}/webhook\n  method: post\n  operationId: create-or-update-agent-webhook-v-1-agents-agent-id-webhook-post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}/webhook\n  method: delete\n  operationId: delete-agent-webhook-v-1-agents-agent-id-webhook-delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}/webhook/deliveries\n  method: get\n  operationId: list-agent-deliveries-v-1-agents-agent-id-webhook-deliveries-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agent_id}/webhook/test\n  method: post\n  operationId: test-agent-webhook-v-1-agents-agent-id-webhook-test-post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/voices\n\
  \  method: get\n  operationId: list-voices-v-1-agents-voices-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents\n  method: get\n  operationId: list-agents-v-1-agents-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents\n  method: post\n  operationId: create-agent-v-1-agents-post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}\n  method: get\n  operationId: get-agent-v-1-agents-agent-id-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agent_id}\n  method: delete\n  operationId: delete-agent-v-1-agents-agent-id-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}\n  method: patch\n  operationId: update-agent-v-1-agents-agent-id-patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}/numbers\n  method: post\n  operationId: attach-number-to-agent-v-1-agents-agent-id-numbers-post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}/numbers/{number_id}\n  method: delete\n  operationId: detach-number-from-agent-v-1-agents-agent-id-numbers-number-id-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}/conversations\n  method: get\n  operationId: list-agent-conversations-v-1-agents-agent-id-conversations-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agent_id}/calls\n  method: get\n  operationId: list-agent-calls-v-1-agents-agent-id-calls-get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls\n  method: get\n  operationId: list-calls-v-1-calls-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls\n  method: post\n  operationId: create-outbound-call-v-1-calls-post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls/web\n  method: post\n  operationId: create-web-call-v-1-calls-web-post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls/{call_id}\n  method: get\n  operationId: get-call-v-1-calls-call-id-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls/{call_id}/end\n  method: post\n  operationId: end-call-v-1-calls-call-id-end-post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls/{call_id}/recording\n  method: get\n  operationId: get-call-recording-v-1-calls-call-id-recording-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls/{call_id}/transcript\n\
  \  method: get\n  operationId: get-call-transcript-v-1-calls-call-id-transcript-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls/{call_id}/transcript/stream\n  method: get\n  operationId: stream-call-transcript-v-1-calls-call-id-transcript-stream-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/{number_id}/calls\n  method: get\n  operationId: list-calls-for-number-v-1-numbers-number-id-calls-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/{number_id}/contact-card\n  method: get\n  operationId: get_contact_card_v1_numbers__number_id__contact_card_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/{number_id}/contact-card\n  method: put\n  operationId: put_contact_card_v1_numbers__number_id__contact_card_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{number_id}/contact-card\n  method: delete\n  operationId: delete_contact_card_v1_numbers__number_id__contact_card_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{number_id}/contact-card\n  method: get\n  operationId: get-contact-card-v-1-numbers-number-id-contact-card-get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/{number_id}/contact-card\n  method: put\n  operationId: put-contact-card-v-1-numbers-number-id-contact-card-put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{number_id}/contact-card\n  method: delete\n  operationId: delete-contact-card-v-1-numbers-number-id-contact-card-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts\n \
  \ method: get\n  operationId: list-contacts-v-1-contacts-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts\n  method: post\n  operationId: create-contact-v-1-contacts-post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/capabilities\n  method: get\n  operationId: get-contact-capabilities-v-1-contacts-capabilities-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{contact_id}\n  method: get\n  operationId: get-contact-v-1-contacts-contact-id-get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{contact_id}\n  method: delete\n  operationId: delete-contact-v-1-contacts-contact-id-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}\n  method: patch\n  operationId: update-contact-v-1-contacts-contact-id-patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversations\n  method: get\n  operationId: list-conversations-v-1-conversations-get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversations/{conversation_id}\n  method: get\n  operationId: get-conversation-v-1-conversations-conversation-id-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversations/{conversation_id}\n  method: patch\n  operationId: update-conversation-v-1-conversations-conversation-id-patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversations/{conversation_id}/messages\n  method: get\n  operationId: get-conversation-messages-v-1-conversations-conversation-id-messages-get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversations/{conversation_id}/typing\n  method: post\n  operationId: send-typing-indicator-v-1-conversations-conversation-id-typing-post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversations/{conversation_id}/background\n  method: post\n  operationId: set-chat-background-v-1-conversations-conversation-id-background-post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/conversations/{conversation_id}/background\n  method: delete\n  operationId: remove-chat-background-v-1-conversations-conversation-id-background-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feedback\n  method: post\n  operationId: submit_feedback_v1_feedback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/supabase/connect\n  method: post\n  operationId: supabase_connect_code_integrations_supabase_connect_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/supabase/connect\n  method: get\n  operationId: supabase_connect_integrations_supabase_connect_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/supabase/status\n  method: get\n  operationId: supabase_status_integrations_supabase_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/supabase/token\n  method: get\n  operationId: supabase_token_integrations_supabase_token_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /integrations/supabase\n  method: delete\n  operationId: supabase_disconnect_integrations_supabase_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/location/{phone_number}\n  method: get\n  operationId: get-location-v-1-location-phone-number-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/location/refresh\n  method: post\n  operationId: refresh-locations-v-1-location-refresh-post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/messages\n  method: post\n  operationId: send-message-v-1-messages-post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/{message_id}/reactions\n  method: post\n  operationId: send-reaction-v-1-messages-message-id-reactions-post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers\n  method: get\n  operationId: list-numbers-v-1-numbers-get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers\n  method: post\n  operationId: create-number-v-1-numbers-post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{number_id}\n  method: get\n  operationId: get-number-v-1-numbers-number-id-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/{number_id}\n  method: delete\n  operationId: delete-number-v-1-numbers-number-id-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{number_id}/messages\n  method: get\n  operationId: get-messages-v-1-numbers-number-id-messages-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/register/status\n  method: get\n  operationId: get-registration-status-v-1-register-status-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/register\n  method: post\n  operationId: register-a-2-p-v-1-register-post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/sip-trunks\n  method: get\n  operationId: list_sip_trunks_v1_sip_trunks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sip-trunks\n  method: post\n  operationId: create_sip_trunk_v1_sip_trunks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sip-trunks/{trunk_id}\n  method: get\n  operationId: get_sip_trunk_v1_sip_trunks__trunk_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sip-trunks/{trunk_id}\n  method: patch\n  operationId: update_sip_trunk_v1_sip_trunks__trunk_id__patch\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sip-trunks/{trunk_id}\n  method: delete\n  operationId: delete_sip_trunk_v1_sip_trunks__trunk_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sub-accounts\n  method: get\n  operationId: list-sub-accounts-v-1-sub-accounts-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sub-accounts\n  method: post\n  operationId: create-sub-account-v-1-sub-accounts-post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sub-accounts/{sub_account_id}\n  method: delete\n  operationId: delete-sub-account-v-1-sub-accounts-sub-account-id-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sub-accounts/{sub_account_id}\n  method: patch\n  operationId: update-sub-account-v-1-sub-accounts-sub-account-id-patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: get-usage-v-1-usage-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/daily\n  method: get\n  operationId: get-daily-usage-v-1-usage-daily-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/monthly\n  method: get\n  operationId: get-monthly-usage-v-1-usage-monthly-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/by-number\n  method: get\n  operationId: get-usage-by-number-v-1-usage-by-number-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/usage/by-agent\n  method: get\n  operationId: get-usage-by-agent-v-1-usage-by-agent-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify/send\n  method: post\n  operationId: send_verification_v1_verify_send_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify/check\n  method: post\n  operationId: check_verification_v1_verify_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: get-webhook-v-1-webhooks-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: create-or-update-webhook-v-1-webhooks-post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: delete\n  operationId: delete-webhook-v-1-webhooks-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/webhooks/deliveries\n  method: get\n  operationId: list-deliveries-v-1-webhooks-deliveries-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/deliveries/stats\n  method: get\n  operationId: delivery-stats-v-1-webhooks-deliveries-stats-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/deliveries/all-time\n  method: get\n  operationId: all-time-stats-v-1-webhooks-deliveries-all-time-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/test\n  method: post\n  operationId: test-webhook-v-1-webhooks-test-post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/whatsapp/connect\n  method: post\n  operationId: whatsapp_connect_integrations_whatsapp_connect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/whatsapp/{connection_id}/available-numbers\n  method: get\n  operationId: whatsapp_available_numbers_integrations_whatsapp__connection_id__available_numbers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/whatsapp/{connection_id}/numbers\n  method:\
  \ post\n  operationId: whatsapp_connect_number_integrations_whatsapp__connection_id__numbers_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/whatsapp/{connection_id}/templates\n  method: get\n  operationId: whatsapp_list_templates_integrations_whatsapp__connection_id__templates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/whatsapp/{connection_id}/templates\n  method: post\n  operationId: whatsapp_create_template_integrations_whatsapp__connection_id__templates_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/whatsapp/{connection_id}/templates\n  method: delete\n  operationId: whatsapp_delete_template_integrations_whatsapp__connection_id__templates_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/whatsapp/status\n  method: get\n  operationId: whatsapp_status_integrations_whatsapp_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/whatsapp/{connection_id}\n  method: delete\n  operationId: whatsapp_disconnect_integrations_whatsapp__connection_id__delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/agentphone/agentic-access/agentphone-agentic-access.yml
summary_line: 93 operations · 49 acting
tags:
- Company
- Telephony
- Phone Numbers
- SMS
- Voice
- AI Agents
- Messaging
- Communications
- Webhook
- MCP
- I Message
---
