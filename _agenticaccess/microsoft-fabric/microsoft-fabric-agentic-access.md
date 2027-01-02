---
acting_count: 504
action_class_counts:
  acting: 504
  connected: 300
api_specs:
- filename: microsoft-fabric-fabriccapacities-api-openapi.yml
  format: yaml
  label: Microsoft Fabric Fabric Capacities API
  slug: microsoft-fabric-fabriccapacities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-fabric/openapi/microsoft-fabric-fabriccapacities-api-openapi.yml
- filename: microsoft-fabric-operations-api-openapi.yml
  format: yaml
  label: Microsoft Fabric Operations API
  slug: microsoft-fabric-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-fabric/openapi/microsoft-fabric-operations-api-openapi.yml
consequence_counts:
  physical: 16
  read: 300
  safety-critical: 54
  write: 434
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 54
kind: agentic-access
layout: agentic-access
method: generated
name: Microsoft Fabric Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /capacities/{capacityId}/delegatedTenantSettingOverrides/{tenantSettingName}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /capacities/{capacityId}/delegatedTenantSettingOverrides/{tenantSettingName}/update
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /gateways/{gatewayId}/shutdown
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/anomalyDetectors/{anomalyDetectorId}/updateDefinition
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/apacheAirflowJobs/{apacheAirflowJobId}/environment/stop?beta=true
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/apacheAirflowJobs/{apacheAirflowJobId}/updateDefinition
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/azureDatabricksStorages/{azureDatabricksStorageId}/updateDefinition
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/copyJobs/{copyJobId}/resetCopyJob
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/copyJobs/{copyJobId}/updateDefinition
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/cosmosDbDatabases/{cosmosDbDatabaseId}/updateDefinition
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/dataAgents/{dataAgentId}/staging/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/dataAgents/{dataAgentId}/updateDefinition
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/dataBuildToolJobs/{dataBuildToolJobId}/updateDefinition
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/dataPipelines/{dataPipelineId}/updateDefinition
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/dataflows/{dataflowId}/updateDefinition
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/digitalTwinBuilderFlows/{digitalTwinBuilderFlowId}/updateDefinition
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/encryption/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/environments/{environmentId}/updateDefinition
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/eventSchemaSets/{eventSchemaSetId}/updateDefinition
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/eventhouses/{eventhouseId}/updateDefinition
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/graphModels/{graphModelId}/updateDefinition
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/graphQLApis/{graphQLApiId}/updateDefinition
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/graphQuerySets/{graphQuerySetId}/updateDefinition
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/items/{itemId}/externalDataShares/{externalDataShareId}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/kqlDashboards/{kqlDashboardId}/updateDefinition
operation_count: 804
overview: 'Microsoft Fabric exposes 804 API operations that an AI agent could call, of which 504 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 300 read, 434 write, 16 physical, and 54 safety-critical.


  54 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Microsoft Fabric
