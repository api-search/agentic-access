---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 2
api_specs:
- filename: signupbouncer-com-apps-api-openapi.yml
  format: yaml
  label: SignupBouncer Apps API
  slug: signupbouncer-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-apps-api-openapi.yml
- filename: signupbouncer-com-check-api-openapi.yml
  format: yaml
  label: SignupBouncer Check API
  slug: signupbouncer-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-check-api-openapi.yml
- filename: signupbouncer-com-confirm-api-openapi.yml
  format: yaml
  label: SignupBouncer Confirm API
  slug: signupbouncer-com-confirm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-confirm-api-openapi.yml
- filename: signupbouncer-com-hook-api-openapi.yml
  format: yaml
  label: SignupBouncer Hook API
  slug: signupbouncer-com-hook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-hook-api-openapi.yml
- filename: signupbouncer-com-hooks-api-openapi.yml
  format: yaml
  label: SignupBouncer Hooks API
  slug: signupbouncer-com-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-hooks-api-openapi.yml
- filename: signupbouncer-com-status-json-api-openapi.yml
  format: yaml
  label: SignupBouncer Status.json API
  slug: signupbouncer-com-status-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-status-json-api-openapi.yml
consequence_counts:
  read: 2
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SignupBouncer Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'SignupBouncer exposes 8 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SignupBouncer
provider_slug: signupbouncer-com
slug: signupbouncer-com-agentic-access
source_filename: signupbouncer-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/signupbouncer-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 6\n    connected: 2\n  by_consequence:\n    write: 6\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/check\n  method: post\n  operationId: checkSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/confirm\n  method: post\n  operationId: confirmSignup\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/confirm/start\n  method: post\n  operationId: startConfirmation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app}/rules\n  method: get\n  operationId: getRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app}/rules\n  method: patch\n  operationId: updateRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hook/supabase/{appId}\n  method: post\n  operationId: supabaseBeforeUserCreated\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/hooks/ory\n  method: post\n  operationId: oryRegistrationHook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /status.json\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/signupbouncer-com/agentic-access/signupbouncer-com-agentic-access.yml
summary_line: 8 operations · 6 acting
tags:
- Company
---
