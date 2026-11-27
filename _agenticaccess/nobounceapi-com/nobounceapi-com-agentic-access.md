---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: nobounceapi-com-domain-api-openapi.yml
  format: yaml
  label: NoBounce Domain API
  slug: nobounceapi-com-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nobounceapi-com/openapi/nobounceapi-com-domain-api-openapi.yml
- filename: nobounceapi-com-find-email-api-openapi.yml
  format: yaml
  label: NoBounce Find Email API
  slug: nobounceapi-com-find-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nobounceapi-com/openapi/nobounceapi-com-find-email-api-openapi.yml
- filename: nobounceapi-com-health-api-openapi.yml
  format: yaml
  label: NoBounce Health API
  slug: nobounceapi-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nobounceapi-com/openapi/nobounceapi-com-health-api-openapi.yml
- filename: nobounceapi-com-validate-api-openapi.yml
  format: yaml
  label: NoBounce Validate API
  slug: nobounceapi-com-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nobounceapi-com/openapi/nobounceapi-com-validate-api-openapi.yml
- filename: nobounceapi-com-validate-bulk-api-openapi.yml
  format: yaml
  label: NoBounce Validate Bulk API
  slug: nobounceapi-com-validate-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nobounceapi-com/openapi/nobounceapi-com-validate-bulk-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NoBounce Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'NoBounce exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NoBounce
provider_slug: nobounceapi-com
slug: nobounceapi-com-agentic-access
source_filename: nobounceapi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nobounceapi-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/domain\n  method: get\n  operationId: domainIntelligenceGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/domain\n  method: post\n  operationId: domainIntelligencePost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/find-email\n  method: get\n  operationId:\
  \ findEmailGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/find-email\n  method: post\n  operationId: findEmailPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/validate\n  method: get\n  operationId: validateEmailGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/validate\n  method: post\n  operationId: validateEmailPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/validate-bulk\n  method: post\n  operationId: validateBulkEmails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nobounceapi-com/agentic-access/nobounceapi-com-agentic-access.yml
summary_line: 8 operations
tags:
- Email Verification
- Automation
- Data Validation
- Software-as-a-Service
---