provider_slug: microsoft-fabric
slug: microsoft-fabric-agentic-access
source_filename: microsoft-fabric-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/microsoft-fabric-activation-api-openapi.yml, openapi/microsoft-fabric-activations-api-openapi.yml,\n  openapi/microsoft-fabric-background-jobs-api-openapi.yml, openapi/microsoft-fabric-capacities-api-openapi.yml,\n  openapi/microsoft-fabric-capacitysettings-api-openapi.yml, openapi/microsoft-fabric-catalog-api-openapi.yml,\n  openapi/microsoft-fabric-compute-api-openapi.yml, openapi/microsoft-fabric-connections-api-openapi.yml,\n  openapi/microsoft-fabric-copilot-api-openapi.yml, openapi/microsoft-fabric-custompools-api-openapi.yml,\n  openapi/microsoft-fabric-datacollection-api-openapi.yml, openapi/microsoft-fabric-deploymentpipelines-api-openapi.yml,\n  openapi/microsoft-fabric-discovery-api-openapi.yml, openapi/microsoft-fabric-domains-api-openapi.yml,\n  openapi/microsoft-fabric-endpoint-api-openapi.yml, openapi/microsoft-fabric-environment-api-openapi.yml,\n  openapi/microsoft-fabric-externaldatasharesprovider-api-openapi.yml,\
  \ openapi/microsoft-fabric-externaldatasharesrecipient-api-openapi.yml,\n  openapi/microsoft-fabric-fabriccapacities-api-openapi.yml, openapi/microsoft-fabric-files-api-openapi.yml,\n  openapi/microsoft-fabric-folders-api-openapi.yml, openapi/microsoft-fabric-gateways-api-openapi.yml,\n  openapi/microsoft-fabric-git-api-openapi.yml, openapi/microsoft-fabric-items-api-openapi.yml,\n  openapi/microsoft-fabric-job-scheduler-api-openapi.yml, openapi/microsoft-fabric-labels-api-openapi.yml,\n  openapi/microsoft-fabric-livysessions-api-openapi.yml, openapi/microsoft-fabric-longrunningoperations-api-openapi.yml,\n  openapi/microsoft-fabric-managedprivateendpoints-api-openapi.yml, openapi/microsoft-fabric-materializedlakeviews-api-openapi.yml,\n  openapi/microsoft-fabric-mirroring-api-openapi.yml, openapi/microsoft-fabric-monitoring-api-openapi.yml,\n  openapi/microsoft-fabric-onelakedataaccesssecurity-api-openapi.yml, openapi/microsoft-fabric-onelakelifecyclepolicy-api-openapi.yml,\n  openapi/microsoft-fabric-onelakesettings-api-openapi.yml,\
  \ openapi/microsoft-fabric-onelakeshortcuts-api-openapi.yml,\n  openapi/microsoft-fabric-operations-api-openapi.yml, openapi/microsoft-fabric-policy-sets-api-openapi.yml,\n  openapi/microsoft-fabric-policyrules-api-openapi.yml, openapi/microsoft-fabric-poolactivations-api-openapi.yml,\n  openapi/microsoft-fabric-poolmanagement-api-openapi.yml, openapi/microsoft-fabric-published-api-openapi.yml,\n  openapi/microsoft-fabric-query-execution-api-openapi.yml, openapi/microsoft-fabric-recoverableitems-api-openapi.yml,\n  openapi/microsoft-fabric-refresh-api-openapi.yml, openapi/microsoft-fabric-requirements-api-openapi.yml,\n  openapi/microsoft-fabric-restorepoints-api-openapi.yml, openapi/microsoft-fabric-settings-api-openapi.yml,\n  openapi/microsoft-fabric-sharinglinks-api-openapi.yml, openapi/microsoft-fabric-sqlauditsettings-api-openapi.yml,\n  openapi/microsoft-fabric-sqlpools-api-openapi.yml, openapi/microsoft-fabric-staging-api-openapi.yml,\n  openapi/microsoft-fabric-surgeprotection-api-openapi.yml,\
  \ openapi/microsoft-fabric-tables-api-openapi.yml,\n  openapi/microsoft-fabric-tableshortcuts-api-openapi.yml, openapi/microsoft-fabric-tags-api-openapi.yml,\n  openapi/microsoft-fabric-tenants-api-openapi.yml, openapi/microsoft-fabric-topology-api-openapi.yml,\n  openapi/microsoft-fabric-upgrade-api-openapi.yml, openapi/microsoft-fabric-users-api-openapi.yml,\n  openapi/microsoft-fabric-workloads-api-openapi.yml, openapi/microsoft-fabric-workspaces-api-openapi.yml,\n  openapi/microsoft-fabric-workspacesettings-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 804\n  by_action_class:\n    acting: 504\n    connected: 300\n  by_consequence:\n    write: 434\n    read: 300\n    safety-critical: 54\n    physical: 16\n  human_in_the_loop_required:\
  \ 54\noperations:\n- path: /workspaces/{workspaceId}/policySets/{policySetId}/activate\n  method: post\n  operationId: Activation_Activate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/policySets/{policySetId}/deactivate\n  method: post\n  operationId: Activation_Deactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /capacities/{capacityId}/policySets/active\n  method: get\n  operationId: Activation_GetActiveForCapacity\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/reflexes/{reflexId}/queryActivations\n  method: post\n  operationId: Activations_QueryActivations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/copyJobs/{copyJobId}/jobs/execute/instances\n  method: get\n  operationId: BackgroundJobs_ListExecuteJobInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/copyJobs/{copyJobId}/jobs/execute/instances\n  method: post\n  operationId: BackgroundJobs_RunOnDemandExecute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/dataBuildToolJobs/{dataBuildToolJobId}/jobs/execute/instances\n  method: post\n  operationId: dataBuildToolJob_BackgroundJobs_RunOnDemandExecute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/dataBuildToolJobs/{dataBuildToolJobId}/jobs/execute/schedules\n  method: post\n  operationId: BackgroundJobs_ScheduleDataBuildToolJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/dataPipelines/{dataPipelineId}/jobs/execute/schedules\n  method: get\n  operationId: BackgroundJobs_ListExecuteSchedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/dataPipelines/{dataPipelineId}/jobs/execute/schedules\n  method: post\n  operationId: BackgroundJobs_ScheduleExecute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/dataPipelines/{dataPipelineId}/jobs/execute/schedules/{scheduleId}\n  method: get\n  operationId: BackgroundJobs_GetExecuteSchedule\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/dataPipelines/{dataPipelineId}/jobs/execute/schedules/{scheduleId}\n  method: patch\n  operationId: BackgroundJobs_UpdateExecuteSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/dataPipelines/{dataPipelineId}/jobs/execute/schedules/{scheduleId}\n  method: delete\n  operationId: BackgroundJobs_DeleteExecuteSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/dataPipelines/{dataPipelineId}/jobs/execute/instances\n  method: get\n  operationId: dataPipeline_BackgroundJobs_ListExecuteJobInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/dataPipelines/{dataPipelineId}/jobs/execute/instances\n  method: post\n  operationId: dataPipeline_BackgroundJobs_RunOnDemandExecute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/dataPipelines/{dataPipelineId}/jobs/execute/instances/{jobInstanceId}\n  method: get\n  operationId: BackgroundJobs_GetExecuteJobInstance\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/dataflows/{dataflowId}/jobs/execute/schedules\n  method: post\n  operationId: dataflow_BackgroundJobs_ScheduleExecute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/dataflows/{dataflowId}/jobs/applyChanges/schedules\n  method: post\n  operationId: BackgroundJobs_ScheduleApplyChanges\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/dataflows/{dataflowId}/jobs/execute/instances\n\
  \  method: post\n  operationId: dataflow_BackgroundJobs_RunOnDemandExecute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/dataflows/{dataflowId}/jobs/applyChanges/instances\n  method: post\n  operationId: BackgroundJobs_RunOnDemandApplyChanges\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/graphModels/{graphModelId}/jobs/refreshGraph/instances\n  method: post\n  operationId: BackgroundJobs_RunOnDemandRefreshGraph\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/lakehouses/{lakehouseId}/jobs/tableMaintenance/instances\n  method: post\n  operationId: BackgroundJobs_RunOnDemandTableMaintenance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/lakehouses/{lakehouseId}/jobs/refreshMaterializedLakeViews/schedules\n  method: post\n  operationId: BackgroundJobs_CreateRefreshMaterializedLakeViewsSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/lakehouses/{lakehouseId}/jobs/refreshMaterializedLakeViews/instances\n  method: post\n  operationId: BackgroundJobs_RunOnDemandRefreshMaterializedLakeViews\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/lakehouses/{lakehouseId}/jobs/refreshMaterializedLakeViews/schedules/{scheduleId}\n  method: patch\n  operationId: BackgroundJobs_UpdateRefreshMaterializedLakeViewsSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/lakehouses/{lakehouseId}/jobs/refreshMaterializedLakeViews/schedules/{scheduleId}\n  method: delete\n  operationId: BackgroundJobs_DeleteRefreshMaterializedLakeViewsSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/notebooks/{notebookId}/jobs/execute/instances?beta=false\n  method: post\n  operationId: BackgroundJobs_RunOnDemandNotebook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /workspaces/{workspaceId}/notebooks/{notebookId}/jobs/execute/instances/{jobInstanceId}?beta=true\n  method: get\n  operationId: BackgroundJobs_Get_Notebook_Job_Instance_(beta)\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/sparkJobDefinitions/{sparkJobDefinitionId}/jobs/sparkjob/instances\n  method: post\n  operationId: BackgroundJobs_RunOnDemandSparkJobDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /capacities\n  method: get\n  operationId: listCapacities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /capacities/{capacityId}\n  method: get\n  operationId: Capacities_GetCapacity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capacities/{capacityId}/overageConfiguration\n  method: get\n  operationId: Capacities_GetOverageConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capacities/{capacityId}/overageConfiguration\n  method: patch\n  operationId: Capacities_UpdateOverageConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /capacities/{capacityId}/spark/settings?beta=true\n  method: get\n  operationId: CapacitySettings_GetSparkSettings_(beta)\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capacities/{capacityId}/spark/settings?beta=true\n  method: patch\n  operationId: CapacitySettings_UpdateSparkSettings_(beta)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /catalog/search\n  method: post\n  operationId: Catalog_Search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/apacheAirflowJobs/{apacheAirflowJobId}/environment/compute?beta=true\n\
  \  method: get\n  operationId: Compute_Get_Apache_Airflow_Job_Compute_(beta)\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/apacheAirflowJobs/{apacheAirflowJobId}/environment/updateCompute?beta=true\n  method: post\n  operationId: Compute_Update_Apache_Airflow_Job_Compute_(beta)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections\n  method: get\n  operationId: listConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections\n  method: post\n  operationId: createConnection\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/{connectionId}\n  method: get\n  operationId: Connections_GetConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/{connectionId}\n  method: delete\n  operationId: Connections_DeleteConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/{connectionId}\n  method: patch\n  operationId: Connections_UpdateConnection\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/{connectionId}/roleAssignments\n  method: get\n  operationId: Connections_ListConnectionRoleAssignments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/{connectionId}/roleAssignments\n  method: post\n  operationId: Connections_AddConnectionRoleAssignment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/{connectionId}/roleAssignments/{connectionRoleAssignmentId}\n  method:\
  \ get\n  operationId: Connections_GetConnectionRoleAssignment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/{connectionId}/roleAssignments/{connectionRoleAssignmentId}\n  method: patch\n  operationId: Connections_UpdateConnectionRoleAssignment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/{connectionId}/roleAssignments/{connectionRoleAssignmentId}\n  method: delete\n  operationId: Connections_DeleteConnectionRoleAssignment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/{connectionId}/testConnection\n  method: post\n  operationId: Connections_TestConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/supportedConnectionTypes\n  method: get\n  operationId: Connections_ListSupportedConnectionTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/realTimeIntelligence/nltokql?beta=true\n  method: post\n  operationId: Copilot_NL_To_KQL_(beta)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/spark/pools\n  method: get\n  operationId: CustomPools_ListWorkspaceCustomPools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/spark/pools\n  method: post\n  operationId: CustomPools_CreateWorkspaceCustomPool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/spark/pools/{poolId}\n  method: get\n  operationId: CustomPools_GetWorkspaceCustomPool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/spark/pools/{poolId}\n  method: delete\n  operationId: CustomPools_DeleteWorkspaceCustomPool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/spark/pools/{poolId}\n  method: patch\n  operationId: CustomPools_UpdateWorkspaceCustomPool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /capacities/{capacityId}/spark/pools?beta=true\n  method: get\n  operationId: CustomPools_ListCapacityCustomPools_(beta)\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capacities/{capacityId}/spark/pools?beta=true\n  method: post\n  operationId: CustomPools_CreateCapacityCustomPool_(beta)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /capacities/{capacityId}/spark/pools/{poolId}?beta=true\n  method: get\n  operationId: CustomPools_GetCapacityCustomPool_(beta)\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capacities/{capacityId}/spark/pools/{poolId}?beta=true\n  method: delete\n  operationId: CustomPools_DeleteCapacityCustomPool_(beta)\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /capacities/{capacityId}/spark/pools/{poolId}?beta=true\n  method: patch\n  operationId: CustomPools_UpdateCapacityCustomPool_(beta)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/monitoringItems/{monitoringId}/enableDataCollection\n  method: post\n  operationId: DataCollection_Enable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/monitoringItems/{monitoringId}/disableDataCollection\n  method: post\n  operationId: DataCollection_Disable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /deploymentPipelines\n  method: get\n  operationId: DeploymentPipelines_ListDeploymentPipelines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deploymentPipelines\n  method: post\n  operationId: DeploymentPipelines_CreateDeploymentPipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deploymentPipelines/{deploymentPipelineId}\n  method: get\n  operationId: DeploymentPipelines_GetDeploymentPipeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deploymentPipelines/{deploymentPipelineId}\n  method: patch\n  operationId: DeploymentPipelines_UpdateDeploymentPipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deploymentPipelines/{deploymentPipelineId}\n\
  \  method: delete\n  operationId: DeploymentPipelines_DeleteDeploymentPipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deploymentPipelines/{deploymentPipelineId}/roleAssignments\n  method: get\n  operationId: DeploymentPipelines_ListDeploymentPipelineRoleAssignments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deploymentPipelines/{deploymentPipelineId}/roleAssignments\n  method: post\n  operationId: DeploymentPipelines_AddDeploymentPipelineRoleAssignment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deploymentPipelines/{deploymentPipelineId}/roleAssignments/{principalId}\n  method: delete\n  operationId: DeploymentPipelines_DeleteDeploymentPipelineRoleAssignment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deploymentPipelines/{deploymentPipelineId}/operations\n  method: get\n  operationId: DeploymentPipelines_ListDeploymentPipelineOperations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /deploymentPipelines/{deploymentPipelineId}/operations/{operationId}\n  method: get\n  operationId: DeploymentPipelines_GetDeploymentPipelineOperation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deploymentPipelines/{deploymentPipelineId}/stages\n  method: get\n  operationId: DeploymentPipelines_ListDeploymentPipelineStages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deploymentPipelines/{deploymentPipelineId}/stages/{stageId}\n  method: get\n  operationId: DeploymentPipelines_GetDeploymentPipelineStage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deploymentPipelines/{deploymentPipelineId}/stages/{stageId}\n  method: patch\n  operationId: DeploymentPipelines_UpdateDeploymentPipelineStage\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deploymentPipelines/{deploymentPipelineId}/stages/{stageId}/items\n  method: get\n  operationId: DeploymentPipelines_ListDeploymentPipelineStageItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deploymentPipelines/{deploymentPipelineId}/deploy\n  method: post\n  operationId: DeploymentPipelines_DeployStageContent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deploymentPipelines/{deploymentPipelineId}/stages/{stageId}/assignWorkspace\n  method: post\n  operationId: DeploymentPipelines_AssignWorkspaceToStage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (280 KB total) ---\n# Full source: https://artifacts.apis.io/microsoft-fabric/agentic-access/microsoft-fabric-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/microsoft-fabric/agentic-access/microsoft-fabric-agentic-access.yml
summary_line: 804 operations · 504 acting · 54 human-in-the-loop
tags:
- Data Analytics
- Data Engineering
- Data Platform
- Lakehouse
- Microsoft
---
