---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: a2ainfrastructure-com-audit-api-openapi.yml
  format: yaml
  label: A2A Infrastructure Audit API
  slug: a2ainfrastructure-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2ainfrastructure-com/openapi/a2ainfrastructure-com-audit-api-openapi.yml
- filename: a2ainfrastructure-com-docs-api-openapi.yml
  format: yaml
  label: A2A Infrastructure Docs API
  slug: a2ainfrastructure-com-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2ainfrastructure-com/openapi/a2ainfrastructure-com-docs-api-openapi.yml
- filename: a2ainfrastructure-com-evaluate-api-openapi.yml
  format: yaml
  label: A2A Infrastructure Evaluate API
  slug: a2ainfrastructure-com-evaluate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2ainfrastructure-com/openapi/a2ainfrastructure-com-evaluate-api-openapi.yml
- filename: a2ainfrastructure-com-signup-api-openapi.yml
  format: yaml
  label: A2A Infrastructure Signup API
  slug: a2ainfrastructure-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2ainfrastructure-com/openapi/a2ainfrastructure-com-signup-api-openapi.yml
- filename: a2ainfrastructure-com-usage-api-openapi.yml
  format: yaml
  label: A2A Infrastructure Usage API
  slug: a2ainfrastructure-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2ainfrastructure-com/openapi/a2ainfrastructure-com-usage-api-openapi.yml
consequence_counts:
  physical: 2
  read: 3
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: A2A Infrastructure Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/signup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/evaluate/confirm
operation_count: 6
overview: 'A2A Infrastructure exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 1 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: A2A Infrastructure
provider_slug: a2ainfrastructure-com
slug: a2ainfrastructure-com-agentic-access
source_filename: a2ainfrastructure-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-10-31'\nmethod: generated\nsource: openapi/a2ainfrastructure-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 3\n    connected: 3\n  by_consequence:\n    physical: 2\n    read: 3\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/signup\n  method: post\n  operationId: agentSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/docs/skill.md\n  method: get\n  operationId:\
  \ getSkillFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evaluate\n  method: post\n  operationId: evaluate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evaluate/confirm\n  method: post\n  operationId: confirmVerdict\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audit/export\n  method: get\n  operationId: exportAudit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/a2ainfrastructure-com/agentic-access/a2ainfrastructure-com-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- Artificial Intelligence
- Compliance
- Enterprise
- Governance
- Infrastructure
---
