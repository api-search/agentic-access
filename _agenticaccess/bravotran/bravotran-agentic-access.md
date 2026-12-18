---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 9
api_specs:
- filename: bravotran-authentication-api-openapi.yml
  format: yaml
  label: BravoTran Authentication API
  slug: bravotran-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-authentication-api-openapi.yml
- filename: bravotran-events-api-openapi.yml
  format: yaml
  label: BravoTran Events API
  slug: bravotran-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-events-api-openapi.yml
- filename: bravotran-jobs-api-openapi.yml
  format: yaml
  label: BravoTran Jobs API
  slug: bravotran-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-jobs-api-openapi.yml
- filename: bravotran-orgs-api-openapi.yml
  format: yaml
  label: BravoTran Orgs API
  slug: bravotran-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-orgs-api-openapi.yml
- filename: bravotran-outbound-payables-invoices-api-openapi.yml
  format: yaml
  label: BravoTran Outbound Payables Invoices API
  slug: bravotran-outbound-payables-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-outbound-payables-invoices-api-openapi.yml
- filename: bravotran-payables-invoices-api-openapi.yml
  format: yaml
  label: BravoTran Payables Invoices API
  slug: bravotran-payables-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-payables-invoices-api-openapi.yml
- filename: bravotran-supporting-data-api-openapi.yml
  format: yaml
  label: BravoTran Supporting Data API
  slug: bravotran-supporting-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-supporting-data-api-openapi.yml
consequence_counts:
  physical: 2
  read: 9
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: BravoTran Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /events
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payables-invoices
operation_count: 12
overview: 'BravoTran exposes 12 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 1 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BravoTran
provider_slug: bravotran
slug: bravotran-agentic-access
source_filename: bravotran-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: generated\nsource: openapi/bravotran-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 3\n    connected: 9\n  by_consequence:\n    physical: 2\n    write: 1\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /events\n  method: post\n  operationId: sendEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/token\n  method: post\n  operationId: requestAccessToken\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orgs\n  method: get\n  operationId: listOrgs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{external_id}\n  method: get\n  operationId: getOrg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs\n  method: get\n  operationId: listJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{external_id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payables-invoices\n  method: get\n  operationId: listPayablesInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payables-invoices\n  method: post\n  operationId: postPayablesInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payables-invoices/{external_id}\n  method: get\n  operationId: getPayablesInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /staff\n  method: get\n\
  \  operationId: listStaff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charge-codes\n  method: get\n  operationId: listChargeCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tax-codes\n  method: get\n  operationId: listTaxCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bravotran/agentic-access/bravotran-agentic-access.yml
summary_line: 12 operations · 3 acting
tags:
- Company
- Freight Forwarding
- Logistics
- Accounts Payable
- Accounts Receivable
- Cash Application
- Invoice Automation
- Finance Automation
---
