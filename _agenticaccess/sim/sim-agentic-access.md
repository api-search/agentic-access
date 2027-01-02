---
acting_count: 213
action_class_counts:
  acting: 213
  connected: 158
api_specs:
- filename: sim-access-grants-api-openapi.yml
  format: yaml
  label: Sim Access Grants API
  slug: sim-access-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-access-grants-api-openapi.yml
- filename: sim-access-requests-api-openapi.yml
  format: yaml
  label: Sim Access Requests API
  slug: sim-access-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-access-requests-api-openapi.yml
- filename: sim-audit-logs-api-openapi.yml
  format: yaml
  label: Sim Audit Logs API
  slug: sim-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-audit-logs-api-openapi.yml
- filename: sim-billing-api-openapi.yml
  format: yaml
  label: Sim Billing API
  slug: sim-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-billing-api-openapi.yml
- filename: sim-catalog-api-openapi.yml
  format: yaml
  label: Sim Catalog API
  slug: sim-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-catalog-api-openapi.yml
- filename: sim-credentials-api-openapi.yml
  format: yaml
  label: Sim Credentials API
  slug: sim-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-credentials-api-openapi.yml
- filename: sim-custom-tools-api-openapi.yml
  format: yaml
  label: Sim Custom Tools API
  slug: sim-custom-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-custom-tools-api-openapi.yml
- filename: sim-files-api-openapi.yml
  format: yaml
  label: Sim Files API
  slug: sim-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-files-api-openapi.yml
- filename: sim-knowledge-bases-api-openapi.yml
  format: yaml
  label: Sim Knowledge Bases API
  slug: sim-knowledge-bases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-knowledge-bases-api-openapi.yml
- filename: sim-logs-api-openapi.yml
  format: yaml
  label: Sim Logs API
  slug: sim-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-logs-api-openapi.yml
- filename: sim-mcp-servers-api-openapi.yml
  format: yaml
  label: Sim MCP Servers API
  slug: sim-mcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-mcp-servers-api-openapi.yml
- filename: sim-meta-api-openapi.yml
  format: yaml
  label: Sim Meta API
  slug: sim-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-meta-api-openapi.yml
- filename: sim-organizations-api-openapi.yml
  format: yaml
  label: Sim Organizations API
  slug: sim-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-organizations-api-openapi.yml
- filename: sim-permission-groups-api-openapi.yml
  format: yaml
  label: Sim Permission Groups API
  slug: sim-permission-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-permission-groups-api-openapi.yml
- filename: sim-sandboxes-api-openapi.yml
  format: yaml
  label: Sim Sandboxes API
  slug: sim-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-sandboxes-api-openapi.yml
- filename: sim-secrets-api-openapi.yml
  format: yaml
  label: Sim Secrets API
  slug: sim-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-secrets-api-openapi.yml
- filename: sim-skills-api-openapi.yml
  format: yaml
  label: Sim Skills API
  slug: sim-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-skills-api-openapi.yml
- filename: sim-tables-api-openapi.yml
  format: yaml
  label: Sim Tables API
  slug: sim-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-tables-api-openapi.yml
- filename: sim-workflow-runs-api-openapi.yml
  format: yaml
  label: Sim Workflow Runs API
  slug: sim-workflow-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-workflow-runs-api-openapi.yml
- filename: sim-workflows-api-openapi.yml
  format: yaml
  label: Sim Workflows API
  slug: sim-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-workflows-api-openapi.yml
- filename: sim-workspace-sync-api-openapi.yml
  format: yaml
  label: Sim Workspace Sync API
  slug: sim-workspace-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-workspace-sync-api-openapi.yml
- filename: sim-workspaces-api-openapi.yml
  format: yaml
  label: Sim Workspaces API
  slug: sim-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-workspaces-api-openapi.yml
