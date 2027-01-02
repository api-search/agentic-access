---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 9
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
  read: 9
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Cloud Binary Authorization Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Google Cloud Binary Authorization exposes 21 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Cloud Binary Authorization
provider_slug: google-cloud-binary-authorization
slug: google-cloud-binary-authorization-agentic-access
source_filename: google-cloud-binary-authorization-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/google-cloud-binary-authorization-projects-api-openapi.yml, openapi/google-cloud-binary-authorization-systempolicy-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 9\n    acting: 12\n  by_consequence:\n    read: 9\n    write: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/projects/{projectsId}/policy\n  method: get\n  operationId: binaryauthorization.projects.getPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/policy\n\
  \  method: put\n  operationId: binaryauthorization.projects.updatePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/attestors/{attestorsId}\n  method: delete\n  operationId: binaryauthorization.projects.attestors.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/attestors/{attestorsId}\n  method: get\n  operationId: binaryauthorization.projects.attestors.get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/attestors/{attestorsId}\n  method: put\n  operationId: binaryauthorization.projects.attestors.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/attestors/{attestorsId}:testIamPermissions\n  method: post\n  operationId: binaryauthorization.projects.attestors.testIamPermissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/attestors\n  method: get\n  operationId: binaryauthorization.projects.attestors.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/attestors\n  method: post\n  operationId: binaryauthorization.projects.attestors.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/attestors/{attestorsId}:validateAttestationOccurrence\n\
  \  method: post\n  operationId: binaryauthorization.projects.attestors.validateAttestationOccurrence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/attestors/{attestorsId}:setIamPolicy\n  method: post\n  operationId: binaryauthorization.projects.attestors.setIamPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/attestors/{attestorsId}:getIamPolicy\n  method: get\n  operationId: binaryauthorization.projects.attestors.getIamPolicy\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/policy:testIamPermissions\n  method: post\n  operationId: binaryauthorization.projects.policy.testIamPermissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/policy:setIamPolicy\n  method: post\n  operationId: binaryauthorization.projects.policy.setIamPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/policy:getIamPolicy\n  method: get\n  operationId: binaryauthorization.projects.policy.getIamPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/platforms/{platformsId}/policies/{policiesId}\n  method: delete\n  operationId: binaryauthorization.projects.platforms.policies.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/projects/{projectsId}/platforms/{platformsId}/policies/{policiesId}\n  method: put\n  operationId: binaryauthorization.projects.platforms.policies.replacePlatformPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/platforms/{platformsId}/policies/{policiesId}\n  method: get\n  operationId: binaryauthorization.projects.platforms.policies.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/platforms/{platformsId}/policies\n  method: get\n  operationId: binaryauthorization.projects.platforms.policies.list\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/platforms/{platformsId}/policies\n  method: post\n  operationId: binaryauthorization.projects.platforms.policies.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/platforms/gke/policies/{policiesId}:evaluate\n  method: post\n  operationId: binaryauthorization.projects.platforms.gke.policies.evaluate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations/{locationsId}/policy\n  method: get\n  operationId: binaryauthorization.systempolicy.getPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-binary-authorization/agentic-access/google-cloud-binary-authorization-agentic-access.yml
summary_line: 21 operations · 12 acting
tags:
- Attestation
- Container Security
- DevSecOps
- Kubernetes
- Policy Enforcement
- Supply Chain Security
---
