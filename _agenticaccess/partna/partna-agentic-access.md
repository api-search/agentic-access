---
acting_count: 42
action_class_counts:
  acting: 42
  connected: 30
api_specs:
- filename: partna-account-api-openapi.yml
  format: yaml
  label: Partna Account API
  slug: partna-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-account-api-openapi.yml
- filename: partna-admin-api-openapi.yml
  format: yaml
  label: Partna Admin API
  slug: partna-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-admin-api-openapi.yml
- filename: partna-bank-api-openapi.yml
  format: yaml
  label: Partna Bank API
  slug: partna-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-bank-api-openapi.yml
- filename: partna-discount-api-openapi.yml
  format: yaml
  label: Partna Discount API
  slug: partna-discount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-discount-api-openapi.yml
- filename: partna-kyc-api-openapi.yml
  format: yaml
  label: Partna KYC API
  slug: partna-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-kyc-api-openapi.yml
- filename: partna-mfa-api-openapi.yml
  format: yaml
  label: Partna MFA API
  slug: partna-mfa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-mfa-api-openapi.yml
- filename: partna-mock-api-openapi.yml
  format: yaml
  label: Partna Mock API
  slug: partna-mock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-mock-api-openapi.yml
- filename: partna-pricing-api-openapi.yml
  format: yaml
  label: Partna Pricing API
  slug: partna-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-pricing-api-openapi.yml
- filename: partna-ramp-api-openapi.yml
  format: yaml
  label: Partna Ramp API
  slug: partna-ramp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-ramp-api-openapi.yml
- filename: partna-rate-api-openapi.yml
  format: yaml
  label: Partna Rate API
  slug: partna-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-rate-api-openapi.yml
- filename: partna-state-api-openapi.yml
  format: yaml
  label: Partna State API
  slug: partna-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-state-api-openapi.yml
- filename: partna-supported-api-openapi.yml
  format: yaml
  label: Partna Supported API
  slug: partna-supported-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-supported-api-openapi.yml
- filename: partna-transfer-api-openapi.yml
  format: yaml
  label: Partna Transfer API
  slug: partna-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-transfer-api-openapi.yml
- filename: partna-user-api-openapi.yml
  format: yaml
  label: Partna User API
  slug: partna-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-user-api-openapi.yml
- filename: partna-users-api-openapi.yml
  format: yaml
  label: Partna Users API
  slug: partna-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partna/openapi/partna-users-api-openapi.yml
