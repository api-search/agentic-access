---
acting_count: 55
action_class_counts:
  acting: 55
  connected: 28
api_specs:
- filename: reportingninja-com-brand-templates-api-openapi.yml
  format: yaml
  label: Reporting Ninja Brand Templates API
  slug: reportingninja-com-brand-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-brand-templates-api-openapi.yml
- filename: reportingninja-com-calculated-metrics-api-openapi.yml
  format: yaml
  label: Reporting Ninja Calculated Metrics API
  slug: reportingninja-com-calculated-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-calculated-metrics-api-openapi.yml
- filename: reportingninja-com-capabilities-api-openapi.yml
  format: yaml
  label: Reporting Ninja Capabilities API
  slug: reportingninja-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-capabilities-api-openapi.yml
- filename: reportingninja-com-catalog-api-openapi.yml
  format: yaml
  label: Reporting Ninja Catalog API
  slug: reportingninja-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-catalog-api-openapi.yml
- filename: reportingninja-com-connections-api-openapi.yml
  format: yaml
  label: Reporting Ninja Connections API
  slug: reportingninja-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-connections-api-openapi.yml
- filename: reportingninja-com-email-templates-api-openapi.yml
  format: yaml
  label: Reporting Ninja Email Templates API
  slug: reportingninja-com-email-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-email-templates-api-openapi.yml
- filename: reportingninja-com-fields-api-openapi.yml
  format: yaml
  label: Reporting Ninja Fields API
  slug: reportingninja-com-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-fields-api-openapi.yml
- filename: reportingninja-com-filters-api-openapi.yml
  format: yaml
  label: Reporting Ninja Filters API
  slug: reportingninja-com-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-filters-api-openapi.yml
- filename: reportingninja-com-integrations-api-openapi.yml
  format: yaml
  label: Reporting Ninja Integrations API
  slug: reportingninja-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-integrations-api-openapi.yml
- filename: reportingninja-com-language-files-api-openapi.yml
  format: yaml
  label: Reporting Ninja Language Files API
  slug: reportingninja-com-language-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-language-files-api-openapi.yml
- filename: reportingninja-com-portal-views-api-openapi.yml
  format: yaml
  label: Reporting Ninja Portal Views API
  slug: reportingninja-com-portal-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-portal-views-api-openapi.yml
- filename: reportingninja-com-query-api-openapi.yml
  format: yaml
  label: Reporting Ninja Query API
  slug: reportingninja-com-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-query-api-openapi.yml
- filename: reportingninja-com-reports-api-openapi.yml
  format: yaml
  label: Reporting Ninja Reports API
  slug: reportingninja-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-reports-api-openapi.yml
- filename: reportingninja-com-schedules-api-openapi.yml
  format: yaml
  label: Reporting Ninja Schedules API
  slug: reportingninja-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-schedules-api-openapi.yml
- filename: reportingninja-com-sections-api-openapi.yml
  format: yaml
  label: Reporting Ninja Sections API
  slug: reportingninja-com-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-sections-api-openapi.yml
- filename: reportingninja-com-snapshots-api-openapi.yml
  format: yaml
  label: Reporting Ninja Snapshots API
  slug: reportingninja-com-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-snapshots-api-openapi.yml
- filename: reportingninja-com-users-api-openapi.yml
  format: yaml
  label: Reporting Ninja Users API
  slug: reportingninja-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-users-api-openapi.yml
- filename: reportingninja-com-widgets-api-openapi.yml
  format: yaml
  label: Reporting Ninja Widgets API
  slug: reportingninja-com-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-widgets-api-openapi.yml
