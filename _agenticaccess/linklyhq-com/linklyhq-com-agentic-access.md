---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 11
api_specs:
- filename: linklyhq-com-clicks-api-openapi.yml
  format: yaml
  label: Linkly Clicks API
  slug: linklyhq-com-clicks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linklyhq-com/openapi/linklyhq-com-clicks-api-openapi.yml
- filename: linklyhq-com-conversions-api-openapi.yml
  format: yaml
  label: Linkly Conversions API
  slug: linklyhq-com-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linklyhq-com/openapi/linklyhq-com-conversions-api-openapi.yml
- filename: linklyhq-com-domains-api-openapi.yml
  format: yaml
  label: Linkly Domains API
  slug: linklyhq-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linklyhq-com/openapi/linklyhq-com-domains-api-openapi.yml
- filename: linklyhq-com-links-api-openapi.yml
  format: yaml
  label: Linkly Links API
  slug: linklyhq-com-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linklyhq-com/openapi/linklyhq-com-links-api-openapi.yml
- filename: linklyhq-com-webhooks-api-openapi.yml
  format: yaml
  label: Linkly Webhooks API
  slug: linklyhq-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linklyhq-com/openapi/linklyhq-com-webhooks-api-openapi.yml
- filename: linklyhq-com-workspaces-api-openapi.yml
  format: yaml
  label: Linkly Workspaces API
  slug: linklyhq-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linklyhq-com/openapi/linklyhq-com-workspaces-api-openapi.yml
consequence_counts:
  read: 11
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Linkly Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'Linkly exposes 26 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Linkly
provider_slug: linklyhq-com
slug: linklyhq-com-agentic-access
source_filename: linklyhq-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/linklyhq-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 11\n    acting: 15\n  by_consequence:\n    read: 11\n    write: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/conversions\n  method: get\n  operationId: listConversions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversions\n  method: post\n  operationId: createConversion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/domains\n  method: post\n  operationId: createDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/get_link/{id}\n  method: get\n  operationId: getWorkspaceLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/link\n  method: post\n  operationId: createOrUpdateLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /api/v1/link/{id}\n  method: get\n  operationId: getLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/link/{link_id}/webhooks\n  method: get\n  operationId: listLinkWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/link/{link_id}/webhooks\n  method: post\n  operationId: subscribeWebhookToLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/link/{link_id}/webhooks/{hook_id}\n  method: delete\n  operationId: unsubscribeWebhookFromLink\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/links\n  method: post\n  operationId: bulkCreateOrUpdateLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspace_id}/clicks\n  method: get\n  operationId: getClicks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspace/{workspace_id}/clicks/counters/{counter}\n  method: get\n  operationId: getClickCounters\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspace/{workspace_id}/domains\n  method: get\n  operationId: listDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspace/{workspace_id}/domains\n  method: post\n  operationId: createDomainInWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspace_id}/domains/{domain_id}\n  method: delete\n  operationId: deleteDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspace_id}/domains/{id}/favicon\n  method: patch\n  operationId: updateDomainFavicon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspace_id}/links\n  method: delete\n  operationId: deleteLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspace_id}/links\n  method: post\n  operationId: createOrUpdateWorkspaceLink\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspace_id}/links/export\n  method: get\n  operationId: exportLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspace/{workspace_id}/links/restore\n  method: post\n  operationId: restoreLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspace_id}/links/{id}\n  method: delete\n  operationId: deleteLink\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspace_id}/list_links\n  method: get\n  operationId: listLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspace/{workspace_id}/webhooks\n  method: get\n  operationId: listWorkspaceWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspace/{workspace_id}/webhooks\n  method: post\n  operationId: subscribeWebhookToWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspace_id}/webhooks/{hook_id}\n  method: delete\n  operationId: unsubscribeWebhookFromWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspaces\n  method: get\n  operationId: listWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/linklyhq-com/agentic-access/linklyhq-com-agentic-access.yml
summary_line: 26 operations · 15 acting
tags:
- URL Shorteners
- Link Tracking
- Analytics
- Branded Links
- QR Codes
- Company
---
