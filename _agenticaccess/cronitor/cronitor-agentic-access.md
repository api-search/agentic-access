---
acting_count: 39
action_class_counts:
  acting: 39
  connected: 33
api_specs:
- filename: cronitor-groups-api-openapi.yml
  format: yaml
  label: Cronitor Groups API
  slug: cronitor-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronitor/openapi/cronitor-groups-api-openapi.yml
- filename: cronitor-notifications-api-openapi.yml
  format: yaml
  label: Cronitor Notifications API
  slug: cronitor-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronitor/openapi/cronitor-notifications-api-openapi.yml
- filename: cronitor-aggregates-api-openapi.yml
  format: yaml
  label: Cronitor Aggregates API
  slug: cronitor-aggregates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronitor/openapi/cronitor-aggregates-api-openapi.yml
- filename: cronitor-environments-api-openapi.yml
  format: yaml
  label: Cronitor Environments API
  slug: cronitor-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronitor/openapi/cronitor-environments-api-openapi.yml
- filename: cronitor-integrations-api-openapi.yml
  format: yaml
  label: Cronitor Integrations API
  slug: cronitor-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronitor/openapi/cronitor-integrations-api-openapi.yml
- filename: cronitor-issues-api-openapi.yml
  format: yaml
  label: Cronitor Issues API
  slug: cronitor-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronitor/openapi/cronitor-issues-api-openapi.yml
- filename: cronitor-keys-api-openapi.yml
  format: yaml
  label: Cronitor Keys API
  slug: cronitor-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronitor/openapi/cronitor-keys-api-openapi.yml
- filename: cronitor-maintenance-windows-api-openapi.yml
  format: yaml
  label: Cronitor Maintenance Windows API
  slug: cronitor-maintenance-windows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronitor/openapi/cronitor-maintenance-windows-api-openapi.yml
- filename: cronitor-metrics-api-openapi.yml
  format: yaml
  label: Cronitor Metrics API
  slug: cronitor-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronitor/openapi/cronitor-metrics-api-openapi.yml
- filename: cronitor-monitors-api-openapi.yml
  format: yaml
  label: Cronitor Monitors API
  slug: cronitor-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronitor/openapi/cronitor-monitors-api-openapi.yml
- filename: cronitor-search-api-openapi.yml
  format: yaml
  label: Cronitor Search API
  slug: cronitor-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronitor/openapi/cronitor-search-api-openapi.yml
- filename: cronitor-site-errors-api-openapi.yml
  format: yaml
  label: Cronitor Site Errors API
  slug: cronitor-site-errors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronitor/openapi/cronitor-site-errors-api-openapi.yml
- filename: cronitor-sites-api-openapi.yml
  format: yaml
  label: Cronitor Sites API
  slug: cronitor-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronitor/openapi/cronitor-sites-api-openapi.yml
- filename: cronitor-statuspage-components-api-openapi.yml
  format: yaml
  label: Cronitor Statuspage Components API
  slug: cronitor-statuspage-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronitor/openapi/cronitor-statuspage-components-api-openapi.yml
- filename: cronitor-statuspages-api-openapi.yml
  format: yaml
  label: Cronitor Statuspages API
  slug: cronitor-statuspages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronitor/openapi/cronitor-statuspages-api-openapi.yml
- filename: cronitor-telemetry-api-openapi.yml
  format: yaml
  label: Cronitor Telemetry API
  slug: cronitor-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronitor/openapi/cronitor-telemetry-api-openapi.yml
