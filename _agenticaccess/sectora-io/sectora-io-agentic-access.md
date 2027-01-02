---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 5
api_specs:
- filename: sectora-io-sca-api-openapi.yml
  format: yaml
  label: Sectora SCA API
  slug: sectora-io-sca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sectora-io/openapi/sectora-io-sca-api-openapi.yml
- filename: sectora-io-scans-api-openapi.yml
  format: yaml
  label: Sectora Scans API
  slug: sectora-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sectora-io/openapi/sectora-io-scans-api-openapi.yml
- filename: sectora-io-secrets-api-openapi.yml
  format: yaml
  label: Sectora Secrets API
  slug: sectora-io-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sectora-io/openapi/sectora-io-secrets-api-openapi.yml
- filename: sectora-io-vulnerabilities-api-openapi.yml
  format: yaml
  label: Sectora Vulnerabilities API
  slug: sectora-io-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sectora-io/openapi/sectora-io-vulnerabilities-api-openapi.yml
consequence_counts:
  read: 5
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Sectora Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Sectora exposes 8 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sectora
provider_slug: sectora-io
slug: sectora-io-agentic-access
source_filename: sectora-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/sectora-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 5\n    acting: 3\n  by_consequence:\n    read: 5\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /scans\n  method: get\n  operationId: listScans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scans\n  method: post\n  operationId: createScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /scans/{scanId}\n  method: get\n  operationId: getScan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scans/{scanId}/vulnerabilities\n  method: get\n  operationId: listScanVulnerabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vulnerabilities\n  method: get\n  operationId: listVulnerabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vulnerabilities/{vulnId}\n  method: get\n  operationId: getVulnerability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sca/scan\n  method: post\n\
  \  operationId: createSCAScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /secrets/scan\n  method: post\n  operationId: createSecretsScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sectora-io/agentic-access/sectora-io-agentic-access.yml
summary_line: 8 operations · 3 acting
tags:
- Application Security
- SAST
- DAST
- WAF
- Browser Shield
- Supply Chain Security
- API Security
- Threat Intelligence
---
