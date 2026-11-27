---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 14
api_specs:
- filename: casap-auth-api-openapi.yml
  format: yaml
  label: Casap Auth API
  slug: casap-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casap/openapi/casap-auth-api-openapi.yml
- filename: casap-disputes-api-openapi.yml
  format: yaml
  label: Casap Disputes API
  slug: casap-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casap/openapi/casap-disputes-api-openapi.yml
- filename: casap-accounts-api-openapi.yml
  format: yaml
  label: Casap Accounts API
  slug: casap-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casap/openapi/casap-accounts-api-openapi.yml
- filename: casap-intakes-api-openapi.yml
  format: yaml
  label: Casap Intakes API
  slug: casap-intakes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casap/openapi/casap-intakes-api-openapi.yml
- filename: casap-organizations-api-openapi.yml
  format: yaml
  label: Casap Organizations API
  slug: casap-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casap/openapi/casap-organizations-api-openapi.yml
consequence_counts:
  read: 14
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Casap Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'Casap exposes 19 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Casap
provider_slug: casap
slug: casap-agentic-access
source_filename: casap-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/casap-accounts-api-openapi.yml, openapi/casap-auth-api-openapi.yml, openapi/casap-disputes-api-openapi.yml,\n  openapi/casap-intakes-api-openapi.yml, openapi/casap-organizations-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 14\n    acting: 5\n  by_consequence:\n    read: 14\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/accounts\n  method: get\n  operationId: Disputes_ListAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/authenticate\n  method: get\n  operationId: Auth_Authenticate\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dispute/status/{disputeUuid}\n  method: get\n  operationId: Disputes_GetDisputeStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/disputes\n  method: get\n  operationId: Disputes_GetDisputes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/disputes\n  method: post\n  operationId: Disputes_Create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/disputes/check-abuser\n  method:\
  \ get\n  operationId: Disputes_CheckDisputeAbuser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/disputes/disputable-transactions\n  method: get\n  operationId: Disputes_ListDisputableTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/disputes/eligibility\n  method: get\n  operationId: Disputes_CheckDisputeEligibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/disputes/list\n  method: get\n  operationId: Disputes_ListMemberDisputes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/disputes/questionnaire\n  method: get\n  operationId: Disputes_GetQuestionnaire\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/disputes/reasons\n  method: get\n  operationId: Disputes_GetDisputeReasons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/disputes/transactions\n  method: get\n  operationId: Disputes_GetDisputeTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/disputes/{disputeUuid}/files\n  method: post\n  operationId: Disputes_UploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/disputes/{disputeUuid}/reopen\n  method: post\n  operationId: Disputes_ReopenDispute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions/arn\n  method: get\n  operationId: Disputes_GetArn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intakes\n  method: post\n  operationId: Intakes_CreateIntakeCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationUuid}/config\n\
  \  method: get\n  operationId: Organizations_GetConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationUuid}/questionnaires/{disputeReason}/{transactionType}\n  method: get\n  operationId: Organizations_GetQuestionnaire\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationUuid}/register-aba\n  method: post\n  operationId: Organizations_RegisterABA\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/casap/agentic-access/casap-agentic-access.yml
summary_line: 19 operations · 5 acting
tags:
- Company
- Fintech
- Disputes
- Chargebacks
- Fraud Prevention
- Payments
- Banking
- Dispute Resolution
- AI Agents
---