consequence_counts:
  physical: 6
  read: 158
  safety-critical: 6
  write: 201
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: Sim Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/v2/files/{fileId}/share
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/v2/knowledge/{knowledgeBaseId}/documents
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v2/organizations/{organizationId}/invitations/{invitationId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v2/skills/{skillId}/editors
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v2/tables/{tableId}/dispatches
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v2/tables/{tableId}/dispatches/{dispatchId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v2/workflow-mcp-servers/{serverId}/tools
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v2/workflows/{workflowId}/deploy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v2/workflows/{workflowId}/deploy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v2/workflows/{workflowId}/deployment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v2/workflows/{workflowId}/deployments/chat
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v2/workflows/{workflowId}/deployments/chat
operation_count: 371
overview: 'Sim exposes 371 API operations that an AI agent could call, of which 213 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 158 read, 201 write, 6 physical, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sim
provider_slug: sim
slug: sim-agentic-access
source_filename: sim-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/sim-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 371\n  by_action_class:\n    connected: 158\n    acting: 213\n  by_consequence:\n    read: 158\n    write: 201\n    physical: 6\n    safety-critical: 6\n  human_in_the_loop_required: 6\noperations:\n- path: /api/v2/workflows\n  method: get\n  operationId: listWorkflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workflows\n  method: post\n  operationId: createWorkflowV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/state\n  method: get\n  operationId: getWorkflowState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workflows/{workflowId}/state\n  method: put\n  operationId: replaceWorkflowState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/outline\n  method: get\n  operationId: getWorkflowOutline\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workflows/{workflowId}/operations\n  method: post\n  operationId: applyWorkflowOperations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/variables\n  method: patch\n  operationId: applyWorkflowVariables\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/duplicate\n\
  \  method: post\n  operationId: duplicateWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/restore\n  method: post\n  operationId: restoreWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/move\n  method: post\n  operationId: moveWorkflows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}\n  method: get\n  operationId: getWorkflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workflows/{workflowId}\n  method: patch\n  operationId: updateWorkflowV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}\n  method: delete\n  operationId: deleteWorkflowV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/versions\n  method: get\n  operationId: listWorkflowVersionsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workflows/{workflowId}/versions/compare\n  method: get\n  operationId: compareWorkflowVersionsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workflows/{workflowId}/versions/{version}\n  method: get\n  operationId: getWorkflowVersionV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/v2/workflows/{workflowId}/versions/{version}\n  method: patch\n  operationId: updateWorkflowVersionV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/versions/{version}/activate\n  method: post\n  operationId: activateWorkflowVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/versions/{version}/revert\n  method: post\n  operationId: revertWorkflowVersion\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/deployment\n  method: get\n  operationId: getWorkflowDeployment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workflows/{workflowId}/deployment\n  method: patch\n  operationId: updateWorkflowPublicApi\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/triggers\n  method: get\n  operationId: listWorkflowTriggers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workflows/{workflowId}/triggers/{blockId}\n  method: patch\n  operationId: updateWorkflowTrigger\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/schedules\n  method: get\n  operationId: listWorkspaceSchedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v2/workflows/{workflowId}/deploy\n  method: post\n  operationId: deployWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/deploy\n  method: delete\n  operationId: undeployWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/rollback\n  method: post\n  operationId:\
  \ rollbackWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/export\n  method: get\n  operationId: exportWorkflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workflows/import\n  method: post\n  operationId: importWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/chat-deployments\n\
  \  method: get\n  operationId: listChatDeployments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workflows/{workflowId}/deployments/chat\n  method: get\n  operationId: getWorkflowChatDeployment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workflows/{workflowId}/deployments/chat\n  method: put\n  operationId: replaceWorkflowChatDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v2/workflows/{workflowId}/deployments/chat\n  method: delete\n  operationId: deleteWorkflowChatDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/execute\n  method: post\n  operationId: executeWorkflowV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/runs\n  method: get\n  operationId: listWorkflowRunsV2\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workflows/runs/paused\n  method: get\n  operationId: listPausedWorkflowRunsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workflows/{workflowId}/runs/{runId}\n  method: get\n  operationId: getWorkflowRunV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workflows/{workflowId}/runs/{runId}/files/{fileId}\n  method: get\n  operationId: downloadWorkflowRunFileV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workflows/{workflowId}/runs/{runId}/resume\n\
  \  method: post\n  operationId: resumeWorkflowRunV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/runs/{runId}/cancel\n  method: post\n  operationId: cancelRunV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/folders\n  method: get\n  operationId: listWorkflowsFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v2/workflows/folders\n  method: post\n  operationId: createWorkflowsFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/folders\n  method: patch\n  operationId: relocateWorkflowsFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/folders\n  method: delete\n  operationId: deleteWorkflowsFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/source\n  method: get\n  operationId: getWorkflowSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workflows/{workflowId}/source\n  method: post\n  operationId: applyWorkflowSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/{workflowId}/source/plan\n  method: post\n  operationId: planWorkflowSource\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workspaces/{workspaceId}/workflows/source\n  method: post\n  operationId: createWorkflowFromSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workspaces/{workspaceId}/workflows/source/resources\n  method: get\n  operationId: getSourceResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v2/workspaces/{workspaceId}/fork/preview\n  method: post\n  operationId: previewWorkspaceFork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workspaces/{workspaceId}/fork\n  method: post\n  operationId: forkWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workspaces/{workspaceId}/fork/push/preview\n  method: post\n  operationId: previewWorkspacePush\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workspaces/{workspaceId}/fork/push\n\
  \  method: post\n  operationId: pushWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workspaces/{workspaceId}/fork/pull/preview\n  method: post\n  operationId: previewWorkspacePull\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workspaces/{workspaceId}/fork/pull\n  method: post\n  operationId: pullWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v2/workspaces/{workspaceId}/fork/availability\n  method: get\n  operationId: getWorkspaceForkAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workspaces/{workspaceId}/fork/lineage\n  method: get\n  operationId: getWorkspaceForkLineage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workspaces/{workspaceId}/fork/children\n  method: get\n  operationId: listWorkspaceForkChildren\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workspaces/{workspaceId}/fork/resources\n  method: get\n  operationId: listWorkspaceForkResources\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workspaces/{workspaceId}/fork/mappings\n  method: get\n  operationId: getWorkspaceForkMappings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workspaces/{workspaceId}/fork/mappings\n  method: put\n  operationId: updateWorkspaceForkMappings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workspaces/{workspaceId}/fork/rollback\n  method: post\n  operationId: rollbackWorkspaceFork\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workspaces/{workspaceId}/fork/unlink\n  method: post\n  operationId: unlinkWorkspaceFork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workspaces/{workspaceId}/fork/exclusions\n  method: put\n  operationId: updateWorkspaceForkExclusions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workflows/import/preview\n  method: post\n  operationId: previewWorkflowImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/selectors/list\n  method: post\n  operationId: listSelector\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/selectors/get\n  method: post\n  operationId: getSelector\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v2/workspaces/{workspaceId}/operations/{operationId}\n  method: get\n  operationId: getWorkspaceOperation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workspaces/{workspaceId}/operations\n  method: get\n  operationId: listWorkspaceOperations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workspaces/{workspaceId}/source\n  method: get\n  operationId: getWorkspaceSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workspaces/{workspaceId}/source\n  method: post\n  operationId: applyWorkspaceSource\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workspaces/{workspaceId}/source/plan\n  method: post\n  operationId: planWorkspaceSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/workspaces/{workspaceId}/source/blobs/missing\n  method: post\n  operationId: findMissingWorkspaceSourceBlobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/workspaces/{workspaceId}/source/blobs\n\
  \  method: post\n  operationId: stageWorkspaceSourceBlobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/logs\n  method: get\n  operationId: listLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/logs/{runId}\n  method: get\n  operationId: getLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/logs/stats\n  method: get\n  operationId: getLogStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/files\n  method: get\n  operationId: listFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/files\n  method: post\n  operationId: createFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/files/uploads\n  method: post\n  operationId: createFileUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/files/uploads/{uploadId}\n  method: get\n  operationId: getFileUpload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/files/uploads/{uploadId}\n  method: delete\n  operationId: abortFileUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/files/uploads/{uploadId}/parts\n  method: post\n  operationId: createFileUploadPartUrls\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/files/uploads/{uploadId}/complete\n  method: post\n  operationId: completeFileUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/files/{fileId}/text\n  method: get\n  operationId: readFileText\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/files/{fileId}/versions\n  method: get\n  operationId: listFileVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/files/{fileId}/versions/{version}\n  method: get\n  operationId: getFileVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/files/{fileId}/versions/{version}\n  method: delete\n  operationId: deleteFileVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/files/{fileId}/versions/{version}/text\n  method: get\n  operationId: readFileVersionText\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v2/files/{fileId}/versions/{version}/content\n  method: get\n  operationId: downloadFileVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/files/{fileId}/versions/{version}/revert\n  method: post\n  operationId: revertFileVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/files/bulk-download\n  method: get\n  operationId: bulkDownloadFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v2/files/{fileId}/unzip\n  method: post\n  operationId: unzipFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/files/{fileId}\n  method: get\n  operationId: downloadFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/files/{fileId}\n  method: delete\n  operationId: deleteFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v2/files/{fileId}\n  method: patch\n  operationId: renameFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/files/{fileId}/restore\n  method: post\n  operationId: restoreFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - api:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/files/{fileId}/metadata\n  method: get\n  operationId: getFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api:read\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (124 KB total) ---\n# Full source: https://artifacts.apis.io/sim/agentic-access/sim-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/sim/agentic-access/sim-agentic-access.yml
summary_line: 371 operations · 213 acting · 6 human-in-the-loop
tags:
- Company
- AI Agents
- Workflow Automation
- Open Source
- MCP
- LLM
- Integration
- Knowledge Base
- Low-Code
---
