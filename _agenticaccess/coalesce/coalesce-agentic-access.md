---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 20
api_specs:
- filename: coalesce-environments-api-openapi.yml
  format: yaml
  label: Coalesce Environments API
  slug: coalesce-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesce/openapi/coalesce-environments-api-openapi.yml
- filename: coalesce-git-accounts-api-openapi.yml
  format: yaml
  label: Coalesce Git Accounts API
  slug: coalesce-git-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesce/openapi/coalesce-git-accounts-api-openapi.yml
- filename: coalesce-nodes-api-openapi.yml
  format: yaml
  label: Coalesce Nodes API
  slug: coalesce-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesce/openapi/coalesce-nodes-api-openapi.yml
- filename: coalesce-projects-api-openapi.yml
  format: yaml
  label: Coalesce Projects API
  slug: coalesce-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesce/openapi/coalesce-projects-api-openapi.yml
- filename: coalesce-runs-api-openapi.yml
  format: yaml
  label: Coalesce Runs API
  slug: coalesce-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesce/openapi/coalesce-runs-api-openapi.yml
- filename: coalesce-users-api-openapi.yml
  format: yaml
  label: Coalesce Users API
  slug: coalesce-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesce/openapi/coalesce-users-api-openapi.yml
consequence_counts:
  read: 20
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Coalesce Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 41
overview: 'Coalesce exposes 41 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read and 21 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Coalesce
provider_slug: coalesce
slug: coalesce-agentic-access
source_filename: coalesce-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/coalesce-environments-api-openapi.yml, openapi/coalesce-git-accounts-api-openapi.yml,\n  openapi/coalesce-nodes-api-openapi.yml, openapi/coalesce-projects-api-openapi.yml, openapi/coalesce-runs-api-openapi.yml,\n  openapi/coalesce-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 20\n    acting: 21\n  by_consequence:\n    read: 20\n    write: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/environments\n  method: get\n  operationId: GetEnvironments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/environments\n\
  \  method: post\n  operationId: CreateEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/environments/{environmentID}\n  method: get\n  operationId: GetEnvironment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/environments/{environmentID}\n  method: patch\n  operationId: UpdateEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/environments/{environmentID}\n  method: delete\n\
  \  operationId: DeleteEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/environments/{environmentID}/nodes/{nodeID}\n  method: get\n  operationId: GetNode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gitAccounts\n  method: get\n  operationId: ListGitAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gitAccounts\n  method: post\n  operationId: CreateGitAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/gitAccounts/{gitAccountID}\n  method: get\n  operationId: GetGitAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gitAccounts/{gitAccountID}\n  method: patch\n  operationId: UpdateGitAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/gitAccounts/{gitAccountID}\n  method: delete\n  operationId: DeleteGitAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectID}/gitAccounts\n  method: get\n  operationId: ListProjectGitAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{projectID}/gitAccounts/{userID}\n  method: get\n  operationId: GetProjectGitAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{projectID}/gitAccounts/{userID}\n  method: put\n  operationId: SetProjectGitAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/projects/{projectID}/gitAccounts/{userID}\n  method: delete\n  operationId: DeleteProjectGitAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/environments/{environmentID}/nodes\n  method: get\n  operationId: GetNodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspaces/{workspaceID}/nodes\n  method: get\n  operationId: GetWorkspaceNodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspaces/{workspaceID}/nodes\n  method: post\n  operationId: CreateNode\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspaces/{workspaceID}/nodes/{nodeID}\n  method: get\n  operationId: GetWorkspaceNode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspaces/{workspaceID}/nodes/{nodeID}\n  method: put\n  operationId: SetWorkspaceNode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspaces/{workspaceID}/nodes/{nodeID}\n  method: delete\n  operationId: DeleteWorkspaceNode\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects\n  method: get\n  operationId: GetProjectsInOrg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects\n  method: post\n  operationId: CreateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectID}\n  method: get\n  operationId: GetProjectInOrg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{projectID}\n  method: patch\n  operationId: UpdateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectID}\n  method: delete\n  operationId: DeleteProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectID}/gitAccounts\n  method: get\n  operationId: ListProjectGitAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/projects/{projectID}/gitAccounts/{userID}\n  method: get\n  operationId: GetProjectGitAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{projectID}/gitAccounts/{userID}\n  method: put\n  operationId: SetProjectGitAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectID}/gitAccounts/{userID}\n  method: delete\n  operationId: DeleteProjectGitAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/runs\n  method: get\n  operationId: GetRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/runs/{runID}\n  method: get\n  operationId: GetRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/runs/{runID}/results\n  method: get\n  operationId: GetRunResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users\n  method: get\n  operationId: ListOrgUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/userRoles\n  method: get\n  operationId: ListAllUserRoleInOrg\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/userRoles/{userID}\n  method: get\n  operationId: GetSingleUserRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/userRoles/{userID}/organizationRole\n  method: put\n  operationId: SetUsersOrgRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/userRoles/{userID}/projects/{projectID}\n  method: delete\n  operationId: DeleteUserProjectRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/userRoles/{userID}/projects/{projectID}\n  method: put\n  operationId: SetUsersProjectRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/userRoles/{userID}/environments/{environmentID}\n  method: delete\n  operationId: DeleteUserEnvironmentRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/userRoles/{userID}/environments/{environmentID}\n\
  \  method: put\n  operationId: SetUsersEnvironmentRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/coalesce/agentic-access/coalesce-agentic-access.yml
summary_line: 41 operations · 21 acting
tags:
- Data Transformation
- Snowflake
- Data Pipeline
- Data Catalog
- Data Quality
- Analytics
- Artificial Intelligence
---
