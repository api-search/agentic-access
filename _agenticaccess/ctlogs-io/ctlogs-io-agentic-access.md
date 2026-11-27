---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: ctlogs-io-certs-api-openapi.yml
  format: yaml
  label: CTlogs.io Certs API
  slug: ctlogs-io-certs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctlogs-io/openapi/ctlogs-io-certs-api-openapi.yml
- filename: ctlogs-io-me-api-openapi.yml
  format: yaml
  label: CTlogs.io Me API
  slug: ctlogs-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctlogs-io/openapi/ctlogs-io-me-api-openapi.yml
- filename: ctlogs-io-search-api-openapi.yml
  format: yaml
  label: CTlogs.io Search API
  slug: ctlogs-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctlogs-io/openapi/ctlogs-io-search-api-openapi.yml
- filename: ctlogs-io-stats-api-openapi.yml
  format: yaml
  label: CTlogs.io Stats API
  slug: ctlogs-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctlogs-io/openapi/ctlogs-io-stats-api-openapi.yml
- filename: ctlogs-io-subdomains-api-openapi.yml
  format: yaml
  label: CTlogs.io Subdomains API
  slug: ctlogs-io-subdomains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctlogs-io/openapi/ctlogs-io-subdomains-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CTlogs.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'CTlogs.io exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CTlogs.io
provider_slug: ctlogs-io
slug: ctlogs-io-agentic-access
source_filename: ctlogs-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/ctlogs-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/certs\n  method: get\n  operationId: listCertificates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subdomains\n  method: get\n  operationId: listSubdomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: searchHostnames\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ctlogs-io/agentic-access/ctlogs-io-agentic-access.yml
summary_line: 5 operations
tags:
- Company
- Certificate Transparency
- TLS Certificates
- SSL
- Security
- PKI
- Domains
- MCP
---
