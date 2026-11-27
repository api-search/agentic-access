---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 11
api_specs:
- filename: apache-oozie-admin-api-openapi.yml
  format: yaml
  label: Apache Oozie Admin API
  slug: apache-oozie-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-oozie/openapi/apache-oozie-admin-api-openapi.yml
- filename: apache-oozie-job-api-openapi.yml
  format: yaml
  label: Apache Oozie Job API
  slug: apache-oozie-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-oozie/openapi/apache-oozie-job-api-openapi.yml
- filename: apache-oozie-jobs-api-openapi.yml
  format: yaml
  label: Apache Oozie Jobs API
  slug: apache-oozie-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-oozie/openapi/apache-oozie-jobs-api-openapi.yml
- filename: apache-oozie-versions-api-openapi.yml
  format: yaml
  label: Apache Oozie Versions API
  slug: apache-oozie-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-oozie/openapi/apache-oozie-versions-api-openapi.yml
consequence_counts:
  read: 11
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Apache Oozie Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Apache Oozie exposes 16 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Apache Oozie
provider_slug: apache-oozie
slug: apache-oozie-agentic-access
source_filename: apache-oozie-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/apache-oozie-admin-api-openapi.yml, openapi/apache-oozie-job-api-openapi.yml,\n  openapi/apache-oozie-jobs-api-openapi.yml, openapi/apache-oozie-versions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 11\n    acting: 5\n  by_consequence:\n    read: 11\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/admin/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/status\n  method: put\n  operationId: setStatus\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/os-env\n  method: get\n  operationId: getOsEnv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/configuration\n  method: get\n  operationId: getConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/build-version\n  method: get\n  operationId: getBuildVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/admin/metrics\n  method: get\n  operationId: getMetrics\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/admin/available-oozie-servers\n  method: get\n  operationId: getAvailableServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/job/{job-id}\n  method: get\n  operationId: getJobInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/job/{job-id}\n  method: put\n  operationId: manageJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/job/{job-id}\n  method: get\n  operationId: getJobInfoV2\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/job/{job-id}\n  method: put\n  operationId: manageJobV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs\n  method: post\n  operationId: submitJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs\n  method: get\n  operationId: getJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/jobs\n  method: put\n  operationId: bulkJobAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/validate\n  method: post\n  operationId: validateJobXml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /versions\n  method: get\n  operationId: getVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/apache-oozie/agentic-access/apache-oozie-agentic-access.yml
summary_line: 16 operations · 5 acting
tags:
- Workflows
- Hadoop
- Orchestration
- Scheduling
- Big Data
- Apache
- Java
- Open Source
---
