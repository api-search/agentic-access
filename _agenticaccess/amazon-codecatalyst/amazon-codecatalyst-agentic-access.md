---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 18
api_specs:
- filename: amazon-codecatalyst-session-api-openapi.yml
  format: yaml
  label: Amazon CodeCatalyst Session API
  slug: amazon-codecatalyst-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codecatalyst/openapi/amazon-codecatalyst-session-api-openapi.yml
- filename: amazon-codecatalyst-spaces-api-openapi.yml
  format: yaml
  label: Amazon CodeCatalyst Spaces API
  slug: amazon-codecatalyst-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codecatalyst/openapi/amazon-codecatalyst-spaces-api-openapi.yml
- filename: amazon-codecatalyst-devenvironments-api-openapi.yml
  format: yaml
  label: Amazon CodeCatalyst Codecatalyst Devenvironments API
  slug: amazon-codecatalyst-devenvironments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codecatalyst/openapi/amazon-codecatalyst-devenvironments-api-openapi.yml
- filename: amazon-codecatalyst-operations-api-openapi.yml
  format: yaml
  label: Amazon CodeCatalyst Codecatalyst Operations API
  slug: amazon-codecatalyst-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codecatalyst/openapi/amazon-codecatalyst-operations-api-openapi.yml
- filename: amazon-codecatalyst-workflowruns-api-openapi.yml
  format: yaml
  label: Amazon CodeCatalyst Codecatalyst Workflowruns API
  slug: amazon-codecatalyst-workflowruns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codecatalyst/openapi/amazon-codecatalyst-workflowruns-api-openapi.yml
- filename: amazon-codecatalyst-access-tokens-api-openapi.yml
  format: yaml
  label: Amazon CodeCatalyst Access Tokens API
  slug: amazon-codecatalyst-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codecatalyst/openapi/amazon-codecatalyst-access-tokens-api-openapi.yml
- filename: amazon-codecatalyst-user-details-api-openapi.yml
  format: yaml
  label: Amazon CodeCatalyst User Details API
  slug: amazon-codecatalyst-user-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codecatalyst/openapi/amazon-codecatalyst-user-details-api-openapi.yml
