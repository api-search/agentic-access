---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 28
api_specs:
- filename: letterdrop-accounts-api-openapi.yml
  format: yaml
  label: Letterdrop Accounts API
  slug: letterdrop-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-accounts-api-openapi.yml
- filename: letterdrop-analytics-api-openapi.yml
  format: yaml
  label: Letterdrop Analytics API
  slug: letterdrop-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-analytics-api-openapi.yml
- filename: letterdrop-buyer-filters-api-openapi.yml
  format: yaml
  label: Letterdrop Buyer filters API
  slug: letterdrop-buyer-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-buyer-filters-api-openapi.yml
- filename: letterdrop-company-context-api-openapi.yml
  format: yaml
  label: Letterdrop Company context API
  slug: letterdrop-company-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-company-context-api-openapi.yml
- filename: letterdrop-contacts-api-openapi.yml
  format: yaml
  label: Letterdrop Contacts API
  slug: letterdrop-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-contacts-api-openapi.yml
- filename: letterdrop-filters-api-openapi.yml
  format: yaml
  label: Letterdrop Filters API
  slug: letterdrop-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-filters-api-openapi.yml
- filename: letterdrop-public-profiles-api-openapi.yml
  format: yaml
  label: Letterdrop Public profiles API
  slug: letterdrop-public-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-public-profiles-api-openapi.yml
- filename: letterdrop-target-accounts-api-openapi.yml
  format: yaml
  label: Letterdrop Target accounts API
  slug: letterdrop-target-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-target-accounts-api-openapi.yml
- filename: letterdrop-vendors-api-openapi.yml
  format: yaml
  label: Letterdrop Vendors API
  slug: letterdrop-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-vendors-api-openapi.yml
- filename: letterdrop-workflows-api-openapi.yml
  format: yaml
  label: Letterdrop Workflows API
  slug: letterdrop-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-workflows-api-openapi.yml
- filename: letterdrop-workspaces-api-openapi.yml
  format: yaml
  label: Letterdrop Workspaces API
  slug: letterdrop-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-workspaces-api-openapi.yml
consequence_counts:
  read: 28
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Letterdrop Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 34
overview: 'Letterdrop exposes 34 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Letterdrop
provider_slug: letterdrop
slug: letterdrop-agentic-access
source_filename: letterdrop-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/letterdrop-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 28\n    acting: 6\n  by_consequence:\n    read: 28\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /accounts\n  method: get\n  operationId: listAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/lookup\n  method: get\n  operationId: lookupAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /accounts/export\n  method: get\n  operationId: exportAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/outreach\n  method: get\n  operationId: getAccountOutreach\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/opportunities\n  method: get\n  operationId: getAccountOpportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/buying-committee\n  method: get\n  operationId: getAccountBuyingCommittee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/job-postings\n  method: get\n  operationId: getAccountJobPostings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/actions\n  method: post\n  operationId: updateAccountWorkState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - mcp.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /contacts\n  method: get\n  operationId: listContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/deals-and-meetings\n  method: get\n  operationId: getAnalyticsDealsAndMeetings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/pipeline-coverage\n  method: get\n  operationId: getAnalyticsPipelineCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/priority-breakdown\n  method: get\n  operationId: getAnalyticsPriorityBreakdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/estimated-opportunities\n  method: get\n  operationId: getAnalyticsEstimatedOpportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/deal-overlap\n  method: get\n  operationId: getAnalyticsDealOverlap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/confirmed-evaluations\n  method: get\n  operationId: getAnalyticsConfirmedEvaluations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/outreach\n  method: get\n  operationId: getAnalyticsOutreach\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/win-rate\n  method: get\n  operationId: getAnalyticsWinRate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /target-accounts\n  method: get\n  operationId: listTargetAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /target-accounts\n  method: post\n  operationId: addTargetAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - mcp.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /target-accounts\n  method: delete\n  operationId: removeTargetAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - mcp.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /target-accounts/job-changes\n  method: get\n  operationId: listTargetAccountJobChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buyer-filters\n  method: get\n  operationId: getBuyerFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buyer-filters\n  method: put\n  operationId: updateBuyerFilters\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - mcp.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /company-context\n  method: get\n  operationId: getCompanyContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company-context\n  method: put\n  operationId: updateCompanyContext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - mcp.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outbound-messaging-insights\n  method: get\n  operationId: getOutboundMessagingInsights\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vendors\n  method: get\n  operationId: listVendors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces\n  method: get\n  operationId: listWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/active\n  method: put\n  operationId: setActiveWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - mcp.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /workflows/{workflow_id}\n  method: get\n  operationId: getWorkflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{workflow_id}/runs/lookup\n  method: get\n  operationId: lookupWorkflowRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public-profiles/lookup\n  method: get\n  operationId: lookupPublicProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fields\n  method: get\n  operationId: listFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mcp.read\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/letterdrop/agentic-access/letterdrop-agentic-access.yml
summary_line: 34 operations · 6 acting
tags:
- Company
- Sales Intelligence
- Competitive Intelligence
- Buyer Intent
- B2B Sales
- Account Based Marketing
- Webhooks
- REST API
---
