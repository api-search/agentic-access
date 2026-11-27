---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 6
api_specs:
- filename: google-cloud-iam-folders-api-openapi.yml
  format: yaml
  label: Google Cloud IAM Folders API
  slug: google-cloud-iam-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-iam/openapi/google-cloud-iam-folders-api-openapi.yml
- filename: google-cloud-iam-iam-api-openapi.yml
  format: yaml
  label: Google Cloud IAM Iam API
  slug: google-cloud-iam-iam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-iam/openapi/google-cloud-iam-iam-api-openapi.yml
- filename: google-cloud-iam-locations-api-openapi.yml
  format: yaml
  label: Google Cloud IAM Locations API
  slug: google-cloud-iam-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-iam/openapi/google-cloud-iam-locations-api-openapi.yml
- filename: google-cloud-iam-operations-api-openapi.yml
  format: yaml
  label: Google Cloud IAM Operations API
  slug: google-cloud-iam-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-iam/openapi/google-cloud-iam-operations-api-openapi.yml
- filename: google-cloud-iam-organizations-api-openapi.yml
  format: yaml
  label: Google Cloud IAM Organizations API
  slug: google-cloud-iam-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-iam/openapi/google-cloud-iam-organizations-api-openapi.yml
- filename: google-cloud-iam-policies-api-openapi.yml
  format: yaml
  label: Google Cloud IAM Policies API
  slug: google-cloud-iam-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-iam/openapi/google-cloud-iam-policies-api-openapi.yml
- filename: google-cloud-iam-projects-api-openapi.yml
  format: yaml
  label: Google Cloud IAM Projects API
  slug: google-cloud-iam-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-iam/openapi/google-cloud-iam-projects-api-openapi.yml
- filename: google-cloud-iam-token-api-openapi.yml
  format: yaml
  label: Google Cloud IAM Token API
  slug: google-cloud-iam-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-iam/openapi/google-cloud-iam-token-api-openapi.yml
consequence_counts:
  read: 6
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Cloud IAM Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Google Cloud IAM exposes 11 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Cloud IAM
provider_slug: google-cloud-iam
slug: google-cloud-iam-agentic-access
source_filename: google-cloud-iam-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-09-23'\nmethod: generated\nsource: openapi/_superseded/google-cloud-iam-permissions-api-openapi.yml, openapi/_superseded/google-cloud-iam-roles-api-openapi.yml,\n  openapi/_superseded/google-cloud-iam-service-account-keys-api-openapi.yml, openapi/_superseded/google-cloud-iam-service-accounts-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 6\n    acting: 5\n  by_consequence:\n    read: 6\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /permissions:queryTestablePermissions\n  method: post\n  operationId: queryTestablePermissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /roles\n  method: get\n  operationId: listRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/roles\n  method: get\n  operationId: listProjectRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/roles\n  method: post\n  operationId: createProjectRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/serviceAccounts/{serviceAccountEmail}/keys\n  method: get\n  operationId: listServiceAccountKeys\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/serviceAccounts/{serviceAccountEmail}/keys\n  method: post\n  operationId: createServiceAccountKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/serviceAccounts\n  method: get\n  operationId: listServiceAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/serviceAccounts\n  method: post\n  operationId: createServiceAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/serviceAccounts/{serviceAccountEmail}\n  method: get\n  operationId: getServiceAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/serviceAccounts/{serviceAccountEmail}\n  method: patch\n  operationId: patchServiceAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/serviceAccounts/{serviceAccountEmail}\n  method: delete\n  operationId: deleteServiceAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-iam/agentic-access/google-cloud-iam-agentic-access.yml
summary_line: 11 operations · 5 acting
tags:
- Identity and Access Management
- Google Cloud
- Identity
- Permissions
- Security
---