consequence_counts:
  read: 18
  safety-critical: 2
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon CodeCatalyst Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/spaces/{spaceName}/projects/{projectName}/devEnvironments/{id}/session/{sessionId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/spaces/{spaceName}/projects/{projectName}/devEnvironments/{id}/stop
operation_count: 38
overview: 'Amazon CodeCatalyst exposes 38 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 18 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon CodeCatalyst
provider_slug: amazon-codecatalyst
slug: amazon-codecatalyst-agentic-access
source_filename: amazon-codecatalyst-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-codecatalyst-access-tokens-api-openapi.yml, openapi/amazon-codecatalyst-devenvironments-api-openapi.yml,\n  openapi/amazon-codecatalyst-operations-api-openapi.yml, openapi/amazon-codecatalyst-projects-api-openapi.yml,\n  openapi/amazon-codecatalyst-session-api-openapi.yml, openapi/amazon-codecatalyst-sourcerepositories-api-openapi.yml,\n  openapi/amazon-codecatalyst-spaces-api-openapi.yml, openapi/amazon-codecatalyst-user-details-api-openapi.yml,\n  openapi/amazon-codecatalyst-workflowruns-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    acting: 20\n    connected: 18\n  by_consequence:\n    write: 18\n    read: 18\n    safety-critical:\
  \ 2\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/accessTokens\n  method: put\n  operationId: CreateAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accessTokens\n  method: post\n  operationId: ListAccessTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accessTokens/{id}\n  method: delete\n  operationId: DeleteAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/spaces/{spaceName}/devEnvironments\n  method: post\n  operationId: ListDevEnvironments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{spaceName}/projects/{projectName}/devEnvironments\n  method: put\n  operationId: CreateDevEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/spaces/{spaceName}/projects/{projectName}/devEnvironments/{id}\n  method: get\n  operationId: GetDevEnvironment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{spaceName}/projects/{projectName}/devEnvironments/{id}\n  method: patch\n  operationId: UpdateDevEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/spaces/{spaceName}/projects/{projectName}/devEnvironments/{id}\n  method: delete\n  operationId: DeleteDevEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/spaces/{spaceName}/eventLogs\n  method: post\n  operationId: ListEventLogs\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{spaceName}/projects/{projectName}/devEnvironments/{id}/start\n  method: put\n  operationId: StartDevEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/spaces/{spaceName}/projects/{projectName}/devEnvironments/{id}/stop\n  method: put\n  operationId: StopDevEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/spaces/{spaceName}/projects/{projectName}/sourceRepositories/{sourceRepositoryName}/cloneUrls\n\
  \  method: get\n  operationId: GetSourceRepositoryCloneUrls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{spaceName}/projects/{projectName}/sourceRepositories/{sourceRepositoryName}/branches/{name}\n  method: put\n  operationId: CreateSourceRepositoryBranch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/spaces/{spaceName}/projects/{projectName}/sourceRepositories/{sourceRepositoryName}/branches\n  method: post\n  operationId: ListSourceRepositoryBranches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{spaceName}/projects/{projectName}/workflows/{id}\n\
  \  method: get\n  operationId: GetWorkflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{spaceName}/projects/{projectName}/workflows\n  method: post\n  operationId: ListWorkflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{spaceName}/subscription\n  method: get\n  operationId: GetSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{spaceName}/projects\n  method: put\n  operationId: CreateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/spaces/{spaceName}/projects\n  method: post\n  operationId: ListProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{spaceName}/projects/{name}\n  method: get\n  operationId: GetProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{spaceName}/projects/{name}\n  method: patch\n  operationId: UpdateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/spaces/{spaceName}/projects/{name}\n  method: delete\n  operationId: DeleteProject\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /session\n  method: get\n  operationId: VerifySession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{spaceName}/projects/{projectName}/devEnvironments/{devEnvironmentId}/sessions\n  method: post\n  operationId: ListDevEnvironmentSessions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/spaces/{spaceName}/projects/{projectName}/devEnvironments/{id}/session\n  method: put\n\
  \  operationId: StartDevEnvironmentSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/spaces/{spaceName}/projects/{projectName}/devEnvironments/{id}/session/{sessionId}\n  method: delete\n  operationId: StopDevEnvironmentSession\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/spaces/{spaceName}/projects/{projectName}/sourceRepositories/{name}\n  method: put\n  operationId: CreateSourceRepository\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/spaces/{spaceName}/projects/{projectName}/sourceRepositories/{name}\n  method: get\n  operationId: GetSourceRepository\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{spaceName}/projects/{projectName}/sourceRepositories/{name}\n  method: delete\n  operationId: DeleteSourceRepository\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/spaces/{spaceName}/projects/{projectName}/sourceRepositories\n  method: post\n  operationId:\
  \ ListSourceRepositories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{name}\n  method: get\n  operationId: GetSpace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{name}\n  method: patch\n  operationId: UpdateSpace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/spaces/{name}\n  method: delete\n  operationId: DeleteSpace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/spaces\n  method: post\n  operationId: ListSpaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /userDetails\n  method: get\n  operationId: GetUserDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{spaceName}/projects/{projectName}/workflowRuns\n  method: put\n  operationId: StartWorkflowRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/spaces/{spaceName}/projects/{projectName}/workflowRuns\n  method: post\n  operationId: ListWorkflowRuns\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{spaceName}/projects/{projectName}/workflowRuns/{id}\n  method: get\n  operationId: GetWorkflowRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amazon-codecatalyst/agentic-access/amazon-codecatalyst-agentic-access.yml
summary_line: 38 operations · 20 acting · 2 human-in-the-loop
tags:
- Amazon
- Amazon Web Services
- Developer Tools
- CI/CD
- Collaboration
- DevOps
- Version Control
---
