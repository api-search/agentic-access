---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 1
api_specs:
- filename: google-identity-platform-accounts-api-openapi.yml
  format: yaml
  label: Google Identity Platform Accounts API
  slug: google-identity-platform-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-identity-platform/openapi/google-identity-platform-accounts-api-openapi.yml
- filename: google-identity-platform-projects-api-openapi.yml
  format: yaml
  label: Google Identity Platform Identity Platform Projects API
  slug: google-identity-platform-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-identity-platform/openapi/google-identity-platform-projects-api-openapi.yml
- filename: google-identity-platform-defaultsupportedidps-api-openapi.yml
  format: yaml
  label: Google Identity Platform Default Supported Idps API
  slug: google-identity-platform-defaultsupportedidps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-identity-platform/openapi/google-identity-platform-defaultsupportedidps-api-openapi.yml
- filename: google-identity-platform-recaptchaconfig-api-openapi.yml
  format: yaml
  label: Google Identity Platform Recaptcha Config API
  slug: google-identity-platform-recaptchaconfig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-identity-platform/openapi/google-identity-platform-recaptchaconfig-api-openapi.yml
- filename: google-identity-platform-password-policy-api-openapi.yml
  format: yaml
  label: Google Identity Platform Password Policy API
  slug: google-identity-platform-password-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-identity-platform/openapi/google-identity-platform-password-policy-api-openapi.yml
consequence_counts:
  physical: 1
  read: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Identity Platform Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /accounts:sendOobCode
operation_count: 6
overview: 'Google Identity Platform exposes 6 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Identity Platform
provider_slug: google-identity-platform
slug: google-identity-platform-agentic-access
source_filename: google-identity-platform-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-09-23'\nmethod: generated\nsource: openapi/google-identity-platform-accounts-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 5\n    connected: 1\n  by_consequence:\n    write: 4\n    read: 1\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /accounts:signUp\n  method: post\n  operationId: signUp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts:signInWithPassword\n  method: post\n  operationId: signInWithPassword\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts:signInWithIdp\n  method: post\n  operationId: signInWithIdp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts:lookup\n  method: post\n  operationId: lookupAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts:sendOobCode\n  method: post\n  operationId: sendOobCode\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts:delete\n  method: post\n  operationId: deleteAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/google-identity-platform/agentic-access/google-identity-platform-agentic-access.yml
summary_line: 6 operations · 5 acting
tags:
- Authentication
- Google Cloud
- Identity
- Multi-Tenancy
- OpenID Connect
- SAML
- Identity Federation
---
