---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 6
api_specs:
- filename: google-cloud-logging-exclusions-api-openapi.yml
  format: yaml
  label: Google Cloud Logging Exclusions API
  slug: google-cloud-logging-exclusions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-logging/openapi/google-cloud-logging-exclusions-api-openapi.yml
- filename: google-cloud-logging-sinks-api-openapi.yml
  format: yaml
  label: Google Cloud Logging Sinks API
  slug: google-cloud-logging-sinks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-logging/openapi/google-cloud-logging-sinks-api-openapi.yml
- filename: google-cloud-logging-entries-api-openapi.yml
  format: yaml
  label: Google Cloud Logging Cloud Logging Entries API
  slug: google-cloud-logging-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-logging/openapi/google-cloud-logging-entries-api-openapi.yml
- filename: google-cloud-logging-folders-api-openapi.yml
  format: yaml
  label: Google Cloud Logging Cloud Logging Folders API
  slug: google-cloud-logging-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-logging/openapi/google-cloud-logging-folders-api-openapi.yml
- filename: google-cloud-logging-locations-api-openapi.yml
  format: yaml
  label: Google Cloud Logging Cloud Logging Locations API
  slug: google-cloud-logging-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-logging/openapi/google-cloud-logging-locations-api-openapi.yml
- filename: google-cloud-logging-logs-api-openapi.yml
  format: yaml
  label: Google Cloud Logging Cloud Logging Logs API
  slug: google-cloud-logging-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-logging/openapi/google-cloud-logging-logs-api-openapi.yml
- filename: google-cloud-logging-organizations-api-openapi.yml
  format: yaml
  label: Google Cloud Logging Cloud Logging Organizations API
  slug: google-cloud-logging-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-logging/openapi/google-cloud-logging-organizations-api-openapi.yml
- filename: google-cloud-logging-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Logging Cloud Logging Projects API
  slug: google-cloud-logging-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-logging/openapi/google-cloud-logging-projects-api-openapi.yml
- filename: google-cloud-logging-billingaccounts-api-openapi.yml
  format: yaml
  label: Google Cloud Logging Billing Accounts API
  slug: google-cloud-logging-billingaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-logging/openapi/google-cloud-logging-billingaccounts-api-openapi.yml
- filename: google-cloud-logging-cmeksettings-api-openapi.yml
  format: yaml
  label: Google Cloud Logging Cmek Settings API
  slug: google-cloud-logging-cmeksettings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-logging/openapi/google-cloud-logging-cmeksettings-api-openapi.yml
- filename: google-cloud-logging-monitoredresourcedescriptors-api-openapi.yml
  format: yaml
  label: Google Cloud Logging Monitored Resource Descriptors API
  slug: google-cloud-logging-monitoredresourcedescriptors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-logging/openapi/google-cloud-logging-monitoredresourcedescriptors-api-openapi.yml
- filename: google-cloud-logging-settings-api-openapi.yml
  format: yaml
  label: Google Cloud Logging Settings API
  slug: google-cloud-logging-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-logging/openapi/google-cloud-logging-settings-api-openapi.yml
consequence_counts:
  read: 6
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Cloud Logging Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Google Cloud Logging exposes 15 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Cloud Logging
provider_slug: google-cloud-logging
slug: google-cloud-logging-agentic-access
source_filename: google-cloud-logging-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-09-23'\nmethod: generated\nsource: openapi/_superseded/google-cloud-logging-bucket-api-openapi.yml, openapi/_superseded/google-cloud-logging-buckets-api-openapi.yml,\n  openapi/_superseded/google-cloud-logging-entries-copy-api-openapi.yml, openapi/_superseded/google-cloud-logging-entries-list-api-openapi.yml,\n  openapi/_superseded/google-cloud-logging-entries-tail-api-openapi.yml, openapi/_superseded/google-cloud-logging-entries-write-api-openapi.yml,\n  openapi/google-cloud-logging-exclusions-api-openapi.yml, openapi/_superseded/google-cloud-logging-google-cloud-logging-api-api-openapi.yml,\n  openapi/google-cloud-logging-sinks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected:\
  \ 6\n    acting: 9\n  by_consequence:\n    read: 6\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/{name}/bucket\n  method: get\n  operationId: getBucket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - cloud-platform\n    - logging.admin\n    - logging.read\n    - logging.write\n- path: /v2/{name}/bucket\n  method: patch\n  operationId: updateBucket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - cloud-platform\n    - logging.admin\n    - logging.read\n    - logging.write\n- path: /v2/{name}/bucket\n  method: delete\n  operationId: deleteBucket\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - cloud-platform\n    - logging.admin\n    - logging.read\n    - logging.write\n- path: /v2/{parent}/buckets\n  method: get\n  operationId: listBuckets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - cloud-platform\n    - logging.admin\n    - logging.read\n    - logging.write\n- path: /v2/{parent}/buckets\n  method: post\n  operationId: createBucket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - cloud-platform\n\
  \    - logging.admin\n    - logging.read\n    - logging.write\n- path: /v2/entries:copy\n  method: post\n  operationId: copyLogEntries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - cloud-platform\n    - logging.admin\n    - logging.read\n    - logging.write\n- path: /v2/entries:list\n  method: post\n  operationId: listLogEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - cloud-platform\n    - logging.admin\n    - logging.read\n    - logging.write\n- path: /v2/entries:tail\n  method: post\n  operationId: tailLogEntries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - cloud-platform\n    - logging.admin\n    - logging.read\n    - logging.write\n- path: /v2/entries:write\n  method: post\n  operationId: writeLogEntries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - cloud-platform\n    - logging.admin\n    - logging.read\n    - logging.write\n- path: /v2/{parent}/exclusions\n  method: get\n  operationId: listExclusions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - cloud-platform\n    - logging.admin\n    -\
  \ logging.read\n    - logging.write\n- path: /v2/{parent}/exclusions\n  method: post\n  operationId: createExclusion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - cloud-platform\n    - logging.admin\n    - logging.read\n    - logging.write\n- path: /v2/{sinkName}\n  method: get\n  operationId: getSink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - cloud-platform\n    - logging.admin\n    - logging.read\n    - logging.write\n- path: /v2/{sinkName}\n  method: delete\n  operationId: deleteSink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - cloud-platform\n    - logging.admin\n    - logging.read\n    - logging.write\n- path: /v2/{parent}/sinks\n  method: get\n  operationId: listSinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - cloud-platform\n    - logging.admin\n    - logging.read\n    - logging.write\n- path: /v2/{parent}/sinks\n  method: post\n  operationId: createSink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - cloud-platform\n    - logging.admin\n    - logging.read\n    - logging.write\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-logging/agentic-access/google-cloud-logging-agentic-access.yml
summary_line: 15 operations · 9 acting
tags:
- Cloud
- Logging
- Monitoring
- Observability
- Telemetry
- Log Management
- SRE
- DevOps
- OpenTelemetry
- Google Cloud
---
