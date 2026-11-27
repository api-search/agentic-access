---
acting_count: 55
action_class_counts:
  acting: 55
  connected: 39
api_specs:
- filename: unqork-applications-api-openapi.yml
  format: yaml
  label: Unqork Applications API
  slug: unqork-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-applications-api-openapi.yml
- filename: unqork-authentication-api-openapi.yml
  format: yaml
  label: Unqork Authentication API
  slug: unqork-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-authentication-api-openapi.yml
- filename: unqork-credentials-api-openapi.yml
  format: yaml
  label: Unqork Credentials API
  slug: unqork-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-credentials-api-openapi.yml
- filename: unqork-data-collections-api-openapi.yml
  format: yaml
  label: Unqork Data Collections API
  slug: unqork-data-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-data-collections-api-openapi.yml
- filename: unqork-data-model-records-api-openapi.yml
  format: yaml
  label: Unqork Data Model Records API
  slug: unqork-data-model-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-data-model-records-api-openapi.yml
- filename: unqork-global-variables-api-openapi.yml
  format: yaml
  label: Unqork Global Variables API
  slug: unqork-global-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-global-variables-api-openapi.yml
- filename: unqork-groups-api-openapi.yml
  format: yaml
  label: Unqork Groups API
  slug: unqork-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-groups-api-openapi.yml
- filename: unqork-logs-api-openapi.yml
  format: yaml
  label: Unqork Logs API
  slug: unqork-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-logs-api-openapi.yml
- filename: unqork-modules-api-openapi.yml
  format: yaml
  label: Unqork Modules API
  slug: unqork-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-modules-api-openapi.yml
- filename: unqork-promotions-api-openapi.yml
  format: yaml
  label: Unqork Promotions API
  slug: unqork-promotions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-promotions-api-openapi.yml
- filename: unqork-query-api-openapi.yml
  format: yaml
  label: Unqork Query API
  slug: unqork-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-query-api-openapi.yml
- filename: unqork-revisions-api-openapi.yml
  format: yaml
  label: Unqork Revisions API
  slug: unqork-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-revisions-api-openapi.yml
- filename: unqork-search-configs-api-openapi.yml
  format: yaml
  label: Unqork Search Configs API
  slug: unqork-search-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-search-configs-api-openapi.yml
- filename: unqork-submissions-api-openapi.yml
  format: yaml
  label: Unqork Submissions API
  slug: unqork-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-submissions-api-openapi.yml
- filename: unqork-transforms-api-openapi.yml
  format: yaml
  label: Unqork Transforms API
  slug: unqork-transforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-transforms-api-openapi.yml
- filename: unqork-users-api-openapi.yml
  format: yaml
  label: Unqork Users API
  slug: unqork-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-users-api-openapi.yml
- filename: unqork-workflow-api-openapi.yml
  format: yaml
  label: Unqork Workflow API
  slug: unqork-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-workflow-api-openapi.yml
