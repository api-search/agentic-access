---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 5
api_specs:
- filename: amazee-io-auth-api-openapi.yml
  format: yaml
  label: amazee.io Auth API
  slug: amazee-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazee-io/openapi/amazee-io-auth-api-openapi.yml
- filename: amazee-io-health-api-openapi.yml
  format: yaml
  label: amazee.io Health API
  slug: amazee-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazee-io/openapi/amazee-io-health-api-openapi.yml
- filename: amazee-io-public-api-openapi.yml
  format: yaml
  label: amazee.io Public API
  slug: amazee-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazee-io/openapi/amazee-io-public-api-openapi.yml
- filename: amazee-io-system-api-openapi.yml
  format: yaml
  label: amazee.io System API
  slug: amazee-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazee-io/openapi/amazee-io-system-api-openapi.yml
consequence_counts:
  read: 5
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: amazee.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'amazee.io exposes 10 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: amazee.io
provider_slug: amazee-io
slug: amazee-io-agentic-access
source_filename: amazee-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/amazee-io-private-ai-keys-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 5\n    acting: 5\n  by_consequence:\n    read: 5\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /version\n  method: get\n  operationId: get_version_version_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/login\n\
  \  method: post\n  operationId: login_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/logout\n  method: post\n  operationId: logout_auth_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/register\n  method: post\n  operationId: register_auth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /auth/sign-in\n  method: post\n  operationId: sign_in_auth_sign_in_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/validate-email\n  method: post\n  operationId: validate_email_auth_validate_email_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/validate-jwt\n  method: get\n  operationId: validate_jwt_auth_validate_jwt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/generate-trial-access\n  method: post\n  operationId: generate_trial_access_auth_generate_trial_access_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/models\n  method: get\n  operationId: list_public_models_public_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amazee-io/agentic-access/amazee-io-agentic-access.yml
summary_line: 10 operations · 5 acting
tags:
- Company
- Hosting
- Kubernetes
- Drupal
- Open Source
- Platform-as-a-Service
- AI Gateway
- GraphQL
---
