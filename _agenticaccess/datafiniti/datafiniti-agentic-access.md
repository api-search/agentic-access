---
acting_count: 0
action_class_counts: {}
api_specs:
- filename: datafiniti-properties-api-openapi.yml
  format: yaml
  label: Datafiniti Property Data API
  slug: property-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datafiniti/openapi/datafiniti-properties-api-openapi.yml
- filename: datafiniti-people-api-openapi.yml
  format: yaml
  label: Datafiniti People Data API
  slug: people-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datafiniti/openapi/datafiniti-people-api-openapi.yml
- filename: datafiniti-businesses-api-openapi.yml
  format: yaml
  label: Datafiniti Business Data API
  slug: business-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datafiniti/openapi/datafiniti-businesses-api-openapi.yml
- filename: datafiniti-products-api-openapi.yml
  format: yaml
  label: Datafiniti Product Data API
  slug: product-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datafiniti/openapi/datafiniti-products-api-openapi.yml
- filename: datafiniti-downloads-api-openapi.yml
  format: yaml
  label: Datafiniti Downloads API
  slug: downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datafiniti/openapi/datafiniti-downloads-api-openapi.yml
- filename: datafiniti-views-api-openapi.yml
  format: yaml
  label: Datafiniti Views API
  slug: views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datafiniti/openapi/datafiniti-views-api-openapi.yml
- filename: datafiniti-real-time-data-requests-api-openapi.yml
  format: yaml
  label: Datafiniti Real-time Data Requests API
  slug: real-time-data-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datafiniti/openapi/datafiniti-real-time-data-requests-api-openapi.yml
- filename: datafiniti-authentication-api-openapi.yml
  format: yaml
  label: Datafiniti Authentication API
  slug: datafiniti-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datafiniti/openapi/datafiniti-authentication-api-openapi.yml
- filename: datafiniti-account-api-openapi.yml
  format: yaml
  label: Datafiniti Account API
  slug: account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datafiniti/openapi/datafiniti-account-api-openapi.yml
- filename: datafiniti-status-api-openapi.yml
  format: yaml
  label: Datafiniti Status API
  slug: status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datafiniti/openapi/datafiniti-status-api-openapi.yml
consequence_counts: {}
description: Execution contracts for agents, reviewed against Datafiniti docs (owner corrections 2026-11-20). Token TTL is NOT published by Datafiniti, so none is stated. Escalation values are API Evangelist recommendations, not Datafiniti policy.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: searched
name: Datafiniti Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Datafiniti exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Datafiniti
provider_slug: datafiniti
slug: datafiniti-agentic-access
source_filename: datafiniti-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: searched\nsource: openapi/ + https://docs.datafiniti.co/docs/how-credits-work-api + https://docs.datafiniti.co/mcp-server\ndescription: Execution contracts for agents, reviewed against Datafiniti docs (owner corrections 2026-11-20). Token\n  TTL is NOT published by Datafiniti, so none is stated. Escalation values are API Evangelist recommendations, not\n  Datafiniti policy.\nsummary:\n  operations: 9\n  cost_incurring: 7\noperations:\n- path: /auth\n  method: post\n  operationId: authenticate\n  x-agentic-access:\n    action-class: credential-exchange\n    consequence: credential\n    note: Exchanges email/password for a bearer token; prefer the portal-issued token so agents never hold the password.\n- path: /properties/search\n  method: post\n  operationId: searchProperties\n  x-agentic-access:\n    action-class: connected\n    consequence: billable-read\n    cost: credits charged per record found, up to num_records; zero results cost nothing\n\
  \    dry_run: MCP df_count (free)\n    escalation:\n      recommended-by: API Evangelist\n      human-in-the-loop: conditional\n      triggers:\n      - 'download: true'\n      - high num_records\n- path: /people/search\n  method: post\n  operationId: searchPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: billable-read\n    cost: credits charged per record found, up to num_records; zero results cost nothing\n    dry_run: MCP df_count (free)\n    escalation:\n      recommended-by: API Evangelist\n      human-in-the-loop: conditional\n      triggers:\n      - 'download: true'\n      - high num_records\n- path: /products/search\n  method: post\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: billable-read\n    cost: credits charged per record found, up to num_records; zero results cost nothing\n    dry_run: MCP df_count (free)\n    escalation:\n      recommended-by: API Evangelist\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - 'download: true'\n      - high num_records\n- path: /businesses/search\n  method: post\n  operationId: searchBusinesses\n  x-agentic-access:\n    action-class: connected\n    consequence: billable-read\n    cost: credits charged per record found, up to num_records; zero results cost nothing\n    dry_run: MCP df_count (free)\n    escalation:\n      recommended-by: API Evangelist\n      human-in-the-loop: conditional\n      triggers:\n      - 'download: true'\n      - high num_records\n- path: /{data_type}/search/enrichment\n  method: post\n  operationId: enrichProperties\n  x-agentic-access:\n    action-class: acting\n    consequence: bulk-spend\n    cost: num_records charged on submission\n    escalation:\n      recommended-by: API Evangelist\n      human-in-the-loop: required\n- path: /targeted-updates\n  method: post\n  operationId: createRealTimeUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: billable-write\n- path: /downloads/{id}\n\
  \  method: get\n  operationId: getDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    cost: none\n- path: /downloads/{id}\n  method: delete\n  operationId: cancelDownload\n  x-agentic-access:\n    action-class: acting\n    consequence: destructive\n"
source_yaml_url: https://artifacts.apis.io/datafiniti/agentic-access/datafiniti-agentic-access.yml
summary_line: 9 operations
tags:
- Business Data
- Data Aggregation
- Data as a Service
- Data Enrichment
- MCP
- People Data
- Product Data
- Property Data
- Real Estate
---
