---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 10
api_specs:
- filename: amazon-launch-wizard-deployments-api-openapi.yml
  format: yaml
  label: Amazon Launch Wizard Deployments API
  slug: amazon-launch-wizard-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-launch-wizard/openapi/amazon-launch-wizard-deployments-api-openapi.yml
- filename: amazon-launch-wizard-operations-api-openapi.yml
  format: yaml
  label: Amazon Launch Wizard Launch Wizard Operations API
  slug: amazon-launch-wizard-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-launch-wizard/openapi/amazon-launch-wizard-operations-api-openapi.yml
- filename: amazon-launch-wizard-tags-api-openapi.yml
  format: yaml
  label: Amazon Launch Wizard Launch Wizard Tags API
  slug: amazon-launch-wizard-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-launch-wizard/openapi/amazon-launch-wizard-tags-api-openapi.yml
consequence_counts:
  physical: 3
  read: 10
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Launch Wizard Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /createDeployment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deleteDeployment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /updateDeployment
operation_count: 15
overview: 'Amazon Launch Wizard exposes 15 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 2 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Launch Wizard
provider_slug: amazon-launch-wizard
slug: amazon-launch-wizard-agentic-access
source_filename: amazon-launch-wizard-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-launch-wizard-deployments-api-openapi.yml, openapi/amazon-launch-wizard-operations-api-openapi.yml,\n  openapi/amazon-launch-wizard-tags-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 5\n    connected: 10\n  by_consequence:\n    physical: 3\n    read: 10\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /createDeployment\n  method: post\n  operationId: CreateDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /getDeployment\n  method: post\n  operationId: GetDeployment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deleteDeployment\n  method: post\n  operationId: DeleteDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listDeployments\n  method: post\n  operationId: ListDeployments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listWorkloads\n  method: post\n  operationId: ListWorkloads\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /updateDeployment\n  method: post\n  operationId: UpdateDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listDeploymentEvents\n  method: post\n  operationId: ListDeploymentEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getWorkload\n  method: post\n  operationId: GetWorkload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /getWorkloadDeploymentPattern\n  method: post\n  operationId: GetWorkloadDeploymentPattern\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listWorkloadDeploymentPatterns\n  method: post\n  operationId: ListWorkloadDeploymentPatterns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getDeploymentPatternVersion\n  method: post\n  operationId: GetDeploymentPatternVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listDeploymentPatternVersions\n  method: post\n  operationId: ListDeploymentPatternVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{resourceArn}\n\
  \  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{resourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{resourceArn}\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-launch-wizard/agentic-access/amazon-launch-wizard-agentic-access.yml
summary_line: 15 operations · 5 acting
tags:
- Amazon Web Services
- Deployment
- Enterprise Applications
- SAP
- SQL Server
---
