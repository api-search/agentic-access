---
acting_count: 30
action_class_counts:
  acting: 30
  connected: 48
api_specs:
- filename: cloudbees-io-component-security-issues-api-openapi.yml
  format: yaml
  label: CloudBees Unify Component Security Issues API
  slug: cloudbees-io-component-security-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-component-security-issues-api-openapi.yml
- filename: cloudbees-io-components-api-openapi.yml
  format: yaml
  label: CloudBees Unify Components API
  slug: cloudbees-io-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-components-api-openapi.yml
- filename: cloudbees-io-edge-runners-api-openapi.yml
  format: yaml
  label: CloudBees Unify Edge runners API
  slug: cloudbees-io-edge-runners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-edge-runners-api-openapi.yml
- filename: cloudbees-io-environments-api-openapi.yml
  format: yaml
  label: CloudBees Unify Environments API
  slug: cloudbees-io-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-environments-api-openapi.yml
- filename: cloudbees-io-flag-configurations-api-openapi.yml
  format: yaml
  label: CloudBees Unify Flag configurations API
  slug: cloudbees-io-flag-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-flag-configurations-api-openapi.yml
- filename: cloudbees-io-flag-custom-properties-api-openapi.yml
  format: yaml
  label: CloudBees Unify Flag custom properties API
  slug: cloudbees-io-flag-custom-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-flag-custom-properties-api-openapi.yml
- filename: cloudbees-io-flag-lifecycle-api-openapi.yml
  format: yaml
  label: CloudBees Unify Flag lifecycle API
  slug: cloudbees-io-flag-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-flag-lifecycle-api-openapi.yml
- filename: cloudbees-io-flags-api-openapi.yml
  format: yaml
  label: CloudBees Unify Flags API
  slug: cloudbees-io-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-flags-api-openapi.yml
- filename: cloudbees-io-organizations-api-openapi.yml
  format: yaml
  label: CloudBees Unify Organizations API
  slug: cloudbees-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-organizations-api-openapi.yml
- filename: cloudbees-io-runs-api-openapi.yml
  format: yaml
  label: CloudBees Unify Runs API
  slug: cloudbees-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-runs-api-openapi.yml
- filename: cloudbees-io-security-hub-api-openapi.yml
  format: yaml
  label: CloudBees Unify Security Hub API
  slug: cloudbees-io-security-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-security-hub-api-openapi.yml
- filename: cloudbees-io-target-groups-api-openapi.yml
  format: yaml
  label: CloudBees Unify Target groups API
  slug: cloudbees-io-target-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-target-groups-api-openapi.yml
- filename: cloudbees-io-team-memberships-api-openapi.yml
  format: yaml
  label: CloudBees Unify Team Memberships API
  slug: cloudbees-io-team-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-team-memberships-api-openapi.yml
- filename: cloudbees-io-teams-api-openapi.yml
  format: yaml
  label: CloudBees Unify Teams API
  slug: cloudbees-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-teams-api-openapi.yml
- filename: cloudbees-io-users-api-openapi.yml
  format: yaml
  label: CloudBees Unify Users API
  slug: cloudbees-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-users-api-openapi.yml
