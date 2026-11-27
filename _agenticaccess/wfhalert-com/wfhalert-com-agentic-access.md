---
acting_count: 0
action_class_counts:
  connected: 3
api_specs:
- filename: wfhalert-com-health-api-openapi.yml
  format: yaml
  label: WFH Alert Health API
  slug: wfhalert-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wfhalert-com/openapi/wfhalert-com-health-api-openapi.yml
- filename: wfhalert-com-integrations-api-openapi.yml
  format: yaml
  label: WFH Alert Integrations API
  slug: wfhalert-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wfhalert-com/openapi/wfhalert-com-integrations-api-openapi.yml
- filename: wfhalert-com-jobs-api-openapi.yml
  format: yaml
  label: WFH Alert Jobs API
  slug: wfhalert-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wfhalert-com/openapi/wfhalert-com-jobs-api-openapi.yml
consequence_counts:
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WFH Alert Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'WFH Alert exposes 3 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WFH Alert
provider_slug: wfhalert-com
slug: wfhalert-com-agentic-access
source_filename: wfhalert-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/wfhalert-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 3\n  by_consequence:\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /integrations/zapier/search-jobs\n  method: get\n  operationId: searchJobsForZapier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: get\n  operationId: searchJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getFeedHealth\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/wfhalert-com/agentic-access/wfhalert-com-agentic-access.yml
summary_line: 3 operations
tags:
- Remote Jobs
- Job Alerts
- Entry-Level
- Data Entry
- Customer Service
---
