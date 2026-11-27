---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: google-cloud-binary-authorization-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Binary Authorization Cloud Binary Authorization Projects API
  slug: google-cloud-binary-authorization-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-binary-authorization/openapi/google-cloud-binary-authorization-projects-api-openapi.yml
- filename: google-cloud-binary-authorization-systempolicy-api-openapi.yml
  format: yaml
  label: Google Cloud Binary Authorization Cloud Binary Authorization Systempolicy API
  slug: google-cloud-binary-authorization-systempolicy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-binary-authorization/openapi/google-cloud-binary-authorization-systempolicy-api-openapi.yml
consequence_counts:
  read: 4
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Cloud Binary Authorization Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Google Cloud Binary Authorization exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Cloud Binary Authorization
provider_slug: google-cloud-binary-authorization
slug: google-cloud-binary-authorization-agentic-access
source_filename: google-cloud-binary-authorization-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/_superseded/google-cloud-binary-authorization-attestations-api-openapi.yml, openapi/_superseded/google-cloud-binary-authorization-attestors-api-openapi.yml,\n  openapi/_superseded/google-cloud-binary-authorization-policy-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 4\n    acting: 4\n  by_consequence:\n    read: 4\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /projects/{projectId}/attestors/{attestorId}:validateAttestationOccurrence\n  method: post\n  operationId: validateAttestationOccurrence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/attestors\n  method: get\n  operationId: listAttestors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/attestors\n  method: post\n  operationId: createAttestor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/attestors/{attestorId}\n  method: get\n  operationId: getAttestor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/attestors/{attestorId}\n  method: put\n  operationId: updateAttestor\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/attestors/{attestorId}\n  method: delete\n  operationId: deleteAttestor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/policy\n  method: get\n  operationId: getPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/policy\n  method: put\n  operationId: updatePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-binary-authorization/agentic-access/google-cloud-binary-authorization-agentic-access.yml
summary_line: 8 operations · 4 acting
tags:
- Attestation
- Container Security
- DevSecOps
- Kubernetes
- Policy Enforcement
- Supply Chain Security
---
