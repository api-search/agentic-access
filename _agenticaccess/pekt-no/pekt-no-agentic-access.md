---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: pekt-no-check-domain-api-openapi.yml
  format: yaml
  label: Datamynt AS Check Domain API
  slug: pekt-no-check-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-check-domain-api-openapi.yml
- filename: pekt-no-check-pointing-api-openapi.yml
  format: yaml
  label: Datamynt AS Check Pointing API
  slug: pekt-no-check-pointing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-check-pointing-api-openapi.yml
- filename: pekt-no-dns-records-api-openapi.yml
  format: yaml
  label: Datamynt AS Dns Records API
  slug: pekt-no-dns-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-dns-records-api-openapi.yml
- filename: pekt-no-identity-api-openapi.yml
  format: yaml
  label: Datamynt AS Identity API
  slug: pekt-no-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-identity-api-openapi.yml
- filename: pekt-no-list-extensions-api-openapi.yml
  format: yaml
  label: Datamynt AS List Extensions API
  slug: pekt-no-list-extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-list-extensions-api-openapi.yml
- filename: pekt-no-list-services-api-openapi.yml
  format: yaml
  label: Datamynt AS List Services API
  slug: pekt-no-list-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-list-services-api-openapi.yml
- filename: pekt-no-requirements-api-openapi.yml
  format: yaml
  label: Datamynt AS Requirements API
  slug: pekt-no-requirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-requirements-api-openapi.yml
- filename: pekt-no-resolve-identity-api-openapi.yml
  format: yaml
  label: Datamynt AS Resolve Identity API
  slug: pekt-no-resolve-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-resolve-identity-api-openapi.yml
- filename: pekt-no-suggest-domains-api-openapi.yml
  format: yaml
  label: Datamynt AS Suggest Domains API
  slug: pekt-no-suggest-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-suggest-domains-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Datamynt AS Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Datamynt AS exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Datamynt AS
provider_slug: pekt-no
slug: pekt-no-agentic-access
source_filename: pekt-no-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/pekt-no-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/check_domain\n  method: get\n  operationId: check_domain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/suggest_domains\n  method: get\n  operationId: suggest_domains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/requirements\n  method: get\n  operationId:\
  \ requirements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/list_extensions\n  method: get\n  operationId: list_extensions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/list_services\n  method: get\n  operationId: list_services\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dns_records\n  method: get\n  operationId: dns_records\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/check_pointing\n  method: get\n  operationId: check_pointing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resolve_identity\n  method: get\n  operationId: resolve_identity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/identity\n  method: get\n  operationId: identity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pekt-no/agentic-access/pekt-no-agentic-access.yml
summary_line: 9 operations
tags:
- Domain Registration
- DNS Management
- Norwegian Business
- Software-as-a-Service
- Technology
---
