---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 7
api_specs:
- filename: replit-deployments-api-openapi.yml
  format: yaml
  label: Replit Deployments API
  slug: replit-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-deployments-api-openapi.yml
- filename: replit-repls-api-openapi.yml
  format: yaml
  label: Replit Repls API
  slug: replit-repls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-repls-api-openapi.yml
- filename: replit-users-api-openapi.yml
  format: yaml
  label: Replit Users API
  slug: replit-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-users-api-openapi.yml
- filename: replit-approval-requests-api-openapi.yml
  format: yaml
  label: Replit Approval requests API
  slug: replit-approval-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-approval-requests-api-openapi.yml
- filename: replit-budgets-api-openapi.yml
  format: yaml
  label: Replit Budgets API
  slug: replit-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-budgets-api-openapi.yml
- filename: replit-compliance-api-openapi.yml
  format: yaml
  label: Replit Compliance API
  slug: replit-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-compliance-api-openapi.yml
- filename: replit-groups-api-openapi.yml
  format: yaml
  label: Replit Groups API
  slug: replit-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-groups-api-openapi.yml
- filename: replit-members-api-openapi.yml
  format: yaml
  label: Replit Members API
  slug: replit-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-members-api-openapi.yml
- filename: replit-projects-api-openapi.yml
  format: yaml
  label: Replit Projects API
  slug: replit-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-projects-api-openapi.yml
- filename: replit-usage-api-openapi.yml
  format: yaml
  label: Replit Usage API
  slug: replit-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-usage-api-openapi.yml
- filename: replit-workspaces-api-openapi.yml
  format: yaml
  label: Replit Workspaces API
  slug: replit-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-workspaces-api-openapi.yml
consequence_counts:
  physical: 2
  read: 7
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Replit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /deployments/{deploymentId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /repls/{replId}/deployments
operation_count: 12
overview: 'Replit exposes 12 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 3 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Replit
provider_slug: replit
slug: replit-agentic-access
source_filename: replit-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/replit-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 7\n    acting: 5\n  by_consequence:\n    read: 7\n    write: 3\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /repls\n  method: get\n  operationId: repls.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repls\n  method: post\n  operationId: repls.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repls/{replId}\n  method: get\n  operationId: repls.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repls/{replId}\n  method: patch\n  operationId: repls.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repls/{replId}\n  method: delete\n  operationId: repls.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repls/{replId}/deployments\n\
  \  method: get\n  operationId: repls.deployments.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repls/{replId}/deployments\n  method: post\n  operationId: repls.deployments.create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deployments/{deploymentId}\n  method: get\n  operationId: deployments.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deployments/{deploymentId}\n  method: delete\n  operationId: deployments.delete\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user\n  method: get\n  operationId: user.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{username}\n  method: get\n  operationId: users.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{username}/repls\n  method: get\n  operationId: users.repls.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/replit/agentic-access/replit-agentic-access.yml
summary_line: 12 operations · 5 acting
tags:
- Code
- Compiling
- Developer Tools
- Development Environment
- Programming Language
- Version Control
---
