---
acting_count: 60
action_class_counts:
  acting: 60
  connected: 68
api_specs:
- filename: shardflux-dev-billing-api-openapi.yml
  format: yaml
  label: Shardflux Billing API
  slug: shardflux-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-billing-api-openapi.yml
- filename: shardflux-dev-browser-profiles-api-openapi.yml
  format: yaml
  label: Shardflux Browser profiles API
  slug: shardflux-dev-browser-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-browser-profiles-api-openapi.yml
- filename: shardflux-dev-client-versions-api-openapi.yml
  format: yaml
  label: Shardflux Client versions API
  slug: shardflux-dev-client-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-client-versions-api-openapi.yml
- filename: shardflux-dev-egress-policy-api-openapi.yml
  format: yaml
  label: Shardflux Egress policy API
  slug: shardflux-dev-egress-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-egress-policy-api-openapi.yml
- filename: shardflux-dev-entitlements-api-openapi.yml
  format: yaml
  label: Shardflux Entitlements API
  slug: shardflux-dev-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-entitlements-api-openapi.yml
- filename: shardflux-dev-feedback-api-openapi.yml
  format: yaml
  label: Shardflux Feedback API
  slug: shardflux-dev-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-feedback-api-openapi.yml
- filename: shardflux-dev-operations-api-openapi.yml
  format: yaml
  label: Shardflux Operations API
  slug: shardflux-dev-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-operations-api-openapi.yml
- filename: shardflux-dev-organizations-api-openapi.yml
  format: yaml
  label: Shardflux Organizations API
  slug: shardflux-dev-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-organizations-api-openapi.yml
- filename: shardflux-dev-principal-api-openapi.yml
  format: yaml
  label: Shardflux Principal API
  slug: shardflux-dev-principal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-principal-api-openapi.yml
- filename: shardflux-dev-projects-api-openapi.yml
  format: yaml
  label: Shardflux Projects API
  slug: shardflux-dev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-projects-api-openapi.yml
- filename: shardflux-dev-secrets-api-openapi.yml
  format: yaml
  label: Shardflux Secrets API
  slug: shardflux-dev-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-secrets-api-openapi.yml
- filename: shardflux-dev-template-builds-api-openapi.yml
  format: yaml
  label: Shardflux Template builds API
  slug: shardflux-dev-template-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-template-builds-api-openapi.yml
- filename: shardflux-dev-template-drafts-api-openapi.yml
  format: yaml
  label: Shardflux Template drafts API
  slug: shardflux-dev-template-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-template-drafts-api-openapi.yml
- filename: shardflux-dev-templates-api-openapi.yml
  format: yaml
  label: Shardflux Templates API
  slug: shardflux-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-templates-api-openapi.yml
- filename: shardflux-dev-tool-tokens-api-openapi.yml
  format: yaml
  label: Shardflux Tool tokens API
  slug: shardflux-dev-tool-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-tool-tokens-api-openapi.yml
- filename: shardflux-dev-usage-and-spend-api-openapi.yml
  format: yaml
  label: Shardflux Usage and spend API
  slug: shardflux-dev-usage-and-spend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-usage-and-spend-api-openapi.yml
- filename: shardflux-dev-volumes-api-openapi.yml
  format: yaml
  label: Shardflux Volumes API
  slug: shardflux-dev-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-volumes-api-openapi.yml
- filename: shardflux-dev-workspaces-api-openapi.yml
  format: yaml
  label: Shardflux Workspaces API
  slug: shardflux-dev-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-workspaces-api-openapi.yml
