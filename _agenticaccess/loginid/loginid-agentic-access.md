---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 2
api_specs:
- filename: loginid-auth-api-openapi.yml
  format: yaml
  label: LoginID Auth API
  slug: loginid-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-auth-api-openapi.yml
- filename: loginid-client-events-api-openapi.yml
  format: yaml
  label: LoginID Client Events API
  slug: loginid-client-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-client-events-api-openapi.yml
- filename: loginid-mfa-api-openapi.yml
  format: yaml
  label: LoginID Mfa API
  slug: loginid-mfa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-mfa-api-openapi.yml
- filename: loginid-passkeys-api-openapi.yml
  format: yaml
  label: LoginID Passkeys API
  slug: loginid-passkeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-passkeys-api-openapi.yml
- filename: loginid-reg-api-openapi.yml
  format: yaml
  label: LoginID Reg API
  slug: loginid-reg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-reg-api-openapi.yml
- filename: loginid-tx-api-openapi.yml
  format: yaml
  label: LoginID Tx API
  slug: loginid-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-tx-api-openapi.yml
consequence_counts:
  read: 2
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LoginID Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'LoginID exposes 24 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 22 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LoginID
provider_slug: loginid
slug: loginid-agentic-access
source_filename: loginid-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: generated\nsource: openapi/loginid-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    acting: 22\n    connected: 2\n  by_consequence:\n    write: 22\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /fido2/v2/auth/complete\n  method: post\n  operationId: auth#authComplete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/auth/init\n  method: post\n  operationId: auth#authInit\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/auth/otp\n  method: post\n  operationId: auth#authCodeRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - auth:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/auth/otp/email\n  method: post\n  operationId: auth#authCodeRequestEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /fido2/v2/auth/otp/sms\n  method: post\n  operationId: auth#authCodeRequestSMS\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/auth/otp/verify\n  method: post\n  operationId: auth#authCodeVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/client-events/submit\n  method: post\n  operationId: client-events#submit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/mfa/begin\n  method: post\n  operationId: mfa#mfaBegin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/mfa/discover\n  method: post\n  operationId: mfa#mfaDiscover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/mfa/otp/request\n  method: post\n  operationId: mfa#mfaOtpRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/mfa/otp/verify\n  method: post\n  operationId: mfa#mfaOtpVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/mfa/passkey/auth\n  method: post\n  operationId: mfa#mfaPasskeyAuth\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/mfa/passkey/reg\n  method: post\n  operationId: mfa#mfaPasskeyReg\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/mfa/passkey/tx\n  method: post\n  operationId: mfa#mfaPasskeyTx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/mfa/payload\n  method: post\n  operationId: mfa#mfaPayloadUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/mfa/third-party/verify\n\
  \  method: post\n  operationId: mfa#mfaThirdPartyAuthVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/passkeys\n  method: get\n  operationId: passkeys#passkeysList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - passkey:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fido2/v2/passkeys/{id}\n  method: delete\n  operationId: passkeys#passkeyDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - passkey:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /fido2/v2/passkeys/{id}\n  method: put\n  operationId: passkeys#passkeyRename\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - passkey:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/passkeys/aaguid/{aaguid}\n  method: get\n  operationId: passkeys#aaguidMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - passkey:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fido2/v2/reg/complete\n  method: post\n  operationId: reg#regComplete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /fido2/v2/reg/init\n  method: post\n  operationId: reg#regInit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - reg:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/tx/complete\n  method: post\n  operationId: tx#txComplete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fido2/v2/tx/init\n  method: post\n  operationId: tx#txInit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/loginid/agentic-access/loginid-agentic-access.yml
summary_line: 24 operations · 22 acting
tags:
- Company
- Authentication
- Artificial Intelligence
- Identity
- OAuth
- Security
---
