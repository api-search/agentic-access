---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 21
api_specs:
- filename: timelodge-com-approvals-api-openapi.yml
  format: yaml
  label: TimeLodge Approvals API
  slug: timelodge-com-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-approvals-api-openapi.yml
- filename: timelodge-com-clients-api-openapi.yml
  format: yaml
  label: TimeLodge Clients API
  slug: timelodge-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-clients-api-openapi.yml
- filename: timelodge-com-estimates-api-openapi.yml
  format: yaml
  label: TimeLodge Estimates API
  slug: timelodge-com-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-estimates-api-openapi.yml
- filename: timelodge-com-expenses-api-openapi.yml
  format: yaml
  label: TimeLodge Expenses API
  slug: timelodge-com-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-expenses-api-openapi.yml
- filename: timelodge-com-getting-started-api-openapi.yml
  format: yaml
  label: TimeLodge Getting started API
  slug: timelodge-com-getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-getting-started-api-openapi.yml
- filename: timelodge-com-invoices-api-openapi.yml
  format: yaml
  label: TimeLodge Invoices API
  slug: timelodge-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-invoices-api-openapi.yml
- filename: timelodge-com-payments-api-openapi.yml
  format: yaml
  label: TimeLodge Payments API
  slug: timelodge-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-payments-api-openapi.yml
- filename: timelodge-com-people-api-openapi.yml
  format: yaml
  label: TimeLodge People API
  slug: timelodge-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-people-api-openapi.yml
- filename: timelodge-com-projects-api-openapi.yml
  format: yaml
  label: TimeLodge Projects API
  slug: timelodge-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-projects-api-openapi.yml
- filename: timelodge-com-tasks-api-openapi.yml
  format: yaml
  label: TimeLodge Tasks API
  slug: timelodge-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-tasks-api-openapi.yml
- filename: timelodge-com-time-entries-api-openapi.yml
  format: yaml
  label: TimeLodge Time Entries API
  slug: timelodge-com-time-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-time-entries-api-openapi.yml
consequence_counts:
  read: 21
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TimeLodge Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'TimeLodge exposes 29 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TimeLodge
provider_slug: timelodge-com
slug: timelodge-com-agentic-access
source_filename: timelodge-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/timelodge-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 21\n    acting: 8\n  by_consequence:\n    read: 21\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /ping\n  method: get\n  operationId: ping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients\n  method: get\n  operationId: listClients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients\n  method: post\n  operationId: createClient\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{id}\n  method: get\n  operationId: getClient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{id}\n  method: patch\n  operationId: updateClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{id}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{id}\n  method: patch\n  operationId: updateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks\n  method: get\n  operationId: listTasks\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks\n  method: post\n  operationId: createTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{id}\n  method: patch\n  operationId: updateTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /people\n  method: get\n  operationId: listPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{id}\n  method: get\n  operationId: getPerson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /time-entries\n  method: get\n  operationId: listTimeEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /time-entries\n  method: post\n  operationId: createTimeEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /time-entries/{id}\n  method: get\n  operationId: getTimeEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /expenses\n  method: get\n  operationId: listExpenses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /expenses\n  method: post\n  operationId: createExpense\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /expenses/{id}\n  method: get\n  operationId: getExpense\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /approvals\n\
  \  method: get\n  operationId: listApprovals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /approvals/{id}\n  method: get\n  operationId: getApproval\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /estimates\n  method: get\n  operationId: listEstimates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /estimates/{id}\n  method: get\n  operationId: getEstimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /invoices/{id}\n  method: get\n  operationId: getInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments\n  method: get\n  operationId: listPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/{id}\n  method: get\n  operationId: getPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/timelodge-com/agentic-access/timelodge-com-agentic-access.yml
summary_line: 29 operations · 8 acting
tags:
- Time Tracking
- Invoicing
- Payments
- Freelancers
- Small Business
---