consequence_counts:
  physical: 1
  read: 68
  safety-critical: 5
  write: 54
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: Shardflux Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/secrets/{secret_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/workspaces/{workspace_id}/egress-policy
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/workspaces/{workspace_id}/egress-policy
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/workspaces/{workspace_id}/ports/{port}/callback
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/workspaces/{workspace_id}/reset
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/feedback
operation_count: 128
overview: 'Shardflux exposes 128 API operations that an AI agent could call, of which 60 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 68 read, 54 write, 1 physical, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Shardflux
provider_slug: shardflux-dev
slug: shardflux-dev-agentic-access
source_filename: shardflux-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/shardflux-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 128\n  by_action_class:\n    connected: 68\n    acting: 60\n  by_consequence:\n    read: 68\n    write: 54\n    safety-critical: 5\n    physical: 1\n  human_in_the_loop_required: 5\noperations:\n- path: /v1/client-versions\n  method: get\n  operationId: getV1ClientVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: getV1Me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/organizations\n  method: get\n  operationId: getV1Organizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}\n  method: get\n  operationId: getV1OrganizationsOrganizationId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/projects\n  method: get\n  operationId: getV1OrganizationsOrganizationIdProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}\n  method: get\n  operationId: getV1ProjectsProjectId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/projects/{project_id}/retention\n  method: get\n  operationId: getV1ProjectsProjectIdRetention\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/retention\n  method: put\n  operationId: putV1ProjectsProjectIdRetention\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/open\n  method: post\n  operationId: postV1WorkspacesOpen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/workspaces\n  method: get\n  operationId: getV1Workspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/workspaces\n  method: get\n  operationId: getV1OrganizationsOrganizationIdWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}\n  method: get\n  operationId: getV1WorkspacesWorkspaceId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}\n  method: delete\n  operationId: deleteV1WorkspacesWorkspaceId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/inputs\n  method: get\n  operationId: getV1WorkspacesWorkspaceIdInputs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/labels\n  method: put\n  operationId: putV1WorkspacesWorkspaceIdLabels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/retention\n  method: put\n  operationId: putV1WorkspacesWorkspaceIdRetention\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/idle-policy\n  method: put\n  operationId: putV1WorkspacesWorkspaceIdIdlePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/computer-use\n  method: put\n  operationId: putV1WorkspacesWorkspaceIdComputerUse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/suspend\n  method:\
  \ post\n  operationId: postV1WorkspacesWorkspaceIdSuspend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/resume\n  method: post\n  operationId: postV1WorkspacesWorkspaceIdResume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/snapshot\n  method: post\n  operationId: postV1WorkspacesWorkspaceIdSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/upgrade\n  method: post\n  operationId: postV1WorkspacesWorkspaceIdUpgrade\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/caps\n  method: patch\n  operationId: patchV1WorkspacesWorkspaceIdCaps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/suspend-when-idle\n  method: post\n  operationId: postV1WorkspacesWorkspaceIdSuspendWhenIdle\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/suspend-when-idle\n  method: delete\n  operationId: deleteV1WorkspacesWorkspaceIdSuspendWhenIdle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/fork\n  method: post\n  operationId: postV1WorkspacesWorkspaceIdFork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/close\n  method: post\n  operationId: postV1WorkspacesWorkspaceIdClose\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/reset\n  method: post\n  operationId: postV1WorkspacesWorkspaceIdReset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/workspaces/{workspace_id}/save-as-template\n  method: post\n  operationId: postV1WorkspacesWorkspaceIdSaveAsTemplate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/{operation_id}\n  method: get\n  operationId: getV1OperationsOperationId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/{operation_id}/progress\n  method: get\n  operationId: getV1OperationsOperationIdProgress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/{operation_id}/cancel\n  method: post\n  operationId: postV1OperationsOperationIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/operations\n  method: get\n  operationId: getV1WorkspacesWorkspaceIdOperations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/tool-tokens\n  method: post\n  operationId: postV1WorkspacesWorkspaceIdToolTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/agent-sessions\n  method: get\n  operationId: getV1WorkspacesWorkspaceIdAgentSessions\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/entitlements\n  method: get\n  operationId: getV1OrganizationsOrganizationIdEntitlements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/ports/{port}\n  method: put\n  operationId: putV1WorkspacesWorkspaceIdPortsPort\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/ports/{port}\n  method: delete\n  operationId: deleteV1WorkspacesWorkspaceIdPortsPort\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/ports\n  method: get\n  operationId: getV1WorkspacesWorkspaceIdPorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/ports/{port}/tokens\n  method: post\n  operationId: postV1WorkspacesWorkspaceIdPortsPortTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/ports/{port}/links\n  method: post\n  operationId: postV1WorkspacesWorkspaceIdPortsPortLinks\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/ports/{port}/callback\n  method: post\n  operationId: postV1WorkspacesWorkspaceIdPortsPortCallback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/ports/{port}/callback\n  method: delete\n  operationId: deleteV1WorkspacesWorkspaceIdPortsPortCallback\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n\
  \      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/projects/{project_id}/volumes\n  method: get\n  operationId: getV1ProjectsProjectIdVolumes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/volumes\n  method: post\n  operationId: postV1ProjectsProjectIdVolumes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/volumes/open\n  method: post\n  operationId: postV1ProjectsProjectIdVolumesOpen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/volumes/{volume_id}\n  method: get\n  operationId: getV1ProjectsProjectIdVolumesVolumeId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/volumes/{volume_id}\n  method: delete\n  operationId: deleteV1ProjectsProjectIdVolumesVolumeId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/volumes/{volume_id}/attachments\n  method: get\n  operationId: getV1ProjectsProjectIdVolumesVolumeIdAttachments\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/volumes\n  method: get\n  operationId: getV1WorkspacesWorkspaceIdVolumes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/volumes\n  method: post\n  operationId: postV1WorkspacesWorkspaceIdVolumes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/volumes/{volume_id}\n  method: delete\n  operationId: deleteV1WorkspacesWorkspaceIdVolumesVolumeId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organization_id}/templates\n  method: get\n  operationId: getV1OrganizationsOrganizationIdTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/templates/{slug}\n  method: get\n  operationId: getV1OrganizationsOrganizationIdTemplatesSlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/templates\n  method: get\n  operationId: getV1Templates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/templates/{slug}\n  method: get\n  operationId: getV1TemplatesSlug\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/templates/{slug}/computer-use\n  method: put\n  operationId: putV1OrganizationsOrganizationIdTemplatesSlugComputerUse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/templates/{slug}/computer-use\n  method: put\n  operationId: putV1TemplatesSlugComputerUse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organization_id}/template-builds\n\
  \  method: get\n  operationId: getV1OrganizationsOrganizationIdTemplateBuilds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/template-builds\n  method: post\n  operationId: postV1OrganizationsOrganizationIdTemplateBuilds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organization_id}/template-builds/{build_id}\n  method: get\n  operationId: getV1OrganizationsOrganizationIdTemplateBuildsBuildId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/template-builds/{build_id}/cancel\n\
  \  method: post\n  operationId: postV1OrganizationsOrganizationIdTemplateBuildsBuildIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organization_id}/template-builds/{build_id}/log-url\n  method: get\n  operationId: getV1OrganizationsOrganizationIdTemplateBuildsBuildIdLogUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/template-uploads\n  method: post\n  operationId: postV1OrganizationsOrganizationIdTemplateUploads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/template-uploads\n  method: post\n  operationId: postV1TemplateUploads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organization_id}/template-packages\n  method: get\n  operationId: getV1OrganizationsOrganizationIdTemplatePackages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/template-packages/{ecosystem}/{name}\n  method: get\n  operationId: getV1OrganizationsOrganizationIdTemplatePackagesEcosystemName\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/template-packages\n  method: get\n  operationId: getV1TemplatePackages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/template-packages/{ecosystem}/{name}\n  method: get\n  operationId: getV1TemplatePackagesEcosystemName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/template-languages\n  method: get\n  operationId: getV1OrganizationsOrganizationIdTemplateLanguages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/template-languages\n  method: get\n  operationId: getV1TemplateLanguages\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/template-builder-availability\n  method: get\n  operationId: getV1OrganizationsOrganizationIdTemplateBuilderAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/templates/{slug}/draft\n  method: get\n  operationId: getV1OrganizationsOrganizationIdTemplatesSlugDraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/templates/{slug}/draft\n  method: post\n  operationId: postV1OrganizationsOrganizationIdTemplatesSlugDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organization_id}/templates/{slug}/draft\n  method: delete\n  operationId: deleteV1OrganizationsOrganizationIdTemplatesSlugDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/templates/{slug}/draft\n  method: get\n  operationId: getV1TemplatesSlugDraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/templates/{slug}/draft\n  method: post\n  operationId: postV1TemplatesSlugDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/templates/{slug}/draft\n  method: delete\n  operationId: deleteV1TemplatesSlugDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organization_id}/templates/{slug}/draft/states\n  method: get\n  operationId: getV1OrganizationsOrganizationIdTemplatesSlugDraftStates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/templates/{slug}/draft/states\n  method: post\n  operationId: postV1OrganizationsOrganizationIdTemplatesSlugDraftStates\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/templates/{slug}/draft/states\n  method: get\n  operationId: getV1TemplatesSlugDraftStates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/templates/{slug}/draft/states\n  method: post\n  operationId: postV1TemplatesSlugDraftStates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organization_id}/templates/{slug}/draft/test-instances\n  method:\
  \ get\n  operationId: getV1OrganizationsOrganizationIdTemplatesSlugDraftTestInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/templates/{slug}/draft/test-instances\n  method: post\n  operationId: postV1OrganizationsOrganizationIdTemplatesSlugDraftTestInstances\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/templates/{slug}/draft/test-instances\n  method: get\n  operationId: getV1TemplatesSlugDraftTestInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/templates/{slug}/draft/test-instances\n\
  \  method: post\n  operationId: postV1TemplatesSlugDraftTestInstances\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organization_id}/templates/{slug}/draft/publish\n  method: post\n  operationId: postV1OrganizationsOrganizationIdTemplatesSlugDraftPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/templates/{slug}/draft/publish\n  method: post\n  operationId: postV1TemplatesSlugDraftPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organization_id}/templates/{slug}/versions/{version}/test-instances\n  method: post\n  operationId: postV1OrganizationsOrganizationIdTemplatesSlugVersionsVersionTestInstances\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/templates/{slug}/versions/{version}/test-instances\n  method: post\n  operationId: postV1TemplatesSlugVersionsVersionTestInstances\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organization_id}/templates/{slug}/versions/{version}/files\n  method: get\n  operationId: getV1OrganizationsOrganizationIdTemplatesSlugVersionsVersionFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/templates/{slug}/versions/{version}/files\n  method: get\n  operationId: getV1TemplatesSlugVersionsVersionFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/templates/{slug}/versions/{version}/files/entry\n  method: get\n  operationId: getV1OrganizationsOrganizationIdTemplatesSlugVersionsVersionFilesEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/templates/{slug}/versions/{version}/files/entry\n  method: get\n  operationId: getV1TemplatesSlugVersionsVersionFilesEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/templates/{slug}/diff\n  method: get\n  operationId: getV1OrganizationsOrganizationIdTemplatesSlugDiff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/templates/{slug}/diff\n  method: get\n  operationId: getV1TemplatesSlugDiff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/templates/{slug}/versions/{version}/recipe\n  method: get\n  operationId: getV1OrganizationsOrganizationIdTemplatesSlugVersionsVersionRecipe\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/templates/{slug}/versions/{version}/recipe\n  method: get\n  operationId: getV1TemplatesSlugVersionsVersionRecipe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/browser-profiles\n  method: get\n  operationId: getV1BrowserProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (40 KB total) ---\n# Full source: https://artifacts.apis.io/shardflux-dev/agentic-access/shardflux-dev-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/shardflux-dev/agentic-access/shardflux-dev-agentic-access.yml
summary_line: 128 operations · 60 acting · 5 human-in-the-loop
tags:
- Serverless Compute
- AI Agents
- GPU Rendering
- Developer Tools
- Cloud Infrastructure
---
