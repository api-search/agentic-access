---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 18
api_specs:
- filename: veremark-candidate-api-openapi.yml
  format: yaml
  label: Veremark Candidate API
  slug: veremark-candidate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-candidate-api-openapi.yml
- filename: veremark-check-api-openapi.yml
  format: yaml
  label: Veremark Check API
  slug: veremark-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-check-api-openapi.yml
- filename: veremark-company-api-openapi.yml
  format: yaml
  label: Veremark Company API
  slug: veremark-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-company-api-openapi.yml
- filename: veremark-companysetting-api-openapi.yml
  format: yaml
  label: Veremark Companysetting API
  slug: veremark-companysetting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-companysetting-api-openapi.yml
- filename: veremark-criteria-api-openapi.yml
  format: yaml
  label: Veremark Criteria API
  slug: veremark-criteria-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-criteria-api-openapi.yml
- filename: veremark-docs-api-openapi.yml
  format: yaml
  label: Veremark Docs API
  slug: veremark-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-docs-api-openapi.yml
- filename: veremark-document-api-openapi.yml
  format: yaml
  label: Veremark Document API
  slug: veremark-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-document-api-openapi.yml
- filename: veremark-request-api-openapi.yml
  format: yaml
  label: Veremark Request API
  slug: veremark-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-request-api-openapi.yml
- filename: veremark-restricted-api-openapi.yml
  format: yaml
  label: Veremark Restricted API
  slug: veremark-restricted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-restricted-api-openapi.yml
- filename: veremark-user-api-openapi.yml
  format: yaml
  label: Veremark User API
  slug: veremark-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-user-api-openapi.yml
- filename: veremark-webhooks-api-openapi.yml
  format: yaml
  label: Veremark Webhooks API
  slug: veremark-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-webhooks-api-openapi.yml
consequence_counts:
  read: 18
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Veremark Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 37
overview: 'Veremark exposes 37 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 19 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Veremark
provider_slug: veremark
slug: veremark-agentic-access
source_filename: veremark-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/veremark-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 18\n    acting: 19\n  by_consequence:\n    read: 18\n    write: 19\n  human_in_the_loop_required: 0\noperations:\n- path: /request/\n  method: get\n  operationId: listRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /request/\n  method: post\n  operationId: createRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /request/{guid}\n  method: get\n  operationId: retrieveRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /request/{guid}\n  method: delete\n  operationId: destroyRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /request/{guid}/report/full\n  method: get\n  operationId: retrieveFullReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /request/{guid}/report/check/{check_name}\n  method: get\n  operationId: retrieveCheckReport\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docs/\n  method: get\n  operationId: listdocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /restricted/docs/\n  method: get\n  operationId: listdocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/\n  method: get\n  operationId: listUserExternals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/\n  method: post\n  operationId: createUserExternal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/{guid}/\n  method: get\n  operationId: retrieveUserExternal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/{guid}/\n  method: delete\n  operationId: destroyUserExternal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companysetting/\n  method: get\n  operationId: listCompanySettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companysetting/\n  method: post\n  operationId: createCompanySetting\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companysetting/{guid}/\n  method: get\n  operationId: retrieveCompanySetting\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companysetting/{guid}/\n  method: put\n  operationId: updateCompanySetting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companysetting/{guid}/\n  method: delete\n  operationId: destroyCompanySetting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /criteria/\n  method: get\n  operationId: listCriteria\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /criteria/\n  method: post\n  operationId: createCriteria\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /criteria/{guid}/\n  method: get\n  operationId: retrieveCriteria\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /criteria/{guid}/\n  method:\
  \ delete\n  operationId: destroyCriteria\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /candidate/{guid}\n  method: get\n  operationId: retrieveCandidateExternal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /candidate/{guid}\n  method: delete\n  operationId: destroyCandidateExternal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /candidate/\n  method: get\n  operationId: listCandidateExternals\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /candidate/\n  method: delete\n  operationId: destroyCandidateExternal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /check/\n  method: get\n  operationId: listCheckExternals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /document/{guid}\n  method: get\n  operationId: retrieveDocumentDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/children/\n  method: get\n  operationId: listChildAccounts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/dbsrole\n  method: get\n  operationId: listDBSRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /request/{guid}/extend\n  method: post\n  operationId: reactivateRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /request/{guid}/links/\n  method: post\n  operationId: createRequestLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /document/\n  method: post\n  operationId: createDocumentUploadExternal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /company/\n  method: post\n  operationId: createAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /company/token/rotate\n  method: post\n  operationId: rotateToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /request/{guid}/check/right_to_work_check\n  method: patch\n  operationId: partialUpdateRightToWorkCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /request/{guid}/check/{check_name}/status\n  method: patch\n  operationId: partialUpdateReferenceRequestStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /restricted/request/{guid}/check/{check_name}/force_status\n  method: patch\n\
  \  operationId: partialUpdateReferenceRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/veremark/agentic-access/veremark-agentic-access.yml
summary_line: 37 operations · 19 acting
tags:
- Company
- Background Checks
- Pre-Employment Screening
- Human Resources
- Hiring
- Identity Verification
- Compliance
---