consequence_counts:
  read: 28
  safety-critical: 1
  write: 54
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Reporting Ninja Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /schedules/delete
operation_count: 83
overview: 'Reporting Ninja exposes 83 API operations that an AI agent could call, of which 55 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read, 54 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Reporting Ninja
provider_slug: reportingninja-com
slug: reportingninja-com-agentic-access
source_filename: reportingninja-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/reportingninja-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 83\n  by_action_class:\n    connected: 28\n    acting: 55\n  by_consequence:\n    read: 28\n    write: 54\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /integrations\n  method: post\n  operationId: listIntegrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/detail\n  method: post\n  operationId: getIntegrationDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /connections\n  method: post\n  operationId: listConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fields\n  method: post\n  operationId: listFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /query\n  method: post\n  operationId: executeQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /query/async\n  method: post\n  operationId: submitAsyncQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /query/status\n  method: post\n  operationId: queryStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/list\n  method: post\n  operationId: listReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/trash\n  method: post\n  operationId: listTrash\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/list\n  method: post\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/get\n  method:\
  \ post\n  operationId: getReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /widgets/get\n  method: post\n  operationId: getWidget\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/list\n  method: post\n  operationId: listCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/list\n  method: post\n  operationId: listClientUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedules/list\n  method: post\n  operationId: listSchedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /portal-views/list\n  method: post\n  operationId: listPortalViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capabilities\n  method: post\n  operationId: getCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/create\n  method: post\n  operationId: createReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/create-from-template\n  method: post\n  operationId: createReportFromTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/append\n  method: post\n  operationId: appendSections\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/delete\n  method: post\n  operationId: deleteReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/restore\n  method: post\n  operationId: restoreReport\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /widgets/create\n  method: post\n  operationId: createWidget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /widgets/delete\n  method: post\n  operationId: deleteWidget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /widgets/update\n  method: post\n  operationId: updateWidget\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /widgets/restore\n  method: post\n  operationId: restoreWidget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /widgets/rename\n  method: post\n  operationId: renameWidget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /widgets/set-connection\n\
  \  method: post\n  operationId: setWidgetConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/update\n  method: post\n  operationId: updateReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/set-connections\n  method: post\n  operationId: setReportConnections\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /reports/copy\n  method: post\n  operationId: copyReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/duplicate-for-client\n  method: post\n  operationId: duplicateReportForClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/set-cover-file\n  method: post\n  operationId: setReportCoverFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sections/delete\n  method: post\n  operationId: deleteSection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules/create\n  method: post\n  operationId: createSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules/update\n  method: post\n  operationId: updateSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules/delete\n  method: post\n  operationId: deleteSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /portal-views/create\n  method: post\n  operationId: createPortalView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal-views/update\n  method: post\n  operationId: updatePortalView\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal-views/delete\n  method: post\n  operationId: deletePortalView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/create\n  method: post\n  operationId: createClientUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/delete\n  method: post\n\
  \  operationId: deleteClientUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /widgets/move\n  method: post\n  operationId: moveWidget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /widgets/copy\n  method: post\n  operationId: copyWidget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /widgets/create-image\n  method: post\n  operationId: createImageWidget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /widgets/update-image\n  method: post\n  operationId: updateImageWidget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sections/reorder\n  method: post\n  operationId: reorderSections\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /sections/create\n  method: post\n  operationId: createSection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sections/update\n  method: post\n  operationId: updateSection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sections/copy\n  method: post\n  operationId: copySection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sections/duplicate\n  method: post\n  operationId: duplicateSection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /filters/list\n  method: post\n  operationId: listFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /filters/get\n  method: post\n  operationId: getFilter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculated-metrics/list\n  method: post\n  operationId: listCalculatedMetrics\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculated-metrics/get\n  method: post\n  operationId: getCalculatedMetric\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brand-templates/list\n  method: post\n  operationId: listBrandTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brand-templates/get\n  method: post\n  operationId: getBrandTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brand-templates/create\n  method: post\n  operationId: createBrandTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brand-templates/update\n  method: post\n  operationId: updateBrandTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brand-templates/delete\n  method: post\n  operationId: deleteBrandTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brand-templates/set-logo\n  method: post\n  operationId: setBrandTemplateLogo\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brand-templates/set-cover-image\n  method: post\n  operationId: setBrandTemplateCoverImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /language-files/list\n  method: post\n  operationId: listLanguageFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email-templates/list\n  method: post\n  operationId: listEmailTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/take-snapshot\n  method: post\n  operationId: takeReportSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /snapshots/list\n  method: post\n  operationId: listSnapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /snapshots/delete\n  method: post\n  operationId: deleteSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /snapshots/download\n\
  \  method: get\n  operationId: downloadSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /filters/create\n  method: post\n  operationId: createFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /filters/update\n  method: post\n  operationId: updateFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /filters/delete\n  method: post\n  operationId: deleteFilter\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calculated-metrics/create\n  method: post\n  operationId: createCalculatedMetric\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calculated-metrics/update\n  method: post\n  operationId: updateCalculatedMetric\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calculated-metrics/delete\n\
  \  method: post\n  operationId: deleteCalculatedMetric\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-templates/get\n  method: post\n  operationId: getEmailTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email-templates/create\n  method: post\n  operationId: createEmailTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-templates/update\n  method: post\n  operationId: updateEmailTemplate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-templates/delete\n  method: post\n  operationId: deleteEmailTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /language-files/get\n  method: post\n  operationId: getLanguageFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /language-files/create\n  method: post\n  operationId: createLanguageFile\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /language-files/update\n  method: post\n  operationId: updateLanguageFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /language-files/delete\n  method: post\n  operationId: deleteLanguageFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /language-files/download\n  method: get\n  operationId: downloadLanguageFile\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/reportingninja-com/agentic-access/reportingninja-com-agentic-access.yml
summary_line: 83 operations · 55 acting · 1 human-in-the-loop
tags:
- Marketing Reporting
- AI reporting
- Data Integration
- White Label
- Client Portal
- Cross‑channel reporting
---
