---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 14
api_specs:
- filename: happo-io-billing-api-openapi.yml
  format: yaml
  label: Happo Billing API
  slug: happo-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-billing-api-openapi.yml
- filename: happo-io-comparisons-api-openapi.yml
  format: yaml
  label: Happo Comparisons API
  slug: happo-io-comparisons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-comparisons-api-openapi.yml
- filename: happo-io-components-api-openapi.yml
  format: yaml
  label: Happo Components API
  slug: happo-io-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-components-api-openapi.yml
- filename: happo-io-diff-counts-api-openapi.yml
  format: yaml
  label: Happo Diff Counts API
  slug: happo-io-diff-counts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-diff-counts-api-openapi.yml
- filename: happo-io-flake-api-openapi.yml
  format: yaml
  label: Happo Flake API
  slug: happo-io-flake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-flake-api-openapi.yml
- filename: happo-io-ignored-diffs-api-openapi.yml
  format: yaml
  label: Happo Ignored Diffs API
  slug: happo-io-ignored-diffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-ignored-diffs-api-openapi.yml
- filename: happo-io-jobs-api-openapi.yml
  format: yaml
  label: Happo Jobs API
  slug: happo-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-jobs-api-openapi.yml
- filename: happo-io-projects-api-openapi.yml
  format: yaml
  label: Happo Projects API
  slug: happo-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-projects-api-openapi.yml
- filename: happo-io-reports-api-openapi.yml
  format: yaml
  label: Happo Reports API
  slug: happo-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-reports-api-openapi.yml
- filename: happo-io-skip-api-openapi.yml
  format: yaml
  label: Happo Skip API
  slug: happo-io-skip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-skip-api-openapi.yml
- filename: happo-io-subscriptions-api-openapi.yml
  format: yaml
  label: Happo Subscriptions API
  slug: happo-io-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-subscriptions-api-openapi.yml
consequence_counts:
  read: 14
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Happo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'Happo exposes 27 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Happo
provider_slug: happo-io
slug: happo-io-agentic-access
source_filename: happo-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/happo-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    acting: 13\n    connected: 14\n  by_consequence:\n    write: 13\n    read: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /api/reports/{sha}\n  method: post\n  operationId: createReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reports/{sha}\n  method: get\n  operationId: getReport\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports/{sha}/status\n  method: get\n  operationId: getReportStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports/{sha}/complete\n  method: post\n  operationId: completeReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reports/{sha1}/compare/{sha2}\n  method: post\n  operationId: compareReports\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /api/reports/{sha1}/compare/{sha2}/status\n  method: get\n  operationId: getComparisonStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports/{sha1}/compare/{sha2}/resolve\n  method: post\n  operationId: resolveComparison\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reports/{sha1}/compare/{sha2}/results\n  method: get\n  operationId: getComparisonResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports/{sha}/comparison-statuses\n  method: get\n  operationId:\
  \ getComparisonStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/flake\n  method: get\n  operationId: getFlakes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/comparisons\n  method: get\n  operationId: getComparisons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/{sha1}/{sha2}/orchestrate\n  method: post\n  operationId: orchestrate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs/{sha1}/{sha2}\n  method:\
  \ post\n  operationId: createJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs/{sha1}/{sha2}/cancel\n  method: post\n  operationId: cancelJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs\n  method: get\n  operationId: getJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ignored-diffs\n  method: post\n  operationId: ignoreDiff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ignored-diffs\n  method: delete\n  operationId: deleteIgnoredDiff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/subscriptions/{component}\n  method: post\n  operationId: addSubscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/subscriptions/{component}\n  method: delete\n  operationId: removeSubscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/components/{component}/{variant}/{target}\n  method: get\n  operationId: snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/skip/{sha}\n  method: post\n  operationId: skip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reports/{fromSha}/clone/{toSha}\n  method: post\n  operationId: cloneReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/diff-counts\n  method: get\n  operationId: diffCounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/current-usage\n  method: get\n  operationId: billingCurrentUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects\n  method: get\n  operationId: getProjects\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports/{sha}/find-baseline\n  method: post\n  operationId: findBaselineReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/happo-io/agentic-access/happo-io-agentic-access.yml
summary_line: 27 operations · 13 acting
tags:
- Company
- Visual Regression Testing
- Accessibility Testing
- Testing
- Screenshots
- Continuous Integration
- MCP
- Developer Tools
---
