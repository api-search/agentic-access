---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: signalbeam-dev-audit-api-openapi.yml
  format: yaml
  label: SignalBeam Audit API
  slug: signalbeam-dev-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalbeam-dev/openapi/signalbeam-dev-audit-api-openapi.yml
- filename: signalbeam-dev-company-api-openapi.yml
  format: yaml
  label: SignalBeam Company API
  slug: signalbeam-dev-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalbeam-dev/openapi/signalbeam-dev-company-api-openapi.yml
- filename: signalbeam-dev-company-profile-api-openapi.yml
  format: yaml
  label: SignalBeam Company Profile API
  slug: signalbeam-dev-company-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalbeam-dev/openapi/signalbeam-dev-company-profile-api-openapi.yml
- filename: signalbeam-dev-coverage-api-openapi.yml
  format: yaml
  label: SignalBeam Coverage API
  slug: signalbeam-dev-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalbeam-dev/openapi/signalbeam-dev-coverage-api-openapi.yml
- filename: signalbeam-dev-health-api-openapi.yml
  format: yaml
  label: SignalBeam Health API
  slug: signalbeam-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalbeam-dev/openapi/signalbeam-dev-health-api-openapi.yml
- filename: signalbeam-dev-jobs-api-openapi.yml
  format: yaml
  label: SignalBeam Jobs API
  slug: signalbeam-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalbeam-dev/openapi/signalbeam-dev-jobs-api-openapi.yml
- filename: signalbeam-dev-recruitment-leads-api-openapi.yml
  format: yaml
  label: SignalBeam Recruitment Leads API
  slug: signalbeam-dev-recruitment-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalbeam-dev/openapi/signalbeam-dev-recruitment-leads-api-openapi.yml
- filename: signalbeam-dev-signals-api-openapi.yml
  format: yaml
  label: SignalBeam Signals API
  slug: signalbeam-dev-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalbeam-dev/openapi/signalbeam-dev-signals-api-openapi.yml
consequence_counts:
  read: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SignalBeam Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'SignalBeam exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SignalBeam
provider_slug: signalbeam-dev
slug: signalbeam-dev-agentic-access
source_filename: signalbeam-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/signalbeam-dev-hiring-openapi.json, openapi/signalbeam-dev-website-audit-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 5\n    acting: 1\n  by_consequence:\n    read: 5\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/links\n  method: get\n  operationId: findCareersPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /api/audit\n  method: get\n  operationId: getWebsiteAudit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/audit\n  method: post\n  operationId: auditWebsite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/company-profile\n  method: post\n  operationId: previewCompanyProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getAuditHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n"
source_yaml_url: https://artifacts.apis.io/signalbeam-dev/agentic-access/signalbeam-dev-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Company
- Hiring
- Website Audit
- Free
- JSON
---
