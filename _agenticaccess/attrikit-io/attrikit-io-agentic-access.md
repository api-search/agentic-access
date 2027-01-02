---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 23
api_specs:
- filename: attrikit-io-api-keys-api-openapi.yml
  format: yaml
  label: AttriKit API keys API
  slug: attrikit-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-api-keys-api-openapi.yml
- filename: attrikit-io-apps-api-openapi.yml
  format: yaml
  label: AttriKit Apps API
  slug: attrikit-io-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-apps-api-openapi.yml
- filename: attrikit-io-decisions-api-openapi.yml
  format: yaml
  label: AttriKit Decisions API
  slug: attrikit-io-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-decisions-api-openapi.yml
- filename: attrikit-io-discovery-api-openapi.yml
  format: yaml
  label: AttriKit Discovery API
  slug: attrikit-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-discovery-api-openapi.yml
- filename: attrikit-io-exports-api-openapi.yml
  format: yaml
  label: AttriKit Exports API
  slug: attrikit-io-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-exports-api-openapi.yml
- filename: attrikit-io-identity-api-openapi.yml
  format: yaml
  label: AttriKit Identity API
  slug: attrikit-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-identity-api-openapi.yml
- filename: attrikit-io-integrations-api-openapi.yml
  format: yaml
  label: AttriKit Integrations API
  slug: attrikit-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-integrations-api-openapi.yml
- filename: attrikit-io-links-api-openapi.yml
  format: yaml
  label: AttriKit Links API
  slug: attrikit-io-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-links-api-openapi.yml
- filename: attrikit-io-reporting-api-openapi.yml
  format: yaml
  label: AttriKit Reporting API
  slug: attrikit-io-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-reporting-api-openapi.yml
- filename: attrikit-io-server-events-api-openapi.yml
  format: yaml
  label: AttriKit Server events API
  slug: attrikit-io-server-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-server-events-api-openapi.yml
- filename: attrikit-io-spend-api-openapi.yml
  format: yaml
  label: AttriKit Spend API
  slug: attrikit-io-spend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-spend-api-openapi.yml
- filename: attrikit-io-webhooks-api-openapi.yml
  format: yaml
  label: AttriKit Webhooks API
  slug: attrikit-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-webhooks-api-openapi.yml
- filename: attrikit-io-workspace-api-openapi.yml
  format: yaml
  label: AttriKit Workspace API
  slug: attrikit-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-workspace-api-openapi.yml
consequence_counts:
  physical: 1
  read: 23
  safety-critical: 2
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: AttriKit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/api-keys/{keyId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/v1/links/{linkId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/apps/{appId}/events
operation_count: 41
overview: 'AttriKit exposes 41 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 15 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AttriKit
provider_slug: attrikit-io
slug: attrikit-io-agentic-access
source_filename: attrikit-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/attrikit-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 23\n    acting: 18\n  by_consequence:\n    read: 23\n    write: 15\n    physical: 1\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1\n  method: get\n  operationId: discoverManagementApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/whoami\n  method: get\n  operationId: getCurrentKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/apps\n  method: get\n  operationId: listApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/apps\n  method: post\n  operationId: createApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/apps/{appId}\n  method: get\n  operationId: getApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/apps/{appId}\n  method: patch\n  operationId: updateApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/apps/{appId}\n  method: delete\n  operationId: deleteApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/apps/{appId}/publishable-key\n  method: get\n  operationId: getPublishableKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/apps/{appId}/publishable-key\n  method: post\n  operationId: rotatePublishableKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/apps/{appId}/revenuecat\n  method: get\n  operationId: getRevenueCatIntegration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/apps/{appId}/revenuecat\n  method: put\n  operationId: setRevenueCatIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/apps/{appId}/apple-notifications\n  method: get\n  operationId: getAppleNotificationsIntegration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/apps/{appId}/attribution/lookup\n\
  \  method: post\n  operationId: lookupCustomerAttribution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/apps/{appId}/deliveries\n  method: get\n  operationId: listEventDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/apps/{appId}/events\n  method: post\n  operationId: sendServerEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/api-keys\n  method: get\n  operationId: listManagementKeys\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/api-keys\n  method: post\n  operationId: createManagementKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/api-keys/{keyId}\n  method: delete\n  operationId: revokeManagementKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/links\n  method: get\n  operationId: listLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/links\n  method: post\n  operationId: createLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/links/{linkId}\n  method: patch\n  operationId: updateLinkStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/decisions\n  method: get\n  operationId: listDecisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/decisions\n  method: post\n  operationId: recordDecision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/overview\n  method: get\n  operationId: getOverviewReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/traffic-integrity\n  method: get\n  operationId: getTrafficIntegrity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/campaigns\n  method: get\n  operationId: listCampaignReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/ads\n  method: get\n  operationId: listAdReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/spend\n  method: get\n  operationId: listSpend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/spend\n  method: post\n  operationId: importSpend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/integrations\n  method: get\n  operationId: listIntegrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations\n  method: post\n  operationId: createIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integrations/{connectionId}\n  method: patch\n  operationId: updateIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/integrations/{connectionId}\n  method: delete\n  operationId: deleteIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integrations/{connectionId}/dataset-quality\n  method: get\n  operationId: getIntegrationDatasetQuality\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{subscriptionId}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/export\n  method: get\n  operationId: exportData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspace/usage-cap\n  method: get\n  operationId: getUsageCap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/workspace/usage-cap\n  method: patch\n  operationId: setUsageCap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/attrikit-io/agentic-access/attrikit-io-agentic-access.yml
summary_line: 41 operations · 18 acting · 2 human-in-the-loop
tags:
- Company
- Mobile Attribution
- Marketing Analytics
- Advertising
- iOS
- Android
- MCP
- Webhook
---