consequence_counts:
  physical: 1
  read: 48
  write: 29
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CloudBees Unify Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/components/{componentId}/runs/{runId}/deployments
operation_count: 78
overview: 'CloudBees Unify exposes 78 API operations that an AI agent could call, of which 30 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 48 read, 29 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CloudBees Unify
provider_slug: cloudbees-io
slug: cloudbees-io-agentic-access
source_filename: cloudbees-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/cloudbees-io-unify-api-openapi.yml, openapi/cloudbees-io-unify-beta-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 78\n  by_action_class:\n    acting: 30\n    connected: 48\n  by_consequence:\n    write: 29\n    read: 48\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/organizations/{organization_id}/edge/runner-token\n  method: post\n  operationId: EdgeTokensService_CreateEdgeRunnerToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/organizations/{organization_id}/edge/runners\n  method: get\n  operationId: EdgeRunnerRegistry_ListEdgeRunners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/edge/runners/{runner_id}\n  method: get\n  operationId: EdgeRunnerRegistry_GetEdgeRunner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/edge/runners/{runner_id}\n  method: delete\n  operationId: EdgeRunnerRegistry_DeleteEdgeRunner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organization_id}/edge/jobs\n\
  \  method: get\n  operationId: EdgeJobRegistry_ListEdgeJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/edge/jobs/{job_id}\n  method: get\n  operationId: EdgeJobRegistry_GetEdgeJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/applications/{organizationId}/environments/{environmentId}/flags-status\n  method: get\n  operationId: FmImpressionsApi_GetFlagsStatus2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/applications/{organizationId}/environments/{environmentId}/impressions\n  method: post\n  operationId: FmImpressionsApi_GetImpressions2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations\n  method: get\n  operationId: listOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/name\n  method: get\n  operationId: getOrganizationByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{orgId}/services\n  method: get\n  operationId: ServiceEndpoint_ListServices2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organisationId}/security-hub/issue-occurrences\n  method: post\n  operationId: AssetService_ListIssueOccurrences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organisationId}/security-hub/issues\n  method: post\n  operationId: AssetService_ListSecurityIssues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organisationId}/security-hub/scope-options\n  method: get\n  operationId: AssetService_GetScopeOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organisationId}/security-hub/summary\n  method: get\n  operationId: AssetService_GetDashboardSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationId}/teams\n  method: get\n  operationId: TeamsService_GetTeams\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/resources/{resourceId}/endpoints/{endpointId}/asset-store/components/{componentId}/branches/{branchName}/issues\n  method: get\n  operationId: AssetService_GetComponentBranchIssues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/resources/{resourceId}/endpoints/{endpointId}/asset-store/components/{componentId}/branches/{branchName}/issues/filter\n  method: get\n  operationId: AssetService_GetComponentBranchIssuesFilter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/custom-properties\n  method: get\n  operationId: CustomPropertyApi_ListCustomProperties\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/custom-properties\n  method: post\n  operationId: CustomPropertyApi_AddCustomProperty\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/applications/{applicationId}/custom-properties/by-name/{name}\n  method: get\n  operationId: CustomPropertyApi_GetCustomPropertyByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/custom-properties/{id}\n  method: get\n  operationId: CustomPropertyApi_GetCustomProperty\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/custom-properties/{id}\n  method: put\n  operationId: CustomPropertyApi_UpdateCustomProperty\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/applications/{applicationId}/custom-properties/{id}\n  method: delete\n  operationId: CustomPropertyApi_DeleteCustomProperty\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/applications/{applicationId}/custom-properties/{id}/flag-usage-per-environment\n  method:\
  \ get\n  operationId: CustomPropertyApi_GetCustomPropertyFlagUsagePerEnvironment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/custom-properties/{id}/target-group-usage\n  method: get\n  operationId: CustomPropertyApi_GetCustomPropertyTargetGroupUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/environments/{environmentId}/configuration\n  method: get\n  operationId: FlagConfigurationApi_ListFlagConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/flags\n  method: get\n  operationId: FlagApi_ListFlags\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/flags\n  method: post\n  operationId: FlagApi_AddFlag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/applications/{applicationId}/flags/by-name/{name}\n  method: get\n  operationId: FlagApi_GetFlagByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/flags/labels\n  method: get\n  operationId: FlagApi_ListLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/flags/{flagId}/configuration/environments/{environmentId}\n\
  \  method: get\n  operationId: FlagConfigurationApi_GetFlagConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/flags/{flagId}/configuration/environments/{environmentId}\n  method: put\n  operationId: FlagConfigurationApi_UpdateFlagConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/applications/{applicationId}/flags/{flagId}/configuration/environments/{environmentId}\n  method: patch\n  operationId: FlagConfigurationApi_PatchFlagConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/applications/{applicationId}/flags/{flagId}/configuration/environments/{environmentId}/configstate\n  method: post\n  operationId: FlagConfigurationApi_UpdateFlagConfigurationConfigState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/applications/{applicationId}/flags/{flagId}/environment/{environmentId}/clone\n  method: post\n  operationId: FlagConfigurationApi_CloneFlagConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v2/applications/{applicationId}/flags/{id}\n  method: get\n  operationId: FlagApi_GetFlag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/flags/{id}\n  method: put\n  operationId: FlagApi_UpdateFlag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/applications/{applicationId}/flags/{id}\n  method: delete\n  operationId: FlagApi_DeleteFlag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /v2/applications/{applicationId}/flags/{id}/configuration-state\n  method: get\n  operationId: FlagApi_GetFlagConfigurationState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/flags/{id}/flag-usage-per-environment\n  method: get\n  operationId: FlagApi_GetFlagFlagUsagePerEnvironment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/target-groups\n  method: get\n  operationId: TargetGroupApi_ListTargetGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/target-groups\n  method: post\n  operationId: TargetGroupApi_AddTargetGroup\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/applications/{applicationId}/target-groups/by-name/{name}\n  method: get\n  operationId: TargetGroupApi_GetTargetGroupByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/target-groups/with-flags-usage\n  method: get\n  operationId: TargetGroupApi_ListTargetGroupsWithFlagsUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/target-groups/{id}\n  method: get\n  operationId: TargetGroupApi_GetTargetGroup\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/applications/{applicationId}/target-groups/{id}\n  method: put\n  operationId: TargetGroupApi_UpdateTargetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/applications/{applicationId}/target-groups/{id}\n  method: delete\n  operationId: TargetGroupApi_DeleteTargetGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/applications/{applicationId}/target-groups/{id}/flag-usage-per-environment\n\
  \  method: get\n  operationId: TargetGroupApi_GetTargetGroupFlagUsagePerEnvironment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/organizations/{orgId}/environments\n  method: get\n  operationId: ReportServiceHandler_GetEnvironmentsv2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/organizations/{organizationId}/invite\n  method: post\n  operationId: InvitesService_CreateInviteV3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/organizations/{organizationId}/user/{userId}\n  method: delete\n  operationId: MembershipsService_RemoveUsersFromTeamV3\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/components/{componentId}/runs\n  method: post\n  operationId: createRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/components/{componentId}/runs/{run.id}\n  method: patch\n  operationId: updateRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v4/components/{componentId}/runs/{runId}\n  method: get\n  operationId: getRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/components/{componentId}/runs/{runId}/artifacts\n  method: get\n  operationId: listArtifacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/components/{componentId}/runs/{runId}/artifacts\n  method: post\n  operationId: createArtifacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/components/{componentId}/runs/{runId}/deployments\n  method: get\n  operationId: listDeployments\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/components/{componentId}/runs/{runId}/deployments\n  method: post\n  operationId: createDeploymentArtifacts\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/components/{componentId}/runs/{runId}/evidences\n  method: get\n  operationId: listEvidences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/components/{componentId}/runs/{runId}/evidences\n  method: post\n  operationId: createEvidences\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/components/{componentId}/runs/{runId}/security-results\n  method: get\n  operationId: listSecurityResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/components/{componentId}/runs/{runId}/security-results\n  method: post\n  operationId: createSecurityResults\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/components/{componentId}/runs/{runId}/test-results\n  method: get\n  operationId: listTestResults\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/components/{componentId}/runs/{runId}/test-results\n  method: post\n  operationId: createTestResults\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/organizations/{orgId}/components\n  method: get\n  operationId: listComponents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/organizations/{orgId}/components\n  method: post\n  operationId: createComponent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/organizations/{orgId}/components/{id}\n  method: get\n  operationId: getComponent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/organizations/{orgId}/components/{id}\n  method: delete\n  operationId: deleteComponent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/organizations/{orgId}/components/{id}\n  method: patch\n  operationId: updateComponent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/teams\n  method: get\n  operationId: listTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/teams\n  method: post\n  operationId: createTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/teams/{id}\n  method: get\n  operationId: getTeam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/teams/{teamId}/memberships\n  method: get\n  operationId: listTeamMemberships\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/teams/{teamId}/memberships\n  method: post\n  operationId: createTeamMembership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/teams/{teamId}/memberships/{userId}\n  method: get\n  operationId: getTeamMembership\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/teams/{teamId}/memberships/{userId}\n  method: delete\n  operationId: deleteTeamMembership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/cloudbees-io/agentic-access/cloudbees-io-agentic-access.yml
summary_line: 78 operations · 30 acting
tags:
- CI/CD
- DevOps
- Feature Flags
- Application Security
- MCP
- Software Delivery
- Release Orchestration
---
