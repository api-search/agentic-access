---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: tsinghua-mirror-status-api-openapi.yml
  format: yaml
  label: Tsinghua University TUNA Open Source Mirror
  slug: tsinghua-mirror-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsinghua/openapi/tsinghua-mirror-status-api-openapi.yml
- filename: tsinghua-identity-federation-api-openapi.yml
  format: yaml
  label: Tsinghua University Identity Provider — SAML 2.0 Federation Metadata
  slug: identity-federation
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsinghua/openapi/tsinghua-identity-federation-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tsinghua University Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Tsinghua University exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tsinghua University
provider_slug: tsinghua
slug: tsinghua-agentic-access
source_filename: tsinghua-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/tsinghua-identity-federation-api-openapi.yml, openapi/tsinghua-iso-images-api-openapi.yml,\n  openapi/tsinghua-mirror-status-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /idp/shibboleth\n  method: get\n  operationId: getSamlFederationMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /idp/profile/SAML2/Redirect/SSO\n  method: get\n  operationId: samlRedirectSingleSignOn\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /idp/profile/SAML2/Redirect/SLO\n  method: get\n  operationId: samlRedirectSingleLogout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /static/status/isoinfo.json\n  method: get\n  operationId: getMirrorIsoCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /static/tunasync.json\n  method: get\n  operationId: getMirrorSyncStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tsinghua/agentic-access/tsinghua-agentic-access.yml
summary_line: 5 operations
tags:
- Education
- Higher Education
- University
- China
- Beijing
- C9 League
- Research
- Open Source
- Mirror
- Identity Federation
- Shibboleth
- SAML
- Research Data
- DOI
- Library
---
