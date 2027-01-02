---
acting_count: 41
action_class_counts:
  acting: 41
  connected: 26
api_specs:
- filename: rebulk-alert-rules-api-openapi.yml
  format: yaml
  label: Rebulk Alert Rules API
  slug: rebulk-alert-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-alert-rules-api-openapi.yml
- filename: rebulk-authentication-api-openapi.yml
  format: yaml
  label: Rebulk Authentication API
  slug: rebulk-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-authentication-api-openapi.yml
- filename: rebulk-blueprint-api-openapi.yml
  format: yaml
  label: Rebulk Blueprint API
  slug: rebulk-blueprint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-blueprint-api-openapi.yml
- filename: rebulk-content-api-openapi.yml
  format: yaml
  label: Rebulk Content API
  slug: rebulk-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-content-api-openapi.yml
- filename: rebulk-customer-portal-api-openapi.yml
  format: yaml
  label: Rebulk Customer Portal API
  slug: rebulk-customer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-customer-portal-api-openapi.yml
- filename: rebulk-deliveries-api-openapi.yml
  format: yaml
  label: Rebulk Deliveries API
  slug: rebulk-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-deliveries-api-openapi.yml
- filename: rebulk-docs-api-openapi.yml
  format: yaml
  label: Rebulk Docs API
  slug: rebulk-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-docs-api-openapi.yml
- filename: rebulk-ingest-api-openapi.yml
  format: yaml
  label: Rebulk Ingest API
  slug: rebulk-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-ingest-api-openapi.yml
- filename: rebulk-lead-intake-api-openapi.yml
  format: yaml
  label: Rebulk Lead intake API
  slug: rebulk-lead-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-lead-intake-api-openapi.yml
- filename: rebulk-materials-api-openapi.yml
  format: yaml
  label: Rebulk Materials API
  slug: rebulk-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-materials-api-openapi.yml
- filename: rebulk-notifications-api-openapi.yml
  format: yaml
  label: Rebulk Notifications API
  slug: rebulk-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-notifications-api-openapi.yml
- filename: rebulk-push-devices-api-openapi.yml
  format: yaml
  label: Rebulk Push Devices API
  slug: rebulk-push-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-push-devices-api-openapi.yml
- filename: rebulk-reference-api-openapi.yml
  format: yaml
  label: Rebulk Reference API
  slug: rebulk-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-reference-api-openapi.yml
- filename: rebulk-sites-api-openapi.yml
  format: yaml
  label: Rebulk Sites API
  slug: rebulk-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-sites-api-openapi.yml
- filename: rebulk-usage-api-openapi.yml
  format: yaml
  label: Rebulk Usage API
  slug: rebulk-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-usage-api-openapi.yml
