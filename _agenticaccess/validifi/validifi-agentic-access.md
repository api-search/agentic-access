---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 6
api_specs:
- filename: validifi-connect-api-openapi.yml
  format: yaml
  label: ValidiFI CONNECT API
  slug: validifi-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-connect-api-openapi.yml
- filename: validifi-customer-api-openapi.yml
  format: yaml
  label: ValidiFI Customer API
  slug: validifi-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-customer-api-openapi.yml
- filename: validifi-getting-started-api-openapi.yml
  format: yaml
  label: ValidiFI Getting Started API
  slug: validifi-getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-getting-started-api-openapi.yml
- filename: validifi-insights-api-openapi.yml
  format: yaml
  label: ValidiFI INSIGHTS API
  slug: validifi-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-insights-api-openapi.yml
- filename: validifi-reports-api-openapi.yml
  format: yaml
  label: ValidiFI Reports API
  slug: validifi-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-reports-api-openapi.yml
- filename: validifi-riskservices-api-openapi.yml
  format: yaml
  label: ValidiFI Risk Services API
  slug: validifi-riskservices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-riskservices-api-openapi.yml
- filename: validifi-vconnect-api-openapi.yml
  format: yaml
  label: ValidiFI V Connect API
  slug: validifi-vconnect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-vconnect-api-openapi.yml
consequence_counts:
  read: 6
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ValidiFI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'ValidiFI exposes 15 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ValidiFI
provider_slug: validifi
slug: validifi-agentic-access
source_filename: validifi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/validifi-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 9\n    connected: 6\n  by_consequence:\n    write: 9\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v4/token\n  method: post\n  operationId: Token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/CONNECT/session\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - 'AuthenticationSchemes:'\n    - 'Policy:'\n    - 'Roles:'\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/accounts/{accountToken}\n  method: get\n  operationId: GetAccountsByToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - 'AuthenticationSchemes:'\n    - 'Policy:'\n    - 'Roles:'\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/accounts\n  method: get\n  operationId: GetAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - 'AuthenticationSchemes:'\n    - 'Policy:'\n    - 'Roles:'\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/accounts\n  method: post\n  operationId: AddAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    scope:\n    - 'AuthenticationSchemes:'\n    - 'Policy:'\n    - 'Roles:'\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/accounts\n  method: delete\n  operationId: DeleteAccountV4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - 'AuthenticationSchemes:'\n    - 'Policy:'\n    - 'Roles:'\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/customers\n  method: get\n  operationId: GetCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - 'AuthenticationSchemes:'\n    - 'Policy:'\n    - 'Roles:'\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v4/customers\n  method: post\n  operationId: CreateCustomers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - 'AuthenticationSchemes:'\n    - 'Policy:'\n    - 'Roles:'\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/customers\n  method: delete\n  operationId: DeleteCustomerV4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - 'AuthenticationSchemes:'\n    - 'Policy:'\n    - 'Roles:'\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/riskservices/onboarding/accounts/requestbvpanalytics\n  method: post\n  operationId: RequestBankVerifyPlus\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - 'AuthenticationSchemes:'\n    - 'Policy:'\n    - 'Roles:'\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/riskservices/onboarding/accounts/bvpanalytics/{bvpInquiryId}\n  method: get\n  operationId: GetBVPResultV3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - 'AuthenticationSchemes:'\n    - 'Policy:'\n    - 'Roles:'\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/INSIGHTS\n  method: post\n  operationId: INSIGHTSV4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - 'AuthenticationSchemes:'\n    - 'Policy:'\n    - 'Roles:'\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/INSIGHTS/{productId}/{inquiryId}\n  method: get\n  operationId: GetINSIGHTSResultV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - 'AuthenticationSchemes:'\n    - 'Policy:'\n    - 'Roles:'\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/INSIGHTS/{productId}/{inquiryId}/refresh\n  method: get\n  operationId: RefreshINSIGHTSResultV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - 'AuthenticationSchemes:'\n    - 'Policy:'\n    - 'Roles:'\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/AffordAI\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - 'AuthenticationSchemes:'\n    - 'Policy:'\n    - 'Roles:'\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/validifi/agentic-access/validifi-agentic-access.yml
summary_line: 15 operations · 9 acting
tags:
- Company
- Financial Services
- Fintech
- Bank Account Verification
- Fraud Prevention
- Payments
- Alternative Data
- Risk Management
---
