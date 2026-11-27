---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 14
api_specs:
- filename: stainless-build-target-outputs-api-openapi.yml
  format: yaml
  label: Stainless Build Target Outputs API
  slug: stainless-build-target-outputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stainless/openapi/stainless-build-target-outputs-api-openapi.yml
- filename: stainless-builds-api-openapi.yml
  format: yaml
  label: Stainless Builds API
  slug: stainless-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stainless/openapi/stainless-builds-api-openapi.yml
- filename: stainless-orgs-api-openapi.yml
  format: yaml
  label: Stainless Orgs API
  slug: stainless-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stainless/openapi/stainless-orgs-api-openapi.yml
- filename: stainless-projects-api-openapi.yml
  format: yaml
  label: Stainless Projects API
  slug: stainless-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stainless/openapi/stainless-projects-api-openapi.yml
- filename: stainless-user-api-openapi.yml
  format: yaml
  label: Stainless User API
  slug: stainless-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stainless/openapi/stainless-user-api-openapi.yml
- filename: stainless-spec-api-openapi.yml
  format: yaml
  label: Stainless Spec API
  slug: stainless-spec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stainless/openapi/stainless-spec-api-openapi.yml
- filename: stainless-open-api-api-openapi.yml
  format: yaml
  label: Stainless Open API
  slug: stainless-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stainless/openapi/stainless-open-api-api-openapi.yml
consequence_counts:
  read: 14
  safety-critical: 1
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Stainless Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v0/projects/{project}/branches/{branch}/reset
operation_count: 25
overview: 'Stainless exposes 25 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 10 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Stainless
provider_slug: stainless
slug: stainless-agentic-access
source_filename: stainless-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/stainless-build-target-outputs-api-openapi.yml, openapi/stainless-builds-api-openapi.yml,\n  openapi/stainless-open-api-api-openapi.yml, openapi/stainless-orgs-api-openapi.yml, openapi/stainless-projects-api-openapi.yml,\n  openapi/stainless-spec-api-openapi.yml, openapi/stainless-user-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 14\n    acting: 11\n  by_consequence:\n    read: 14\n    write: 10\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v0/build_target_outputs\n  method: get\n  operationId: getV0BuildTargetOutputs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/builds\n  method: get\n  operationId: getV0Builds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/builds\n  method: post\n  operationId: postV0Builds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/builds/{buildId}\n  method: get\n  operationId: getV0BuildsByBuildId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/builds/compare\n  method: post\n  operationId: postV0BuildsCompare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/builds/{buildId}/diagnostics\n  method: get\n  operationId: getV0BuildsByBuildIdDiagnostics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/openapi\n  method: get\n  operationId: getV0Openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/orgs\n  method: get\n  operationId: getV0Orgs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/orgs/{org}\n  method: get\n  operationId: getV0OrgsByOrg\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/projects\n  method: get\n  operationId: getV0Projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/projects\n  method: post\n  operationId: postV0Projects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/projects/{project}\n  method: get\n  operationId: getV0ProjectsByProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/projects/{project}\n  method: patch\n  operationId: patchV0ProjectsByProject\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/projects/{project}/generate_commit_message\n  method: post\n  operationId: postV0ProjectsByProjectGenerateCommitMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/projects/{project}/branches\n  method: get\n  operationId: getV0ProjectsByProjectBranches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/projects/{project}/branches\n  method: post\n  operationId: postV0ProjectsByProjectBranches\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/projects/{project}/branches/{branch}\n  method: delete\n  operationId: deleteV0ProjectsByProjectBranchesByBranch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/projects/{project}/branches/{branch}\n  method: get\n  operationId: getV0ProjectsByProjectBranchesByBranch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/projects/{project}/branches/{branch}/rebase\n\
  \  method: put\n  operationId: putV0ProjectsByProjectBranchesByBranchRebase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/projects/{project}/branches/{branch}/reset\n  method: put\n  operationId: putV0ProjectsByProjectBranchesByBranchReset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v0/projects/{project}/configs\n  method: get\n  operationId: getV0ProjectsByProjectConfigs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/projects/{project}/configs/guess\n  method: post\n  operationId: postV0ProjectsByProjectConfigsGuess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/projects/{projectName}/snippets/request\n  method: post\n  operationId: postV0ProjectsByProjectNameSnippetsRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/spec/application/{clientId}/{projectName}\n  method: get\n  operationId: getV0SpecApplicationByClientIdByProjectName\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/user\n  method: get\n  operationId: getV0User\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/stainless/agentic-access/stainless-agentic-access.yml
summary_line: 25 operations · 11 acting · 1 human-in-the-loop
tags:
- Code Generation
- Documentation
- Developer Experience
- MCP
- Platform
- SDK
- Terraform
- SDK Generation
- OpenAPI
---
