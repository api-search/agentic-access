---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: mindwalkai-com-dataset-jsonld-api-openapi.yml
  format: yaml
  label: MindWalk Dataset.jsonld API
  slug: mindwalkai-com-dataset-jsonld-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindwalkai-com/openapi/mindwalkai-com-dataset-jsonld-api-openapi.yml
- filename: mindwalkai-com-facts-json-api-openapi.yml
  format: yaml
  label: MindWalk Facts.json API
  slug: mindwalkai-com-facts-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindwalkai-com/openapi/mindwalkai-com-facts-json-api-openapi.yml
- filename: mindwalkai-com-facts-md-api-openapi.yml
  format: yaml
  label: MindWalk Facts.md API
  slug: mindwalkai-com-facts-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindwalkai-com/openapi/mindwalkai-com-facts-md-api-openapi.yml
- filename: mindwalkai-com-filings-api-openapi.yml
  format: yaml
  label: MindWalk Filings API
  slug: mindwalkai-com-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindwalkai-com/openapi/mindwalkai-com-filings-api-openapi.yml
- filename: mindwalkai-com-filings-json-api-openapi.yml
  format: yaml
  label: MindWalk Filings.json API
  slug: mindwalkai-com-filings-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindwalkai-com/openapi/mindwalkai-com-filings-json-api-openapi.yml
- filename: mindwalkai-com-filings-md-api-openapi.yml
  format: yaml
  label: MindWalk Filings.md API
  slug: mindwalkai-com-filings-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindwalkai-com/openapi/mindwalkai-com-filings-md-api-openapi.yml
- filename: mindwalkai-com-llms-full-txt-api-openapi.yml
  format: yaml
  label: MindWalk Llms Full.txt API
  slug: mindwalkai-com-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindwalkai-com/openapi/mindwalkai-com-llms-full-txt-api-openapi.yml
- filename: mindwalkai-com-llms-txt-api-openapi.yml
  format: yaml
  label: MindWalk Llms.txt API
  slug: mindwalkai-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindwalkai-com/openapi/mindwalkai-com-llms-txt-api-openapi.yml
- filename: mindwalkai-com-metrics-json-api-openapi.yml
  format: yaml
  label: MindWalk Metrics.json API
  slug: mindwalkai-com-metrics-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindwalkai-com/openapi/mindwalkai-com-metrics-json-api-openapi.yml
- filename: mindwalkai-com-organization-jsonld-api-openapi.yml
  format: yaml
  label: MindWalk Organization.jsonld API
  slug: mindwalkai-com-organization-jsonld-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindwalkai-com/openapi/mindwalkai-com-organization-jsonld-api-openapi.yml
- filename: mindwalkai-com-sitemap-xml-api-openapi.yml
  format: yaml
  label: MindWalk Sitemap.xml API
  slug: mindwalkai-com-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindwalkai-com/openapi/mindwalkai-com-sitemap-xml-api-openapi.yml
- filename: mindwalkai-com-well-known-api-openapi.yml
  format: yaml
  label: MindWalk .well Known API
  slug: mindwalkai-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindwalkai-com/openapi/mindwalkai-com-well-known-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MindWalk Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'MindWalk exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MindWalk
provider_slug: mindwalkai-com
slug: mindwalkai-com-agentic-access
source_filename: mindwalkai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/mindwalkai-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /facts.json\n  method: get\n  operationId: getFacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facts.md\n  method: get\n  operationId: getFactsMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /filings.json\n  method: get\n  operationId: listFilings\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /filings.md\n  method: get\n  operationId: listFilingsMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /filings/{accession}/{document}\n  method: get\n  operationId: getFiledDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: getLlmsFullTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /dataset.jsonld\n  method: get\n  operationId: getDatasetMarkup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization.jsonld\n  method: get\n  operationId: getOrganizationMarkup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: getAgentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId: getSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metrics.json\n  method: get\n  operationId: getMetrics\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mindwalkai-com/agentic-access/mindwalkai-com-agentic-access.yml
summary_line: 12 operations
tags:
- Company
- Artificial Intelligence
- Life Sciences
- Drug Discovery
- Biotechnology
- Investor Relations
- SEC Filings
- MCP
- A2A
---
