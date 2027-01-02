---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 25
api_specs:
- filename: coupler-io-actions-api-openapi.yml
  format: yaml
  label: Coupler.io Actions API
  slug: coupler-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-actions-api-openapi.yml
- filename: coupler-io-agent-skills-api-openapi.yml
  format: yaml
  label: Coupler.io Agent Skills API
  slug: coupler-io-agent-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-agent-skills-api-openapi.yml
- filename: coupler-io-credentials-api-openapi.yml
  format: yaml
  label: Coupler.io Credentials API
  slug: coupler-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-credentials-api-openapi.yml
- filename: coupler-io-custom-dashboards-api-openapi.yml
  format: yaml
  label: Coupler.io Custom Dashboards API
  slug: coupler-io-custom-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-custom-dashboards-api-openapi.yml
- filename: coupler-io-dataflows-api-openapi.yml
  format: yaml
  label: Coupler.io Dataflows API
  slug: coupler-io-dataflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-dataflows-api-openapi.yml
- filename: coupler-io-datasets-api-openapi.yml
  format: yaml
  label: Coupler.io Datasets API
  slug: coupler-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-datasets-api-openapi.yml
- filename: coupler-io-integrations-api-openapi.yml
  format: yaml
  label: Coupler.io Integrations API
  slug: coupler-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-integrations-api-openapi.yml
- filename: coupler-io-templates-api-openapi.yml
  format: yaml
  label: Coupler.io Templates API
  slug: coupler-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-templates-api-openapi.yml
- filename: coupler-io-workspaces-api-openapi.yml
  format: yaml
  label: Coupler.io Workspaces API
  slug: coupler-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-workspaces-api-openapi.yml
consequence_counts:
  read: 25
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Coupler.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 42
overview: 'Coupler.io exposes 42 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Coupler.io
provider_slug: coupler-io
slug: coupler-io-agentic-access
source_filename: coupler-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/coupler-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    connected: 25\n    acting: 17\n  by_consequence:\n    read: 25\n    write: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/workspaces/{workspace_id}/actions\n  method: get\n  operationId: listActionsOfAllProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/providers/{provider}/actions\n  method: get\n  operationId: listActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/providers/{provider}/actions/{action_name}\n  method: get\n  operationId: describeAction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/providers/{provider}/actions/{action_name}/execute\n  method: post\n  operationId: executeAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/agent_skills\n  method: get\n  operationId: listAgentSkills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/agent_skills/{slug}/prompt\n\
  \  method: get\n  operationId: getAgentSkillPrompt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/credentials\n  method: get\n  operationId: listCredentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/custom_dashboards\n  method: get\n  operationId: listCustomDashboards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/custom_dashboards\n  method: post\n  operationId: createCustomDashboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/custom_dashboards/{id}\n  method: get\n  operationId: getCustomDashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/custom_dashboards/{id}\n  method: patch\n  operationId: updateCustomDashboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/custom_dashboards/{id}\n  method: delete\n  operationId: deleteCustomDashboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/dataflows/{dataflow_id}/datasets\n  method: post\n  operationId: createDataflowDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/dataflows/{dataflow_id}/destinations\n  method: post\n  operationId: createDataflowDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/dataflows/{dataflow_id}/sources\n\
  \  method: post\n  operationId: createDataflowSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/dataflows/{id}\n  method: patch\n  operationId: updateDataflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/dataflows/{id}\n  method: get\n  operationId: getDataflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/dataflows/{dataflow_id}/versions\n\
  \  method: get\n  operationId: listDataflowVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/dataflows/{dataflow_id}/versions\n  method: post\n  operationId: saveDataflowVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/dataflows/{dataflow_id}/versions/{id}\n  method: get\n  operationId: getDataflowVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/dataflows/{dataflow_id}/versions/{id}\n  method: delete\n  operationId: deleteDataflowVersion\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/dataflows/{dataflow_id}/versions/{id}/restore\n  method: post\n  operationId: restoreDataflowVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/dataflows\n  method: get\n  operationId: listDataflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/dataflows\n  method: post\n\
  \  operationId: createDataflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/dataflows/{id}/setup\n  method: get\n  operationId: getDataflowSetup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/dataflows/{dataflow_id}/executions\n  method: post\n  operationId: executeDataflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/dataset_snapshots\n\
  \  method: get\n  operationId: listDatasetSnapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/dataset_snapshots/{id}\n  method: get\n  operationId: getDatasetSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/datasets/{dataset_id}/columns\n  method: patch\n  operationId: updateDatasetColumnLabelsAndDescriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/datasets\n  method: get\n  operationId: listDatasets\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/datasets/{id}\n  method: get\n  operationId: showDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/datasets/{id}\n  method: patch\n  operationId: updateDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/datasets/{id}/query\n  method: post\n  operationId: queryDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/destinations/{id}\n\
  \  method: patch\n  operationId: updateDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/sources\n  method: get\n  operationId: listSourceIntegrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/sources/{id}\n  method: get\n  operationId: showSourceIntegration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/integrations/sources/{id}/field_options\n  method: get\n  operationId: getSourceFieldOptions\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/destinations\n  method: get\n  operationId: listDestinationIntegrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/destinations/{id}\n  method: get\n  operationId: showDestinationIntegration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/sources/{id}\n  method: patch\n  operationId: updateSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/templates\n  method: get\n  operationId:\
  \ listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces\n  method: get\n  operationId: listWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/coupler-io/agentic-access/coupler-io-agentic-access.yml
summary_line: 42 operations · 17 acting
tags:
- Company
- Data Integration
- ETL
- Analytics
- Business Intelligence
- Reporting
- Dashboards
- MCP
- AI Agents
- No-Code
---
