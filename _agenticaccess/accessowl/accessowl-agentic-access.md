---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 11
api_specs:
- filename: accessowl-access-requests-api-openapi.yml
  format: yaml
  label: AccessOwl Access Requests API
  slug: accessowl-access-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-access-requests-api-openapi.yml
- filename: accessowl-access-revocations-api-openapi.yml
  format: yaml
  label: AccessOwl Access Revocations API
  slug: accessowl-access-revocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-access-revocations-api-openapi.yml
- filename: accessowl-access-states-api-openapi.yml
  format: yaml
  label: AccessOwl Access States API
  slug: accessowl-access-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-access-states-api-openapi.yml
- filename: accessowl-applications-api-openapi.yml
  format: yaml
  label: AccessOwl Applications API
  slug: accessowl-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-applications-api-openapi.yml
- filename: accessowl-policies-api-openapi.yml
  format: yaml
  label: AccessOwl Policies API
  slug: accessowl-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-policies-api-openapi.yml
- filename: accessowl-users-api-openapi.yml
  format: yaml
  label: AccessOwl Users API
  slug: accessowl-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-users-api-openapi.yml
consequence_counts:
  read: 11
  safety-critical: 1
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: AccessOwl Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/access_revocations/{access_revocation_id}/revoke
operation_count: 32
overview: 'AccessOwl exposes 32 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 20 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AccessOwl
provider_slug: accessowl
slug: accessowl-agentic-access
source_filename: accessowl-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: generated\nsource: openapi/accessowl-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 11\n    acting: 21\n  by_consequence:\n    read: 11\n    write: 20\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/access_requests\n  method: get\n  operationId: AccessOwlApi.AccessRequestController.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/access_requests\n  method: post\n  operationId: AccessOwlApi.AccessRequestController.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/access_requests/bulk\n  method: post\n  operationId: AccessOwlApi.AccessRequestController.create_bulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/access_requests/{access_request_id}/approve\n  method: post\n  operationId: AccessOwlApi.AccessRequestController.approve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/access_requests/{access_request_id}/deny\n  method: post\n  operationId: AccessOwlApi.AccessRequestController.deny\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/access_requests/{access_request_id}/grant\n  method: post\n  operationId: AccessOwlApi.AccessRequestController.grant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/access_requests/{access_request_id}/reject\n  method: post\n  operationId: AccessOwlApi.AccessRequestController.reject\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/access_requests/{id}\n  method: get\n  operationId: AccessOwlApi.AccessRequestController.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/access_revocations\n  method: get\n  operationId: AccessOwlApi.AccessRevocationController.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/access_revocations\n  method: post\n  operationId: AccessOwlApi.AccessRevocationController.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/access_revocations/{access_revocation_id}/reject\n  method: post\n  operationId: AccessOwlApi.AccessRevocationController.reject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/access_revocations/{access_revocation_id}/revoke\n  method: post\n  operationId: AccessOwlApi.AccessRevocationController.revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n \
  \   audit: required\n- path: /api/v1/access_revocations/{id}\n  method: get\n  operationId: AccessOwlApi.AccessRevocationController.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/access_states\n  method: get\n  operationId: AccessOwlApi.AccessStateController.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/applications\n  method: get\n  operationId: AccessOwlApi.ApplicationController.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/applications\n  method: post\n  operationId: AccessOwlApi.ApplicationController.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/applications/{application_id}/access_states\n  method: put\n  operationId: AccessOwlApi.AccessStateController.import\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/applications/{application_id}/resources\n  method: get\n  operationId: AccessOwlApi.ApplicationController.list_objects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/applications/{application_id}/structure\n  method: put\n  operationId: AccessOwlApi.ApplicationController.update_structure\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/applications/{id}\n  method: get\n  operationId: AccessOwlApi.ApplicationController.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/applications/{id}\n  method: patch\n  operationId: AccessOwlApi.ApplicationController.update (2)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/applications/{id}\n  method: put\n  operationId: AccessOwlApi.ApplicationController.update\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/policies\n  method: get\n  operationId: AccessOwlApi.PolicyController.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/policies/{policy_id}/applications\n  method: put\n  operationId: AccessOwlApi.PolicyController.set_applications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users\n  method: get\n  operationId: AccessOwlApi.StaffController.index\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users\n  method: post\n  operationId: AccessOwlApi.StaffController.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/onboard\n  method: post\n  operationId: AccessOwlApi.StaffController.create_and_onboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{id}\n  method: get\n  operationId: AccessOwlApi.StaffController.show\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users/{id}\n  method: patch\n  operationId: AccessOwlApi.StaffController.update (2)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{id}\n  method: put\n  operationId: AccessOwlApi.StaffController.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{user_id}/offboard\n  method: post\n  operationId: AccessOwlApi.StaffController.offboard\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{user_id}/onboard\n  method: post\n  operationId: AccessOwlApi.StaffController.onboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/accessowl/agentic-access/accessowl-agentic-access.yml
summary_line: 32 operations · 21 acting · 1 human-in-the-loop
tags:
- Company
- Access Governance
- SaaS Management
- Automation
- Shadow IT
---
