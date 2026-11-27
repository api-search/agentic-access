---
acting_count: 0
action_class_counts:
  connected: 3
api_specs:
- filename: nist-cves-api-openapi.yml
  format: yaml
  label: National Institute of Standards and Technology (NIST) Cves API
  slug: nist-cves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nist/openapi/nist-cves-api-openapi.yml
- filename: nist-cpe-api-openapi.yml
  format: yaml
  label: National Institute of Standards and Technology (NIST) CPE API
  slug: nist-cpe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nist/openapi/nist-cpe-api-openapi.yml
- filename: nist-cve-history-api-openapi.yml
  format: yaml
  label: National Institute of Standards and Technology (NIST) CVE History API
  slug: nist-cve-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nist/openapi/nist-cve-history-api-openapi.yml
consequence_counts:
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: National Institute of Standards and Technology (NIST) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'National Institute of Standards and Technology (NIST) exposes 3 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: National Institute of Standards and Technology (NIST)
provider_slug: nist
slug: nist-agentic-access
source_filename: nist-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/nist-cpe-api-openapi.yml, openapi/nist-cve-history-api-openapi.yml, openapi/nist-cves-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 3\n  by_consequence:\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /rest/json/cpes/2.0\n  method: get\n  operationId: getCpes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cvehistory/2.0\n  method: get\n  operationId: getCveHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /cves/2.0\n  method: get\n  operationId: getCves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nist/agentic-access/nist-agentic-access.yml
summary_line: 3 operations
tags:
- Cybersecurity
- Government
- Measurements
- Research
- Scientific Data
- Standards
---
