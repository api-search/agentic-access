---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 17
api_specs:
- filename: smstunnel-io-account-api-openapi.yml
  format: yaml
  label: SMSTunnel Account API
  slug: smstunnel-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-account-api-openapi.yml
- filename: smstunnel-io-other-tools-formats-api-openapi.yml
  format: yaml
  label: SMSTunnel Other tools' formats API
  slug: smstunnel-io-other-tools-formats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-other-tools-formats-api-openapi.yml
- filename: smstunnel-io-phones-api-openapi.yml
  format: yaml
  label: SMSTunnel Phones API
  slug: smstunnel-io-phones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-phones-api-openapi.yml
- filename: smstunnel-io-received-texts-api-openapi.yml
  format: yaml
  label: SMSTunnel Received texts API
  slug: smstunnel-io-received-texts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-received-texts-api-openapi.yml
- filename: smstunnel-io-scheduled-texts-api-openapi.yml
  format: yaml
  label: SMSTunnel Scheduled texts API
  slug: smstunnel-io-scheduled-texts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-scheduled-texts-api-openapi.yml
- filename: smstunnel-io-texts-api-openapi.yml
  format: yaml
  label: SMSTunnel Texts API
  slug: smstunnel-io-texts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-texts-api-openapi.yml
- filename: smstunnel-io-twilio-compatible-api-openapi.yml
  format: yaml
  label: SMSTunnel Twilio Compatible API
  slug: smstunnel-io-twilio-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-twilio-compatible-api-openapi.yml
consequence_counts:
  physical: 6
  read: 17
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SMSTunnel Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /2010-04-01/Accounts/{AccountSid}/Messages.json
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/sms/compat/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/sms/compat/send-2fa
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/sms/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/sms/send-2fa
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cgi-bin/sms_send
operation_count: 32
overview: 'SMSTunnel exposes 32 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 9 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SMSTunnel
provider_slug: smstunnel-io
slug: smstunnel-io-agentic-access
source_filename: smstunnel-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/smstunnel-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    acting: 15\n    connected: 17\n  by_consequence:\n    physical: 6\n    read: 17\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/sms/send\n  method: post\n  operationId: sendText\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sms/send-2fa\n  method: post\n  operationId:\
  \ sendSignInCode\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sms/status/{messageId}\n  method: get\n  operationId: getTextStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sms/scheduled\n  method: get\n  operationId: listScheduledTexts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sms/scheduled/{id}\n  method: get\n  operationId: getScheduledText\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/sms/scheduled/{id}\n  method: delete\n  operationId: cancelScheduledText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sms/received\n  method: get\n  operationId: listReceivedTexts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/received-forwarding\n  method: get\n  operationId: getReceivedForwarding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/devices\n  method: get\n  operationId: listPhones\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/devices/{deviceId}/e2e-status\n  method: get\n  operationId: getPhoneEncryptionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/devices/{deviceId}/public-key\n  method: get\n  operationId: getPhonePublicKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sms/compat/send\n  method: post\n  operationId: compatSendPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sms/compat/send\n  method: get\n  operationId: compatSendGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sms/compat/send-2fa\n  method: post\n  operationId: compatSendSignInCode\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sms/compat/logto\n  method: post\n  operationId: compatLogto\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sms/compat/zitadel\n  method: post\n  operationId: compatZitadel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cgi-bin/sms_send\n  method: post\n  operationId: modemSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2010-04-01/Accounts/{AccountSid}.json\n\
  \  method: get\n  operationId: twilioFetchAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2010-04-01/Accounts/{AccountSid}/Messages.json\n  method: post\n  operationId: twilioCreateMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2010-04-01/Accounts/{AccountSid}/Messages.json\n  method: get\n  operationId: twilioListMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2010-04-01/Accounts/{AccountSid}/Messages/{Sid}.json\n  method: get\n  operationId: twilioFetchMessage\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/Services\n  method: post\n  operationId: verifyCreateService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/Services\n  method: get\n  operationId: verifyListServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/Services/{ServiceSid}\n  method: get\n  operationId: verifyFetchService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/Services/{ServiceSid}\n  method: post\n \
  \ operationId: verifyUpdateService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/Services/{ServiceSid}\n  method: delete\n  operationId: verifyDeleteService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/Services/{ServiceSid}/Verifications\n  method: post\n  operationId: verifyStartVerification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v2/Services/{ServiceSid}/Verifications/{Sid}\n  method: get\n  operationId: verifyFetchVerification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/Services/{ServiceSid}/Verifications/{Sid}\n  method: post\n  operationId: verifyUpdateVerification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/Services/{ServiceSid}/VerificationCheck\n  method: post\n  operationId: verifyCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/PhoneNumbers/{PhoneNumber}\n  method: get\n  operationId: lookupPhoneNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/smstunnel-io/agentic-access/smstunnel-io-agentic-access.yml
summary_line: 32 operations · 15 acting
tags:
- SMS
- Messaging
- Encryption
- Free Tier
- Company
---
