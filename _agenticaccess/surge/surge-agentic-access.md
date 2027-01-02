---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 23
api_specs:
- filename: surge-accounts-api-openapi.yml
  format: yaml
  label: Surge Accounts API
  slug: surge-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-accounts-api-openapi.yml
- filename: surge-audiences-api-openapi.yml
  format: yaml
  label: Surge Audiences API
  slug: surge-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-audiences-api-openapi.yml
- filename: surge-blasts-api-openapi.yml
  format: yaml
  label: Surge Blasts API
  slug: surge-blasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-blasts-api-openapi.yml
- filename: surge-blocked-contacts-api-openapi.yml
  format: yaml
  label: Surge Blocked contacts API
  slug: surge-blocked-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-blocked-contacts-api-openapi.yml
- filename: surge-campaigns-api-openapi.yml
  format: yaml
  label: Surge Campaigns API
  slug: surge-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-campaigns-api-openapi.yml
- filename: surge-contacts-api-openapi.yml
  format: yaml
  label: Surge Contacts API
  slug: surge-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-contacts-api-openapi.yml
- filename: surge-messages-api-openapi.yml
  format: yaml
  label: Surge Messages API
  slug: surge-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-messages-api-openapi.yml
- filename: surge-phone-numbers-api-openapi.yml
  format: yaml
  label: Surge Phone numbers API
  slug: surge-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-phone-numbers-api-openapi.yml
- filename: surge-recordings-api-openapi.yml
  format: yaml
  label: Surge Recordings API
  slug: surge-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-recordings-api-openapi.yml
- filename: surge-tokens-api-openapi.yml
  format: yaml
  label: Surge Tokens API
  slug: surge-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-tokens-api-openapi.yml
- filename: surge-toll-free-campaigns-api-openapi.yml
  format: yaml
  label: Surge Toll-Free Campaigns API
  slug: surge-toll-free-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-toll-free-campaigns-api-openapi.yml
- filename: surge-users-api-openapi.yml
  format: yaml
  label: Surge Users API
  slug: surge-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-users-api-openapi.yml
- filename: surge-verifications-api-openapi.yml
  format: yaml
  label: Surge Verifications API
  slug: surge-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-verifications-api-openapi.yml
consequence_counts:
  physical: 2
  read: 23
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Surge Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /accounts/{account_id}/blasts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /accounts/{account_id}/phone_numbers
operation_count: 49
overview: 'Surge exposes 49 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 24 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Surge
provider_slug: surge
slug: surge-agentic-access
source_filename: surge-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/surge-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 49\n  by_action_class:\n    connected: 23\n    acting: 26\n  by_consequence:\n    read: 23\n    write: 24\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /accounts\n  method: get\n  operationId: ListAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: post\n  operationId: CreateAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}/audiences\n  method: post\n  operationId: CreateAudience\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}/available_phone_numbers\n  method: get\n  operationId: ListAvailablePhoneNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/blasts\n  method: post\n  operationId: SendBlast\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}/blocked_contacts\n  method: get\n  operationId: ListBlockedContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/blocked_contacts\n  method: post\n  operationId: CreateBlockedContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}/brand_verification_messages\n  method: post\n  operationId: ResendBrandVerificationMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}/campaigns\n  method: get\n  operationId: ListCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/campaigns\n  method: post\n  operationId: CreateCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}/contacts\n  method: get\n  operationId: ListContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/contacts\n\
  \  method: post\n  operationId: CreateContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}/messages\n  method: get\n  operationId: ListMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/messages\n  method: post\n  operationId: CreateMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}/phone_numbers\n  method: get\n  operationId: ListPhoneNumbers\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/phone_numbers\n  method: post\n  operationId: PurchasePhoneNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}/recordings\n  method: get\n  operationId: ListRecordings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/status\n  method: get\n  operationId: CheckAccountStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/toll_free_campaigns\n  method: get\n  operationId: ListTollFreeCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/toll_free_campaigns\n  method: post\n  operationId: CreateTollFreeCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}/usage\n  method: get\n  operationId: RetrieveAccountUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/users\n  method: get\n  operationId: ListUsers\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/users\n  method: post\n  operationId: CreateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}/verifications\n  method: post\n  operationId: CreateVerification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{id}\n  method: delete\n  operationId: ArchiveAccount\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{id}\n  method: get\n  operationId: GetAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{id}\n  method: patch\n  operationId: UpdateAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /attachments/{attachment_id}/file\n  method: get\n  operationId: GetAttachmentFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /audiences/{audience_id}/contacts\n  method: get\n  operationId: ListAudienceContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audiences/{audience_id}/contacts\n  method: post\n  operationId: AddContactToAudience\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blocked_contacts/{id}\n  method: delete\n  operationId: DeleteBlockedContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /campaigns/{id}\n  method: get\n  operationId: GetCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}\n  method: patch\n  operationId: UpdateCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{id}\n  method: get\n  operationId: GetContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{id}\n  method: patch\n  operationId: UpdateContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/{id}\n  method: get\n  operationId: GetMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /phone_numbers/{id}\n  method: delete\n  operationId: ReleasePhoneNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /phone_numbers/{id}\n  method: get\n  operationId: GetPhoneNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /phone_numbers/{id}\n  method: patch\n  operationId: UpdatePhoneNumber\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recordings/{id}\n  method: delete\n  operationId: DeleteRecording\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recordings/{id}\n  method: get\n  operationId: GetRecording\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recordings/{recording_id}/file\n  method: get\n  operationId: GetRecordingFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /toll_free_campaigns/{campaign_id}\n  method: get\n  operationId: GetTollFreeCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /toll_free_campaigns/{campaign_id}\n  method: patch\n  operationId: UpdateTollFreeCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{id}\n  method: delete\n  operationId: DeleteUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /users/{id}\n  method: get\n  operationId: GetUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}\n  method: patch\n  operationId: UpdateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{user_id}/tokens\n  method: post\n  operationId: CreateToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verifications/{id}/checks\n  method: post\n  operationId: CheckVerification\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/surge/agentic-access/surge-agentic-access.yml
summary_line: 49 operations · 26 acting
tags:
- Company
- SMS
- Messaging
- MMS
- Voice
- Telecommunications
- 10DLC
- Phone Verification
- MCP
---