consequence_counts:
  read: 39
  safety-critical: 2
  write: 53
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Unqork Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /credentials/{clientId}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workflows/{workflowPath}/timerstart/{timerStartNodePath}/stop
operation_count: 94
overview: 'Unqork exposes 94 API operations that an AI agent could call, of which 55 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 39 read, 53 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Unqork
provider_slug: unqork
slug: unqork-agentic-access
source_filename: unqork-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/unqork-applications-api-openapi.yml, openapi/unqork-authentication-api-openapi.yml,\n  openapi/unqork-credentials-api-openapi.yml, openapi/unqork-data-collections-api-openapi.yml,\n  openapi/unqork-data-model-records-api-openapi.yml, openapi/unqork-global-variables-api-openapi.yml,\n  openapi/unqork-groups-api-openapi.yml, openapi/unqork-logs-api-openapi.yml, openapi/unqork-modules-api-openapi.yml,\n  openapi/unqork-promotions-api-openapi.yml, openapi/unqork-query-api-openapi.yml, openapi/unqork-revisions-api-openapi.yml,\n  openapi/unqork-search-configs-api-openapi.yml, openapi/unqork-submissions-api-openapi.yml,\n  openapi/unqork-transforms-api-openapi.yml, openapi/unqork-users-api-openapi.yml, openapi/unqork-workflow-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review\
  \ and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 94\n  by_action_class:\n    connected: 39\n    acting: 55\n  by_consequence:\n    read: 39\n    write: 53\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /applications/{applicationId}/{appType}/{resourceId}/isInApplication\n  method: get\n  operationId: isInApplication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/components/export\n  method: get\n  operationId: applicationsComponentsExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/submissionDataModel\n  method: get\n  operationId: applicationsSubmissionDataModel\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/dependencies\n  method: get\n  operationId: applicationsDependencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/dataModels/dependencies\n  method: get\n  operationId: applicationsDataModelsDependencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/modules\n  method: get\n  operationId: applicationModules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/unique\n  method: get\n  operationId: applicationsUniqueName\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/workspace\n  method: get\n  operationId: applicationsWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/restore\n  method: post\n  operationId: applicationsRestore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{applicationId}/connect\n  method: put\n  operationId: applicationsConnect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications\n  method: post\n  operationId: applicationsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications\n  method: get\n  operationId: applicationsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}\n  method: get\n  operationId: applicationsGetById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}\n  method: put\n  operationId: applicationsUpdate\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{applicationId}\n  method: delete\n  operationId: applicationsDeleteById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /referstring\n  method: post\n  operationId: generateReferString\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credentials\n  method: get\n\
  \  operationId: credentialsGetAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credentials\n  method: post\n  operationId: credentialsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credentials/{clientId}\n  method: put\n  operationId: credentialsUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credentials/{clientId}\n  method: delete\n  operationId: credentialsDeleteById\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credentials/{clientId}/revoke\n  method: put\n  operationId: credentialsRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /modules/{moduleId}/accessibleDataCollections\n  method: get\n  operationId: getDataCollectionList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataCollections/{collection}/import\n  method: post\n  operationId: importDataCollection\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /models/validateFromSchema\n  method: post\n  operationId: postModelsValidateFromSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /globalvars\n  method: get\n  operationId: promoteGlobalVariables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /globalvars\n  method: post\n  operationId: createGlobalVariable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /globalvars/{globalVariableId}\n  method: get\n  operationId: getGlobalVariable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /globalvars/{globalVariableId}\n  method: patch\n  operationId: updateGlobalVariable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /globalvars/{globalVariableId}\n  method: delete\n  operationId: deleteGlobalVariable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /groups\n  method: get\n  operationId: getGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups\n  method: post\n  operationId: createGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{groupName}\n  method: get\n  operationId: getGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{groupName}\n  method: put\n  operationId: updateGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{groupName}\n  method: delete\n  operationId: deleteGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /logs/audit-logs\n  method: get\n  operationId: listAuditLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules\n  method: get\n  operationId: getModules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleId}\n  method: get\n  operationId: getModule\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleId}/restore\n  method: post\n  operationId: restoreDeletedModule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleId}/execute\n  method: put\n  operationId: executeModule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleId}/api\n  method: get\n  operationId: apiProxySSEGet\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleId}/api\n  method: post\n  operationId: apiProxySSEPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleId}/api\n  method: put\n  operationId: apiProxySSEPut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleId}/api\n  method: patch\n  operationId: apiProxySSEPatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleId}/api\n  method: delete\n  operationId: apiProxySSEDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /promote/hosts\n  method: get\n  operationId: getPromotionHosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /promote/module\n  method: post\n  operationId: promoteModule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /promote/referenceData\n  method: post\n  operationId: promoteDataCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /promote/applicationByItems\n  method: post\n  operationId: promoteApplicationByItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /promote/style\n  method: post\n  operationId: promoteStyle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /promote/groups\n  method: post\n  operationId: promoteGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /promote/roles\n  method: post\n  operationId: promoteRoles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /searchConfigs/{queryId}/execute\n  method: post\n  operationId: postSearchConfigsByQueryIdExecute\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleId}/submissions/{submissionId}/revisions\n  method: get\n  operationId: getModuleSubmissionRevisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleId}/submissions/{submissionId}/revisions/{revisionId}\n  method: get\n  operationId: getModuleSubmissionRevision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{workflowId}/submissions/{submissionId}/revisions\n  method: get\n  operationId: getWorkflowSubmissionRevisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{workflowId}/submissions/{submissionId}/revisions/{revisionId}\n  method: get\n  operationId: getWorkflowSubmissionRevision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /searchConfigs/{queryId}/execute\n  method: post\n  operationId: postSearchConfigsByQueryIdExecute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleId}/submissions\n  method: get\n  operationId: getModuleSubmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleId}/submissions\n\
  \  method: post\n  operationId: createModuleSubmissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleId}/submissions\n  method: put\n  operationId: updateModuleSubmissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleId}/submissions\n  method: delete\n  operationId: deleteModuleSubmissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleId}/submissions/{submissionId}\n  method: get\n  operationId: getModuleSubmission\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleId}/submissions/{submissionId}\n  method: put\n  operationId: updateModuleSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleId}/submissions/{submissionId}\n  method: delete\n  operationId: deleteModuleSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleId}/submissions/{submissionId}/restore\n  method: post\n  operationId: restoreDeletedModuleSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/{workflowId}/submissions/{submissionId}/restore\n  method: post\n  operationId: restoreDeletedWorkflowSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /submissions\n  method: get\n  operationId: getAllSubmissions\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /submissions/merge/{submissionIds}\n  method: get\n  operationId: getMergedSubmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{workflowId}/submissions\n  method: get\n  operationId: getWorkflowSubmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{workflowId}/submissions\n  method: delete\n  operationId: deleteWorkflowSubmissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /workflows/{workflowId}/submissions/{submissionId}\n  method: get\n  operationId: getWorkflowSubmission\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{workflowId}/submissions/{submissionId}\n  method: delete\n  operationId: deleteWorkflowSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/{workflowId}/submissions/{submissionId}\n  method: put\n  operationId: updateWorkflowSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /modules/{moduleId}/transforms\n  method: get\n  operationId: getTransforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleId}/transforms\n  method: post\n  operationId: createTransform\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleId}/transforms/{transformName}\n  method: get\n  operationId: getTransform\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modules/{moduleId}/transforms/{transformName}\n  method: put\n  operationId: updateTransform\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modules/{moduleId}/transforms/{transformName}\n  method: delete\n  operationId: deleteTransform\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users\n  method: get\n  operationId: getUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: post\n  operationId: createUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}\n  method: put\n  operationId: updateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}\n  method: delete\n  operationId: deleteUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}/passwordStatus\n  method: get\n  operationId: getUserPasswordStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{workflowPath}/timerstart\n  method: get\n  operationId: listTimerStartNodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{workflowPath}/timedEvents/{submissionId}\n  method: get\n  operationId: listTimedEventsBySubmissionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{workflowPath}/timerstart/{timerStartNodePath}/start\n  method: post\n  operationId: startTimerStartNode\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/{workflowPath}/timerstart/{timerStartNodePath}/stop\n  method: post\n  operationId: stopTimerStartNode\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /workflows/{workflowPath}/timerstart/{timerStartNodePath}/run-once\n  method: post\n  operationId: runTimerStartNodeOnce\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflow-execute/{workflowPath}\n  method: post\n  operationId: createWorkflowSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflow-execute/{workflowPath}/{stepPath}\n  method: post\n  operationId: createWorkflowSubmissionFromStep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflow-execute/{workflowPath}/resume/{resumePathName}/submission/{submissionId}\n  method: post\n  operationId: resumeWorkflow\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflow/{workflowPath}/handoff\n  method: put\n  operationId: handoffSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/{workflowId}/restore\n  method: post\n  operationId: restoreDeletedWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/unqork/agentic-access/unqork-agentic-access.yml
summary_line: 94 operations · 55 acting · 2 human-in-the-loop
tags:
- Company
- No-Code
- Low-Code
- Application Development
- Enterprise Software
- Platform-as-a-Service
- Workflows
- Financial Services
- Insurance
- Government
- Application Modernization
---
