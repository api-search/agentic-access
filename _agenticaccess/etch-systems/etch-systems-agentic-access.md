---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 6
api_specs:
- filename: etch-systems-auditor-api-openapi.yml
  format: yaml
  label: Etch Auditor API
  slug: etch-systems-auditor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etch-systems/openapi/etch-systems-auditor-api-openapi.yml
- filename: etch-systems-discovery-api-openapi.yml
  format: yaml
  label: Etch Discovery API
  slug: etch-systems-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etch-systems/openapi/etch-systems-discovery-api-openapi.yml
- filename: etch-systems-onboarding-api-openapi.yml
  format: yaml
  label: Etch Onboarding API
  slug: etch-systems-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etch-systems/openapi/etch-systems-onboarding-api-openapi.yml
- filename: etch-systems-portable-identity-api-openapi.yml
  format: yaml
  label: Etch Portable identity API
  slug: etch-systems-portable-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etch-systems/openapi/etch-systems-portable-identity-api-openapi.yml
consequence_counts:
  read: 6
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Etch Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/identity/revoke-grant
operation_count: 12
overview: 'Etch exposes 12 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 5 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Etch
provider_slug: etch-systems
slug: etch-systems-agentic-access
source_filename: etch-systems-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/etch-systems-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 6\n    connected: 6\n  by_consequence:\n    write: 5\n    safety-critical: 1\n    read: 6\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/your-project\n  method: post\n  operationId: mintAnonymousProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/identity/session\n  method: post\n  operationId: identitySession\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/identity/rotate\n  method: post\n  operationId: identityRotate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/identity/grant\n  method: post\n  operationId: identityGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/identity/revoke-grant\n  method:\
  \ post\n  operationId: identityRevokeGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/identity/delegated-write\n  method: post\n  operationId: identityDelegatedWrite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auditor/{slug}/oss-manifest.json\n  method: get\n  operationId: auditorOssManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auditor/{slug}/chain-check.json\n\
  \  method: get\n  operationId: auditorChainCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/audit-log/public-keys\n  method: get\n  operationId: auditLogPublicKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/audit-log/dump/manifest\n  method: get\n  operationId: auditLogDumpManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: wellKnownMcpServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method:\
  \ get\n  operationId: wellKnownOauthProtectedResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/etch-systems/agentic-access/etch-systems-agentic-access.yml
summary_line: 12 operations · 6 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Security
- Auditing
- Blockchain
- Open Source
- Company
---