consequence_counts:
  physical: 7
  read: 30
  safety-critical: 1
  write: 34
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Partna Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /mfa/disable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /convert
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mock/deposit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mock/deposit-fiat
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transfer/initiate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transfer/withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /user/settings
operation_count: 72
overview: 'Partna exposes 72 API operations that an AI agent could call, of which 42 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 34 write, 7 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Partna
provider_slug: partna
slug: partna-agentic-access
source_filename: partna-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/partna-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 72\n  by_action_class:\n    connected: 30\n    acting: 42\n  by_consequence:\n    read: 30\n    write: 34\n    physical: 7\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /account\n  method: get\n  operationId: get-account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: post\n  operationId: post-account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account\n  method: put\n  operationId: put-account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/account-details\n  method: get\n  operationId: get-account-account-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/complete-registration\n  method: post\n  operationId: post-account-complete-registration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/email\n  method: put\n  operationId: put-account-email\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/myprofile\n  method: get\n  operationId: get-account-myprofile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/permissions\n  method: get\n  operationId: get-account-permissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/profile\n  method: get\n  operationId: get-account-profile\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/register\n  method: post\n  operationId: post-account-register\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/search\n  method: get\n  operationId: get-account-search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /banks\n  method: get\n  operationId: get-banks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /convert\n  method: post\n  operationId: post-convert\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /convert/preorder\n  method: post\n  operationId: post-convert-preorder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /discount\n  method: get\n  operationId: get-discount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kyc\n  method: post\n  operationId: post-kyc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kyc/address\n  method: put\n  operationId: put-kyc-address\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kyc/complete-kyc\n  method: post\n  operationId: post-kyc-complete-kyc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kyc/complete-kyc-address\n  method: post\n  operationId: post-kyc-complete-kyc-address\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kyc/confirm-otp\n  method: put\n  operationId: put-kyc-confirm-otp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kyc/confirm-phone\n  method: put\n  operationId: put-kyc-confirm-phone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kyc/handle-otp\n  method:\
  \ put\n  operationId: put-kyc-handle-otp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kyc/resolve-account\n  method: post\n  operationId: post-kyc-resolve-account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kyc/supported-methods\n  method: get\n  operationId: get-kyc-supported-methods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kyc/verification-method\n  method: put\n  operationId: put-kyc-verification-method\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mfa\n  method: get\n  operationId: get-mfa\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mfa\n  method: post\n  operationId: post-mfa\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mfa\n  method: put\n  operationId: put-mfa\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mfa/disable\n  method: put\n  operationId: put-mfa-disable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /mock/deposit\n  method: post\n  operationId: post-mock-deposit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mock/deposit-fiat\n  method: post\n  operationId: post-mock-deposit-fiat\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /phone\n  method: get\n  operationId: get-phone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /phone\n  method: post\n  operationId: post-phone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /phone/confirm\n  method: put\n  operationId: put-phone-confirm\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /phone/verify\n  method: put\n  operationId: put-phone-verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pricing/pending\n  method: get\n  operationId: get-pricing-pending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing/trigger\n  method: get\n  operationId: get-pricing-trigger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /ramp\n  method: get\n  operationId: get-ramp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ramp\n  method: post\n  operationId: post-ramp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ramp/breakdown\n  method: post\n  operationId: post-ramp-breakdown\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ramp/complete\n  method: post\n  operationId: post-ramp-complete\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rate\n  method: get\n  operationId: get-rate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rate/verify-rate-key\n  method: get\n  operationId: get-rate-verify-rate-key\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /states\n  method: get\n  operationId: get-states\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /states/lgas\n  method: get\n  operationId: get-states-lgas\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /supported/assets\n  method: get\n  operationId: get-supported-assets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transfer\n  method: get\n  operationId: get-transfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transfer\n  method: post\n  operationId: post-transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transfer/details\n  method: get\n  operationId: get-transfer-details\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transfer/initiate\n  method: post\n  operationId: post-transfer-initiate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transfer/withdraw\n  method: post\n  operationId: post-transfer-withdraw\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user\n  method:\
  \ put\n  operationId: put-user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/activate\n  method: post\n  operationId: post-user-activate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/admin\n  method: delete\n  operationId: delete-user-admin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /user/admin\n  method: get\n  operationId: get-user-admin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/admin\n  method: post\n  operationId: post-user-admin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/apikey\n  method: delete\n  operationId: delete-user-apikey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/apikey\n  method: post\n  operationId: post-user-apikey\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/apikey-scope\n  method: get\n  operationId: get-user-apikey-scope\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/apikeys\n  method: get\n  operationId: get-user-apikeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/balances\n  method: get\n  operationId: get-user-balances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/invalidate-apikey\n  method: post\n  operationId: post-user-invalidate-apikey\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/ip-whitelist\n  method: delete\n  operationId: delete-user-ip-whitelist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/ip-whitelist\n  method: get\n  operationId: get-user-ip-whitelist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/ip-whitelist\n  method: post\n  operationId: post-user-ip-whitelist\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/kyc-exempt\n  method: get\n  operationId: get-user-kyc-exempt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/profile\n  method: get\n  operationId: get-user-profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/settings\n  method: get\n  operationId: get-user-settings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/settings\n  method: put\n  operationId: put-user-settings\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/webhook\n  method: delete\n  operationId: delete-user-webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/webhook\n  method: get\n  operationId: get-user-webhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/webhook\n  method: post\n  operationId: post-user-webhook\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/partna/agentic-access/partna-agentic-access.yml
summary_line: 72 operations · 42 acting · 1 human-in-the-loop
tags:
- Company
- Payments
- Stablecoins
- Cryptocurrency
- On-Ramp
- Off-Ramp
- Cross-Border Payments
- Africa
- KYC
- Fintech
---
