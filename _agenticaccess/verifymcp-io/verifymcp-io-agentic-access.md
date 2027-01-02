---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: verifymcp-io-change-feeds-api-openapi.yml
  format: yaml
  label: VerifyMCP Change feeds API
  slug: verifymcp-io-change-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifymcp-io/openapi/verifymcp-io-change-feeds-api-openapi.yml
- filename: verifymcp-io-search-api-openapi.yml
  format: yaml
  label: VerifyMCP Search API
  slug: verifymcp-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifymcp-io/openapi/verifymcp-io-search-api-openapi.yml
- filename: verifymcp-io-trust-reports-api-openapi.yml
  format: yaml
  label: VerifyMCP Trust reports API
  slug: verifymcp-io-trust-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifymcp-io/openapi/verifymcp-io-trust-reports-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: VerifyMCP Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'VerifyMCP exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VerifyMCP
provider_slug: verifymcp-io
slug: verifymcp-io-agentic-access
source_filename: verifymcp-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/verifymcp-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /servers/{server}/{component}.md\n  method: get\n  operationId: getComponentTrustReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{server}/{component}.json\n  method: get\n  operationId: getComponentTrustReportJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /servers/{server}/{component}/changelog.json\n  method: get\n  operationId: getComponentChangeFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{server}/{component}.xml\n  method: get\n  operationId: getComponentChangeFeedRss\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{server}/{component}/changelog.xml\n  method: get\n  operationId: getComponentChangeFeedRssLegacyPath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /opensearch/suggest.json\n  method: get\n  operationId: getSearchSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/verifymcp-io/agentic-access/verifymcp-io-agentic-access.yml
summary_line: 6 operations
tags:
- Security
- MCP
- Directory
- Trust Score
- Beta
---
