---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 9
api_specs:
- filename: smsvertpro-com-authentification-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Authentification API
  slug: smsvertpro-com-authentification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-authentification-api-openapi.yml
- filename: smsvertpro-com-compte-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Compte API
  slug: smsvertpro-com-compte-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-compte-api-openapi.yml
- filename: smsvertpro-com-contacts-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Contacts API
  slug: smsvertpro-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-contacts-api-openapi.yml
- filename: smsvertpro-com-envoi-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Envoi API
  slug: smsvertpro-com-envoi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-envoi-api-openapi.yml
- filename: smsvertpro-com-liste-noire-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Liste noire API
  slug: smsvertpro-com-liste-noire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-liste-noire-api-openapi.yml
- filename: smsvertpro-com-otp-api-openapi.yml
  format: yaml
  label: SMS Vert Pro OTP API
  slug: smsvertpro-com-otp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-otp-api-openapi.yml
- filename: smsvertpro-com-rapports-et-reponses-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Rapports et réponses API
  slug: smsvertpro-com-rapports-et-reponses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-rapports-et-reponses-api-openapi.yml
consequence_counts:
  physical: 2
  read: 9
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SMS Vert Pro Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /send_sms
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transfer
operation_count: 26
overview: 'SMS Vert Pro exposes 26 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 15 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SMS Vert Pro
provider_slug: smsvertpro-com
slug: smsvertpro-com-agentic-access
source_filename: smsvertpro-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/smsvertpro-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    acting: 17\n    connected: 9\n  by_consequence:\n    write: 15\n    physical: 2\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /generate_token\n  method: post\n  operationId: generateToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /send_sms\n  method: post\n  operationId: sendSms\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cancel\n  method: post\n  operationId: cancelScheduled\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports\n  method: post\n  operationId: getReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /number_history\n  method: post\n  operationId: getNumberHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /responses\n  method: post\n  operationId: getResponses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sms_2way\n  method: post\n  operationId: getRecentReplies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits\n  method: post\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /infos_compte\n  method: post\n  operationId: getAccountInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /infos_sms\n  method: post\n  operationId: getSmsPrice\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /add_subaccount\n  method: post\n  operationId: createSubaccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transfer\n  method: post\n  operationId: transferCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /create_account\n  method: post\n  operationId: createAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate_otp\n  method: post\n  operationId: generateOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify_otp\n  method: post\n  operationId: verifyOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blacklist\n  method: post\n  operationId: getBlacklist\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /add_blacklist\n  method: post\n  operationId: addToBlacklist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clean_blacklist\n  method: post\n  operationId: cleanBlacklistedContacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /create_list\n  method: post\n  operationId: createList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /add_contacts\n  method: post\n  operationId: addContacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /get_contacts\n  method: post\n  operationId: getContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /update_contact\n  method: post\n  operationId: updateContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /delete_contact\n  method: post\n  operationId: deleteContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /delete_list\n  method: post\n  operationId: deleteList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify_numbers\n  method: post\n  operationId: verifyNumbers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deduplicate\n  method: post\n  operationId: deduplicateList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/smsvertpro-com/agentic-access/smsvertpro-com-agentic-access.yml
summary_line: 26 operations · 17 acting
tags:
- SMS
- Marketing
- Messaging
- France
- MCP
- OTP
- RCS
- Transactional Messaging
---
