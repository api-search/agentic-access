---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 7
api_specs:
- filename: investorcontactdb-com-account-api-openapi.yml
  format: yaml
  label: InvestorContactDB Account API
  slug: investorcontactdb-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investorcontactdb-com/openapi/investorcontactdb-com-account-api-openapi.yml
- filename: investorcontactdb-com-contacts-api-openapi.yml
  format: yaml
  label: InvestorContactDB Contacts API
  slug: investorcontactdb-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investorcontactdb-com/openapi/investorcontactdb-com-contacts-api-openapi.yml
- filename: investorcontactdb-com-firms-api-openapi.yml
  format: yaml
  label: InvestorContactDB Firms API
  slug: investorcontactdb-com-firms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investorcontactdb-com/openapi/investorcontactdb-com-firms-api-openapi.yml
- filename: investorcontactdb-com-investment-events-api-openapi.yml
  format: yaml
  label: InvestorContactDB Investment Events API
  slug: investorcontactdb-com-investment-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investorcontactdb-com/openapi/investorcontactdb-com-investment-events-api-openapi.yml
- filename: investorcontactdb-com-metadata-api-openapi.yml
  format: yaml
  label: InvestorContactDB Metadata API
  slug: investorcontactdb-com-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investorcontactdb-com/openapi/investorcontactdb-com-metadata-api-openapi.yml
- filename: investorcontactdb-com-people-api-openapi.yml
  format: yaml
  label: InvestorContactDB People API
  slug: investorcontactdb-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investorcontactdb-com/openapi/investorcontactdb-com-people-api-openapi.yml
consequence_counts:
  read: 7
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: InvestorContactDB Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'InvestorContactDB exposes 8 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: InvestorContactDB
provider_slug: investorcontactdb-com
slug: investorcontactdb-com-agentic-access
source_filename: investorcontactdb-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: generated\nsource: openapi/investorcontactdb-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 7\n    acting: 1\n  by_consequence:\n    read: 7\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /firms\n  method: get\n  operationId: search_firms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people\n  method: get\n  operationId: search_people\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /firms/{firm_id}\n  method: get\n  operationId:\
  \ get_firm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{person_id}\n  method: get\n  operationId: get_person\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /investment-events\n  method: get\n  operationId: list_investment_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/reveal\n  method: post\n  operationId: reveal_contacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /metadata/taxonomy\n  method: get\n  operationId:\
  \ list_taxonomy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: account_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/investorcontactdb-com/agentic-access/investorcontactdb-com-agentic-access.yml
summary_line: 8 operations · 1 acting
tags:
- Company
- Finance
- Investment
- Directory
- Data
---