consequence_counts:
  physical: 1
  read: 33
  write: 38
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Cronitor Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /p/{apiKey}/{monitorKey}
operation_count: 72
overview: 'Cronitor exposes 72 API operations that an AI agent could call, of which 39 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 33 read, 38 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cronitor
provider_slug: cronitor
slug: cronitor-agentic-access
source_filename: cronitor-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/cronitor-aggregates-api-openapi.yml, openapi/cronitor-environments-api-openapi.yml,\n  openapi/cronitor-groups-api-openapi.yml, openapi/cronitor-integrations-api-openapi.yml, openapi/cronitor-issues-api-openapi.yml,\n  openapi/cronitor-keys-api-openapi.yml, openapi/cronitor-maintenance-windows-api-openapi.yml,\n  openapi/cronitor-metrics-api-openapi.yml, openapi/cronitor-monitors-api-openapi.yml, openapi/cronitor-notifications-api-openapi.yml,\n  openapi/cronitor-search-api-openapi.yml, openapi/cronitor-site-errors-api-openapi.yml, openapi/cronitor-sites-api-openapi.yml,\n  openapi/cronitor-statuspage-components-api-openapi.yml, openapi/cronitor-statuspages-api-openapi.yml,\n  openapi/cronitor-telemetry-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience\
  \ per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 72\n  by_action_class:\n    connected: 33\n    acting: 39\n  by_consequence:\n    read: 33\n    write: 38\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/aggregates\n  method: get\n  operationId: aggregates_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/environments\n  method: get\n  operationId: environments_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/environments\n  method: post\n  operationId: environments_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/environments/{key}\n  method: get\n  operationId: environments_retrieve_2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/environments/{key}\n  method: put\n  operationId: environments_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/environments/{key}\n  method: delete\n  operationId: environments_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/groups\n  method: get\n  operationId: groups_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/groups\n  method: post\n  operationId: groups_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/groups/{key}\n  method: get\n  operationId: groups_retrieve_2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/groups/{key}\n  method: put\n  operationId: groups_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/groups/{key}\n  method: delete\n  operationId: groups_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/groups/{key}/pause\n  method: get\n  operationId: groups_pause_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/groups/{key}/pause/{hours}\n  method: get\n  operationId: groups_pause_retrieve_2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations\n\
  \  method: get\n  operationId: integrations_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations\n  method: post\n  operationId: integrations_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/integrations\n  method: delete\n  operationId: integrations_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/integrations/connect\n  method: post\n  operationId: integrations_connect_create\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/integrations/connect/{token}\n  method: get\n  operationId: integrations_connect_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/services\n  method: get\n  operationId: integrations_services_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/issues\n  method: get\n  operationId: issues_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/issues\n\
  \  method: post\n  operationId: issues_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/issues/{key}\n  method: get\n  operationId: issues_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/issues/{key}\n  method: put\n  operationId: issues_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/issues/{key}\n  method: delete\n  operationId: issues_destroy\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/issues/bulk\n  method: post\n  operationId: issues_bulk_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/keys\n  method: get\n  operationId: keys_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/keys\n  method: post\n  operationId: keys_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/keys/{key}\n  method: get\n  operationId: keys_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/keys/{key}\n  method: put\n  operationId: keys_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/keys/{key}\n  method: delete\n  operationId: keys_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/maintenance_windows\n  method: get\n  operationId: maintenance_windows_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/maintenance_windows\n  method: post\n  operationId: maintenance_windows_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/maintenance_windows/{key}\n  method: get\n  operationId: maintenance_windows_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/maintenance_windows/{key}\n  method: put\n  operationId: maintenance_windows_update\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/maintenance_windows/{key}\n  method: patch\n  operationId: maintenance_windows_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/maintenance_windows/{key}\n  method: delete\n  operationId: maintenance_windows_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/metrics\n  method: get\n  operationId: metrics_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/monitors\n  method: get\n  operationId: monitors_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/monitors\n  method: post\n  operationId: monitors_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/monitors\n  method: put\n  operationId: monitors_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/monitors\n  method: delete\n  operationId: monitors_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/monitors/{code}\n  method: get\n  operationId: monitors_retrieve_2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/monitors/{code}\n  method: delete\n  operationId: monitors_destroy_2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/monitors/{code}/pause\n  method: get\n  operationId: monitors_pause_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/monitors/{code}/pause/{hours}\n  method: get\n  operationId: monitors_pause_retrieve_2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/monitors/clone\n  method: post\n  operationId: monitors_clone_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/notifications\n  method: get\n  operationId: notifications_retrieve\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/notifications\n  method: post\n  operationId: notifications_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/notifications/{key}\n  method: get\n  operationId: notifications_retrieve_2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/notifications/{key}\n  method: put\n  operationId: notifications_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/notifications/{key}\n  method: delete\n  operationId: notifications_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/search\n  method: get\n  operationId: search_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/site_errors\n  method: get\n  operationId: site_errors_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/site_errors/{key}\n  method: get\n  operationId: site_errors_retrieve\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sites\n  method: get\n  operationId: sites_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sites\n  method: post\n  operationId: sites_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sites/{key}\n  method: get\n  operationId: sites_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sites/{key}\n  method: put\n  operationId: sites_update\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sites/{key}\n  method: delete\n  operationId: sites_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sites/query\n  method: post\n  operationId: sites_query_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/statuspage_components\n  method: get\n  operationId:\
  \ statuspage_components_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/statuspage_components\n  method: post\n  operationId: statuspage_components_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/statuspage_components/{key}\n  method: get\n  operationId: statuspage_components_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/statuspage_components/{key}\n  method: put\n  operationId: statuspage_components_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/statuspage_components/{key}\n  method: delete\n  operationId: statuspage_components_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/statuspages\n  method: get\n  operationId: statuspages_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/statuspages\n  method: post\n  operationId: statuspages_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/statuspages/{key}\n  method: get\n  operationId: statuspages_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/statuspages/{key}\n  method: put\n  operationId: statuspages_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/statuspages/{key}\n  method: delete\n  operationId: statuspages_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /p/{apiKey}/{monitorKey}\n  method: get\n  operationId: telemetry_send\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /p/{apiKey}/{monitorKey}\n  method: post\n  operationId: telemetry_send_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/cronitor/agentic-access/cronitor-agentic-access.yml
summary_line: 72 operations · 39 acting
tags:
- Monitoring
- Cron Jobs
- Scheduled Tasks
- Alerting
- Uptime
- Telemetry
- Status Pages
- Scheduling
---
