---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 5
api_specs:
- filename: selfbadge-com-organizations-api-openapi.yml
  format: yaml
  label: SelfBadge Organizations API
  slug: selfbadge-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selfbadge-com/openapi/selfbadge-com-organizations-api-openapi.yml
- filename: selfbadge-com-partners-api-openapi.yml
  format: yaml
  label: SelfBadge Partners API
  slug: selfbadge-com-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selfbadge-com/openapi/selfbadge-com-partners-api-openapi.yml
- filename: selfbadge-com-people-api-openapi.yml
  format: yaml
  label: SelfBadge People API
  slug: selfbadge-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selfbadge-com/openapi/selfbadge-com-people-api-openapi.yml
consequence_counts:
  physical: 2
  read: 5
  safety-critical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: SelfBadge Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/partners/v1/revocations
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/partners/v1/plans
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/partners/v1/preview
operation_count: 15
overview: 'SelfBadge exposes 15 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 7 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SelfBadge
provider_slug: selfbadge-com
slug: selfbadge-com-agentic-access
source_filename: selfbadge-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/selfbadge-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 5\n    acting: 10\n  by_consequence:\n    read: 5\n    write: 7\n    physical: 2\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/search\n  method: get\n  operationId: searchPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/people\n  method: get\n  operationId: getPersonById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/people/{handle}\n  method: get\n  operationId: getPerson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/organizations/{slug}\n  method: get\n  operationId: getOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: partnerToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partners/v1/profiles\n  method: post\n  operationId: createDraftProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - profiles:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partners/v1/profiles/{handle}\n  method: get\n  operationId: getDraftProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profiles:read\n    - profiles:read_public\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/partners/v1/profiles/{handle}\n  method: patch\n  operationId: updatePartnerProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - profiles:update\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partners/v1/profiles/{handle}\n  method: delete\n  operationId: deleteDraftProfile\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - profiles:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partners/v1/claim-links\n  method: post\n  operationId: createClaimLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - claim-links:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partners/v1/claims\n  method: post\n  operationId: attestClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - claims:attest\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partners/v1/profiles/{handle}/edit-link\n  method: post\n  operationId: createEditLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - profiles:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partners/v1/preview\n  method: post\n  operationId: createPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - profiles:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partners/v1/plans\n  method: post\n  operationId: createPartnerPlan\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - plans:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partners/v1/revocations\n  method: post\n  operationId: revokePartnerOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - plans:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/selfbadge-com/agentic-access/selfbadge-com-agentic-access.yml
summary_line: 15 operations · 10 acting · 1 human-in-the-loop
tags:
- Verified Profiles
- AI Check
- Structured Data
- Person Schema
- Organization Profiles
---
