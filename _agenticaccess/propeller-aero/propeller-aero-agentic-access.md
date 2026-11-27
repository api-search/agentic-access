---
acting_count: 0
action_class_counts:
  connected: 17
api_specs:
- filename: propeller-aero-organizations-api-openapi.yml
  format: yaml
  label: Propeller Aero Organizations API
  slug: propeller-aero-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propeller-aero/openapi/propeller-aero-organizations-api-openapi.yml
- filename: propeller-aero-position-monitoring-api-openapi.yml
  format: yaml
  label: Propeller Aero Position Monitoring API
  slug: propeller-aero-position-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propeller-aero/openapi/propeller-aero-position-monitoring-api-openapi.yml
- filename: propeller-aero-shapes-api-openapi.yml
  format: yaml
  label: Propeller Aero Shapes API
  slug: propeller-aero-shapes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propeller-aero/openapi/propeller-aero-shapes-api-openapi.yml
- filename: propeller-aero-sites-api-openapi.yml
  format: yaml
  label: Propeller Aero Sites API
  slug: propeller-aero-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propeller-aero/openapi/propeller-aero-sites-api-openapi.yml
- filename: propeller-aero-surveys-api-openapi.yml
  format: yaml
  label: Propeller Aero Surveys API
  slug: propeller-aero-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propeller-aero/openapi/propeller-aero-surveys-api-openapi.yml
- filename: propeller-aero-widgets-api-openapi.yml
  format: yaml
  label: Propeller Aero Widgets API
  slug: propeller-aero-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propeller-aero/openapi/propeller-aero-widgets-api-openapi.yml
- filename: propeller-aero-workspaces-api-openapi.yml
  format: yaml
  label: Propeller Aero Workspaces API
  slug: propeller-aero-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propeller-aero/openapi/propeller-aero-workspaces-api-openapi.yml
consequence_counts:
  read: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Propeller Aero Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Propeller Aero exposes 17 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Propeller Aero
provider_slug: propeller-aero
slug: propeller-aero-agentic-access
source_filename: propeller-aero-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/propeller-aero-organizations-api-openapi.yml, openapi/propeller-aero-position-monitoring-api-openapi.yml,\n  openapi/propeller-aero-shapes-api-openapi.yml, openapi/propeller-aero-sites-api-openapi.yml,\n  openapi/propeller-aero-surveys-api-openapi.yml, openapi/propeller-aero-widgets-api-openapi.yml,\n  openapi/propeller-aero-workspaces-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 17\n  by_consequence:\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /organizations\n  method: get\n  operationId: listOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organization_id}\n  method: get\n  operationId: getOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /position_monitoring_configs\n  method: get\n  operationId: listPositionMonitoringConfigs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /position_monitoring_configs/{id}\n  method: get\n  operationId: getPositionMonitoringConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /position_monitoring_epochs\n  method: get\n  operationId: listPositionMonitoringEpochs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /position_monitoring_epochs/{id}\n  method: get\n  operationId: getPositionMonitoringEpoch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organization_id}/sites/{site_id}/workspaces/{workspace_id}/shapes\n  method: get\n  operationId: listShapes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organization_id}/sites/{site_id}/workspaces/{workspace_id}/shapes/{shape_id}\n  method: get\n  operationId: getShape\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organization_id}/sites\n  method: get\n  operationId: listSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organization_id}/sites/{site_id}\n  method: get\n  operationId: getSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organization_id}/sites/{site_id}/sample_elevation\n  method: get\n  operationId: sampleSiteElevation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organization_id}/sites/{site_id}/surveys\n  method: get\n  operationId: listSurveys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organization_id}/sites/{site_id}/surveys/{survey_id}\n  method: get\n  operationId: getSurvey\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organization_id}/sites/{site_id}/surveys/{survey_id}/files\n  method: get\n  operationId: listSurveyFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organization_id}/sites/{site_id}/workspaces/{workspace_id}/shapes/{shape_id}/widgets/{widget_id}/calculate\n  method: post\n  operationId: calculateWidget\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organization_id}/sites/{site_id}/workspaces\n  method: get\n  operationId: listWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organization_id}/sites/{site_id}/workspaces/{workspace_id}\n\
  \  method: get\n  operationId: getWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/propeller-aero/agentic-access/propeller-aero-agentic-access.yml
summary_line: 17 operations
tags:
- Drone Survey
- Geospatial
- Earthworks
- Construction
- Mining
- Photogrammetry
- Surveying
- Analytics
---
