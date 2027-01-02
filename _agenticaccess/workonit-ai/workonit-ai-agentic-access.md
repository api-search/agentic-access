---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 6
api_specs:
- filename: workonit-ai-approvals-api-openapi.yml
  format: yaml
  label: workonit Approvals API
  slug: workonit-ai-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-approvals-api-openapi.yml
- filename: workonit-ai-companies-api-openapi.yml
  format: yaml
  label: workonit Companies API
  slug: workonit-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-companies-api-openapi.yml
- filename: workonit-ai-connection-api-openapi.yml
  format: yaml
  label: workonit Connection API
  slug: workonit-ai-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-connection-api-openapi.yml
- filename: workonit-ai-customers-api-openapi.yml
  format: yaml
  label: workonit Customers API
  slug: workonit-ai-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-customers-api-openapi.yml
- filename: workonit-ai-issues-api-openapi.yml
  format: yaml
  label: workonit Issues API
  slug: workonit-ai-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-issues-api-openapi.yml
- filename: workonit-ai-links-api-openapi.yml
  format: yaml
  label: workonit Links API
  slug: workonit-ai-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-links-api-openapi.yml
- filename: workonit-ai-payments-api-openapi.yml
  format: yaml
  label: workonit Payments API
  slug: workonit-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-payments-api-openapi.yml
- filename: workonit-ai-presenter-api-openapi.yml
  format: yaml
  label: workonit Presenter API
  slug: workonit-ai-presenter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-presenter-api-openapi.yml
- filename: workonit-ai-recruiting-api-openapi.yml
  format: yaml
  label: workonit Recruiting API
  slug: workonit-ai-recruiting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-recruiting-api-openapi.yml
- filename: workonit-ai-requests-api-openapi.yml
  format: yaml
  label: workonit Requests API
  slug: workonit-ai-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-requests-api-openapi.yml
- filename: workonit-ai-social-api-openapi.yml
  format: yaml
  label: workonit Social API
  slug: workonit-ai-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-social-api-openapi.yml
- filename: workonit-ai-state-api-openapi.yml
  format: yaml
  label: workonit State API
  slug: workonit-ai-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-state-api-openapi.yml
- filename: workonit-ai-subscriptions-api-openapi.yml
  format: yaml
  label: workonit Subscriptions API
  slug: workonit-ai-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-subscriptions-api-openapi.yml
consequence_counts:
  physical: 2
  read: 6
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: workonit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/subscriptions/{id}/charge
operation_count: 28
overview: 'workonit exposes 28 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 20 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: workonit
provider_slug: workonit-ai
slug: workonit-ai-agentic-access
source_filename: workonit-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/workonit-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 6\n    acting: 22\n  by_consequence:\n    read: 6\n    physical: 2\n    write: 20\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/connection\n  method: get\n  operationId: getConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments\n  method: post\n  operationId: createPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - payments\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payments/{id}\n  method: get\n  operationId: getPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions\n  method: post\n  operationId: createSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - payments\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscriptions/{id}/charge\n  method: post\n  operationId: chargeSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    scope:\n    - payments\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscriptions/{id}/cancel\n  method: post\n  operationId: cancelSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - payments\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/issues\n  method: post\n  operationId: createIssue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - issues\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/issues\n  method: get\n  operationId: listIssues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - issues\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/issues/{ticket_id}/status\n  method: post\n  operationId: markIssue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - issues\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customers\n  method: post\n  operationId: saveCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - customers\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/customers/labels\n  method: post\n  operationId: saveCustomerLabels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - customers\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customers/{id}\n  method: patch\n  operationId: updateCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - customers\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/approvals\n  method: post\n  operationId: requestApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - approvals\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/approvals/{approval_id}/result\n  method: post\n  operationId: reportApprovalResult\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - approvals\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recruiting/jobs\n  method: post\n  operationId: saveJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - recruiting\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recruiting/source-groups\n  method: post\n  operationId:\
  \ setSourceGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - recruiting\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/state\n  method: get\n  operationId: getState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - state\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/state\n  method: post\n  operationId: writeState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - state\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/presenter/picture\n  method: post\n  operationId: createPresenterPicture\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - presenter\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social/import\n  method: post\n  operationId: importSocialPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - social.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social/media\n  method: post\n  operationId: createSocialMediaUploadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - media\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/links/clicks\n  method: post\n  operationId: recordLinkClick\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - links\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customers/{organization_id}/requests\n  method: get\n  operationId: listCustomerRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - issues\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/requests/{ticket_id}/reply\n  method: post\n  operationId: replyToRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - issues\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/file\n  method: get\n  operationId: getCompanyFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - issues\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/log\n  method: post\n  operationId: addCompanyLog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - issues\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/files/upload-url\n  method: post\n  operationId: createCompanyUploadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - issues\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/files\n  method: post\n  operationId: addCompanyFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - issues\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/workonit-ai/agentic-access/workonit-ai-agentic-access.yml
summary_line: 28 operations · 22 acting
tags:
- Company
- AI Agents
- AI Workers
- Business Operations
- Human Resources
- Payroll
- CRM
- Payments
- MCP
- Israel
---
