---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 4
api_specs:
- filename: coreweave-freshdesk-api-openapi.yml
  format: yaml
  label: CoreWeave Freshdesk API
  slug: coreweave-freshdesk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coreweave/openapi/coreweave-freshdesk-api-openapi.yml
- filename: coreweave-healthz-api-openapi.yml
  format: yaml
  label: CoreWeave Healthz API
  slug: coreweave-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coreweave/openapi/coreweave-healthz-api-openapi.yml
- filename: coreweave-reconcile-api-openapi.yml
  format: yaml
  label: CoreWeave Reconcile API
  slug: coreweave-reconcile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coreweave/openapi/coreweave-reconcile-api-openapi.yml
- filename: coreweave-webhooks-api-openapi.yml
  format: yaml
  label: CoreWeave Webhooks API
  slug: coreweave-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coreweave/openapi/coreweave-webhooks-api-openapi.yml
consequence_counts:
  read: 4
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CoreWeave Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'CoreWeave exposes 10 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CoreWeave
provider_slug: coreweave
slug: coreweave-agentic-access
source_filename: coreweave-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/coreweave-clusters-api-openapi.yml, openapi/coreweave-freshdesk-api-openapi.yml,\n  openapi/coreweave-healthz-api-openapi.yml, openapi/coreweave-reconcile-api-openapi.yml, openapi/coreweave-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 4\n    acting: 6\n  by_consequence:\n    read: 4\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1beta1/cks/clusters\n  method: get\n  operationId: listClusters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/cks/clusters\n  method: post\n  operationId:\
  \ createCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1beta1/cks/clusters/{id}\n  method: get\n  operationId: getCluster\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta1/cks/clusters/{id}\n  method: patch\n  operationId: updateCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1beta1/cks/clusters/{id}\n  method: delete\n  operationId: deleteCluster\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /freshdesk/auth\n  method: get\n  operationId: freshdesk_jwt_sso_login_freshdesk_auth_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reconcile\n  method: post\n  operationId: reconcile_endpoint_reconcile_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/chargify\n  method: post\n  operationId: recv_webhooks_chargify_webhooks_chargify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/sift\n  method: post\n  operationId: recv_webhooks_sift_webhooks_sift_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/coreweave/agentic-access/coreweave-agentic-access.yml
summary_line: 10 operations · 6 acting
tags:
- Artificial Intelligence
- Cloud
- GPU
- HPC
- Inference
- Kubernetes
- Machine Learning
- Storage
- Data Center
---
