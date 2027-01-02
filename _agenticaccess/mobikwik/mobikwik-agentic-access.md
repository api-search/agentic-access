---
acting_count: 15
action_class_counts:
  acting: 15
api_specs:
- filename: mobikwik-checkstatus-api-openapi.yml
  format: yaml
  label: Mobikwik Checkstatus API
  slug: mobikwik-checkstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-checkstatus-api-openapi.yml
- filename: mobikwik-createwalletuser-api-openapi.yml
  format: yaml
  label: Mobikwik Createwalletuser API
  slug: mobikwik-createwalletuser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-createwalletuser-api-openapi.yml
- filename: mobikwik-https-api-openapi.yml
  format: yaml
  label: 'Mobikwik Https: API'
  slug: mobikwik-https-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-https-api-openapi.yml
- filename: mobikwik-otpgenerate-api-openapi.yml
  format: yaml
  label: Mobikwik Otpgenerate API
  slug: mobikwik-otpgenerate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-otpgenerate-api-openapi.yml
- filename: mobikwik-querywallet-api-openapi.yml
  format: yaml
  label: Mobikwik Querywallet API
  slug: mobikwik-querywallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-querywallet-api-openapi.yml
- filename: mobikwik-refundcheckstatus-api-openapi.yml
  format: yaml
  label: Mobikwik Refundcheckstatus API
  slug: mobikwik-refundcheckstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-refundcheckstatus-api-openapi.yml
- filename: mobikwik-tokengenerate-api-openapi.yml
  format: yaml
  label: Mobikwik Tokengenerate API
  slug: mobikwik-tokengenerate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-tokengenerate-api-openapi.yml
- filename: mobikwik-tokenregenerate-api-openapi.yml
  format: yaml
  label: Mobikwik Tokenregenerate API
  slug: mobikwik-tokenregenerate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-tokenregenerate-api-openapi.yml
- filename: mobikwik-userbalance-api-openapi.yml
  format: yaml
  label: Mobikwik Userbalance API
  slug: mobikwik-userbalance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-userbalance-api-openapi.yml
- filename: mobikwik-wallet-api-openapi.yml
  format: yaml
  label: Mobikwik Wallet API
  slug: mobikwik-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-wallet-api-openapi.yml
- filename: mobikwik-walletapis-api-openapi.yml
  format: yaml
  label: Mobikwik Walletapis API
  slug: mobikwik-walletapis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-walletapis-api-openapi.yml
consequence_counts:
  physical: 2
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mobikwik Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /refundcheckstatus
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /walletapis/merchant/refund/v3
operation_count: 15
overview: 'Mobikwik exposes 15 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 write and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mobikwik
provider_slug: mobikwik
slug: mobikwik-agentic-access
source_filename: mobikwik-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/mobikwik-walletapi-prod-api-openapi.yml, openapi/mobikwik-walletapi-uat-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 15\n  by_consequence:\n    write: 13\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /checkstatus\n  method: post\n  operationId: check-status-api-copy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /createwalletuser\n  method: post\n  operationId: create-user\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /otpgenerate\n  method: post\n  operationId: otpgenerate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /querywallet\n  method: post\n  operationId: check-existing-user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /refundcheckstatus\n\
  \  method: post\n  operationId: refundcheckstatus\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokengenerate\n  method: post\n  operationId: token-generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokenregenerate\n  method: post\n  operationId: token-regenerate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /userbalance\n  method: post\n  operationId: userbalance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wallet\n  method: post\n  operationId: technical-integration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /walletapis/addmoneytowalletanddebit\n  method: post\n  operationId: add-money-to-wallet-and-debit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /walletapis/merchant/refund/v3\n  method: post\n  operationId: refund-s\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /walletapis/sendotp/v2\n  method: post\n  operationId: sendotpv2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /walletapis/tokenexpire\n  method: post\n  operationId: token-expire-api\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: https://test.mobikwik.com/walletapis/marketplace/checkstatus\n  method: post\n  operationId: marketplace-checkstatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: https://test.mobikwik.com/walletapis/marketplace/debitwallet\n  method: post\n  operationId: marketplace-debit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/mobikwik/agentic-access/mobikwik-agentic-access.yml
summary_line: 15 operations · 15 acting
tags:
- Fintech
- Digital Wallet
- Payments
- India
- Mobile Recharge
---
