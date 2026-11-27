---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: nerdio-health-api-openapi.yml
  format: yaml
  label: Nerdio Health API
  slug: nerdio-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdio/openapi/nerdio-health-api-openapi.yml
- filename: nerdio-install-api-openapi.yml
  format: yaml
  label: Nerdio Install API
  slug: nerdio-install-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdio/openapi/nerdio-install-api-openapi.yml
- filename: nerdio-invoices-api-openapi.yml
  format: yaml
  label: Nerdio Invoices API
  slug: nerdio-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdio/openapi/nerdio-invoices-api-openapi.yml
- filename: nerdio-usage-api-openapi.yml
  format: yaml
  label: Nerdio Usage API
  slug: nerdio-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdio/openapi/nerdio-usage-api-openapi.yml
consequence_counts:
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nerdio Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Nerdio exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nerdio
provider_slug: nerdio
slug: nerdio-agentic-access
source_filename: nerdio-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/nerdio-health-api-openapi.yml, openapi/nerdio-install-api-openapi.yml, openapi/nerdio-invoices-api-openapi.yml,\n  openapi/nerdio-usage-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 5\n    acting: 4\n  by_consequence:\n    read: 5\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api-v{version}/checkhealth\n  method: get\n  operationId: getApiV{version}Checkhealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-v{version}/installs\n  method: get\n  operationId: getApiV{version}Installs\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-v{version}/register\n  method: post\n  operationId: postApiV{version}Register\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-v{version}/suspend\n  method: put\n  operationId: putApiV{version}Suspend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-v{version}/reactivate\n  method: put\n  operationId: putApiV{version}Reactivate\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-v{version}/cancel\n  method: delete\n  operationId: deleteApiV{version}Cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-v{version}/invoices\n  method: get\n  operationId: getApiV{version}Invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-v{version}/invoices/grouped\n  method: get\n  operationId: getApiV{version}InvoicesGrouped\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-v{version}/usage\n  method: get\n  operationId: getApiV{version}Usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nerdio/agentic-access/nerdio-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Company
- Azure Virtual Desktop
- Windows 365
- Virtual Desktop Infrastructure
- Cloud Desktop Management
- Microsoft Intune
- Managed Service Providers
- Cloud Cost Optimization
- Endpoint Management
- IT Automation
---