- filename: rebulk-webhooks-api-openapi.yml
  format: yaml
  label: Rebulk Webhooks API
  slug: rebulk-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 26
  safety-critical: 2
  write: 37
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Rebulk Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /{org_slug}/customer_portal/customers/{customer_public_id}/webhooks/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /{org_slug}/sites/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /{org_slug}/sites/{site_id}/delivery_events/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /{org_slug}/sites/{site_id}/rois/{roi_id}/alert_rules/{id}/test
operation_count: 67
overview: 'Rebulk exposes 67 API operations that an AI agent could call, of which 41 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read, 37 write, 2 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rebulk
provider_slug: rebulk
slug: rebulk-agentic-access
source_filename: rebulk-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/rebulk-agent-surface-openapi.yml, openapi/rebulk-transload-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 67\n  by_action_class:\n    connected: 26\n    acting: 41\n  by_consequence:\n    read: 26\n    write: 37\n    safety-critical: 2\n    physical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /{path}\n  method: get\n  operationId: getPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /md\n  method: get\n  operationId: getHomepageAsMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /md/{path}\n  method: get\n  operationId: getPageAsMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId: getSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /robots.txt\n  method: get\n  operationId: getRobotsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiDocument\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/early-access\n  method: post\n  operationId: requestEarlyAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/facility-lead\n  method: post\n  operationId: requestFacilityAvailability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/planner-lead\n  method: post\n  operationId: requestRailFeasibilityReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/terminal-lead\n  method: post\n  operationId: requestTerminalWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /capabilities\n  method: get\n  operationId: getCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feature_flags\n  method: get\n  operationId: getFeatureFlags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /swagger\n  method:\
  \ get\n  operationId: getSwaggerUi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /session\n  method: post\n  operationId: createSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /session\n  method: get\n  operationId: getSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /session\n  method: delete\n  operationId: destroySession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /session/google\n  method: post\n  operationId: createGoogleSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /session/web_handoff\n  method: post\n  operationId: createWebHandoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /registration\n  method: post\n  operationId: createRegistration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /push_devices\n  method: post\n  operationId: createPushDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /push_devices/{token}\n  method: delete\n  operationId: destroyPushDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ingest/scale_events\n  method: post\n  operationId: ingestScaleEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ingest/email\n  method: post\n  operationId: ingestEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ingest/whatsapp\n  method: post\n  operationId: ingestWhatsapp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quickbooks/webhooks\n  method: post\n  operationId: ingestQuickbooksWebhook\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{org_slug}/material_types\n  method: get\n  operationId: listMaterialTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{org_slug}/material_types\n  method: post\n  operationId: createMaterialType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{org_slug}/sites\n  method: get\n  operationId: listSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{org_slug}/sites\n  method: post\n  operationId: createSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{org_slug}/sites/{id}\n  method: get\n  operationId: getSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{org_slug}/sites/{id}\n  method: patch\n  operationId: updateSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{org_slug}/sites/{id}\n\
  \  method: delete\n  operationId: destroySite\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /{org_slug}/sites/{site_id}/rois/{roi_id}/alert_rules\n  method: get\n  operationId: listAlertRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{org_slug}/sites/{site_id}/rois/{roi_id}/alert_rules\n  method: post\n  operationId: createAlertRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /{org_slug}/sites/{site_id}/rois/{roi_id}/alert_rules/{id}\n  method: patch\n  operationId: updateAlertRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{org_slug}/sites/{site_id}/rois/{roi_id}/alert_rules/{id}\n  method: delete\n  operationId: destroyAlertRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{org_slug}/sites/{site_id}/rois/{roi_id}/alert_rules/{id}/test\n  method: post\n  operationId: testAlertRule\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{org_slug}/sites/{site_id}/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{org_slug}/sites/{site_id}/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{org_slug}/sites/{site_id}/webhooks/{id}\n  method: patch\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{org_slug}/sites/{site_id}/webhooks/{id}\n  method: delete\n  operationId: destroyWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{org_slug}/sites/{site_id}/webhooks/{id}/deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{org_slug}/customer_portal/customers/{customer_public_id}/snapshot\n  method: get\n  operationId: getCustomerPortalSnapshot\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{org_slug}/customer_portal/customers/{customer_public_id}/webhooks\n  method: get\n  operationId: listCustomerPortalWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{org_slug}/customer_portal/customers/{customer_public_id}/webhooks\n  method: post\n  operationId: createCustomerPortalWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{org_slug}/customer_portal/customers/{customer_public_id}/webhooks/{id}\n  method: delete\n  operationId: destroyCustomerPortalWebhook\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /{org_slug}/sites/{site_id}/notification_preference\n  method: get\n  operationId: getNotificationPreference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{org_slug}/sites/{site_id}/notification_preference\n  method: patch\n  operationId: updateNotificationPreference\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{org_slug}/sites/{site_id}/notification_settings\n\
  \  method: patch\n  operationId: updateNotificationSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{org_slug}/sites/{site_id}/usage_entries\n  method: get\n  operationId: listUsageEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{org_slug}/sites/{site_id}/usage_entries\n  method: post\n  operationId: createUsageEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{org_slug}/sites/{site_id}/usage_entries/{id}\n\
  \  method: delete\n  operationId: destroyUsageEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{org_slug}/sites/{site_id}/delivery_events\n  method: get\n  operationId: listDeliveryEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{org_slug}/sites/{site_id}/delivery_events/test\n  method: post\n  operationId: testDeliveryEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /blueprint/report_emails\n  method: post\n  operationId: createBlueprintReportEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blueprint/session\n  method: post\n  operationId: createBlueprintSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blueprint/session\n  method: get\n  operationId: getBlueprintSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blueprint/session\n\
  \  method: delete\n  operationId: destroyBlueprintSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blueprint/blueprints\n  method: get\n  operationId: listBlueprints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blueprint/blueprints\n  method: post\n  operationId: createBlueprint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blueprint/blueprints/{id}\n  method: get\n  operationId: getBlueprint\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blueprint/blueprints/{id}\n  method: patch\n  operationId: updateBlueprint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blueprint/blueprints/{id}\n  method: delete\n  operationId: destroyBlueprint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blueprint/shares\n  method: post\n  operationId: createBlueprintShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blueprint/shares/{token}\n  method: get\n  operationId: getBlueprintShare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blueprint/shares/{token}\n  method: patch\n  operationId: updateBlueprintShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rebulk/agentic-access/rebulk-agentic-access.yml
summary_line: 67 operations · 41 acting · 2 human-in-the-loop
tags:
- Company
- Rail
- Logistics
- Transload
- Bulk Materials
- Supply Chain
- Inventory
- Y Combinator
- MCP
---
