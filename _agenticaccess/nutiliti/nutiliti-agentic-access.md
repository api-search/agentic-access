---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 22
api_specs:
- filename: nutiliti-bills-api-openapi.yml
  format: yaml
  label: Nutiliti Bills API
  slug: nutiliti-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutiliti/openapi/nutiliti-bills-api-openapi.yml
- filename: nutiliti-houses-api-openapi.yml
  format: yaml
  label: Nutiliti Houses API
  slug: nutiliti-houses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutiliti/openapi/nutiliti-houses-api-openapi.yml
- filename: nutiliti-reports-api-openapi.yml
  format: yaml
  label: Nutiliti Reports API
  slug: nutiliti-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutiliti/openapi/nutiliti-reports-api-openapi.yml
- filename: nutiliti-sandbox-api-openapi.yml
  format: yaml
  label: Nutiliti Sandbox API
  slug: nutiliti-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutiliti/openapi/nutiliti-sandbox-api-openapi.yml
- filename: nutiliti-utility-accounts-api-openapi.yml
  format: yaml
  label: Nutiliti Utility Accounts API
  slug: nutiliti-utility-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutiliti/openapi/nutiliti-utility-accounts-api-openapi.yml
- filename: nutiliti-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Nutiliti Webhook Endpoints API
  slug: nutiliti-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutiliti/openapi/nutiliti-webhook-endpoints-api-openapi.yml
- filename: nutiliti-webhook-events-api-openapi.yml
  format: yaml
  label: Nutiliti Webhook Events API
  slug: nutiliti-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutiliti/openapi/nutiliti-webhook-events-api-openapi.yml
consequence_counts:
  read: 22
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nutiliti Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 32
overview: 'Nutiliti exposes 32 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nutiliti
provider_slug: nutiliti
slug: nutiliti-agentic-access
source_filename: nutiliti-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: generated\nsource: openapi/nutiliti-openapi.json, openapi/openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 22\n    acting: 10\n  by_consequence:\n    read: 22\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /tenantBill/{billId}\n  method: get\n  operationId: GetBillDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenantBills/{tenantId}\n  method: get\n  operationId: GetBillPortionsByTenantId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /houses/{houseId}/utilityAccounts\n  method: get\n  operationId: GetHouseUtilityAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /houses\n  method: get\n  operationId: GetHouses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/reconciliation\n  method: get\n  operationId: ReconciliationReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/tenant-billback\n  method: get\n  operationId: TenantBillbackReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sandbox/seedNewEnvironment\n  method: get\n  operationId: SeedNewEnvironment\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /utilityaccounts\n  method: get\n  operationId: GetUtilityAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /utilityaccounts/archived\n  method: get\n  operationId: GetArchivedUtilityAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /utilityaccounts/activateNow\n  method: post\n  operationId: ActivateNow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /utilityaccounts/{utilityAccountId}\n  method: get\n  operationId: GetUtilityAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /endpoints\n  method: get\n  operationId: ListEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /endpoints/add\n  method: post\n  operationId: AddEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /endpoints/remove\n  method: post\n  operationId: RemoveEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    -\
  \ write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fire-webhook/utility-account-updated\n  method: post\n  operationId: FireUtilityAccountUpdated\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fire-webhook/bill-available\n  method: post\n  operationId: FireBillAvailable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tenantBill/{billId}\n  method: get\n  operationId: GetBillDetails\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenantBills/{tenantId}\n  method: get\n  operationId: GetBillPortionsByTenantId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /houses/{houseId}/utilityAccounts\n  method: get\n  operationId: GetHouseUtilityAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /houses\n  method: get\n  operationId: GetHouses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/reconciliation\n  method: get\n  operationId: ReconciliationReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/tenant-billback\n  method: get\n  operationId: TenantBillbackReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sandbox/seedNewEnvironment\n  method: get\n  operationId: SeedNewEnvironment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /utilityaccounts\n  method: get\n  operationId: GetUtilityAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /utilityaccounts/archived\n  method: get\n  operationId: GetArchivedUtilityAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /utilityaccounts/activateNow\n\
  \  method: post\n  operationId: ActivateNow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /utilityaccounts/{utilityAccountId}\n  method: get\n  operationId: GetUtilityAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /endpoints\n  method: get\n  operationId: ListEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /endpoints/add\n  method: post\n  operationId: AddEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /endpoints/remove\n  method: post\n  operationId: RemoveEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fire-webhook/utility-account-updated\n  method: post\n  operationId: FireUtilityAccountUpdated\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fire-webhook/bill-available\n  method: post\n  operationId: FireBillAvailable\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nutiliti/agentic-access/nutiliti-agentic-access.yml
summary_line: 32 operations · 10 acting
tags:
- Company
- Utility Management
- Property Management
- Billing
- Real-Time Data
---
