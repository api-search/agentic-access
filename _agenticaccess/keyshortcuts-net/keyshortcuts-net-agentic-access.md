---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 21
api_specs:
- filename: keyshortcuts-net-analytics-api-openapi.yml
  format: yaml
  label: KeyShortcuts Analytics API
  slug: keyshortcuts-net-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-analytics-api-openapi.yml
- filename: keyshortcuts-net-apps-api-openapi.yml
  format: yaml
  label: KeyShortcuts Apps API
  slug: keyshortcuts-net-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-apps-api-openapi.yml
- filename: keyshortcuts-net-comparison-api-openapi.yml
  format: yaml
  label: KeyShortcuts Comparison API
  slug: keyshortcuts-net-comparison-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-comparison-api-openapi.yml
- filename: keyshortcuts-net-copy-counts-api-openapi.yml
  format: yaml
  label: KeyShortcuts Copy Counts API
  slug: keyshortcuts-net-copy-counts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-copy-counts-api-openapi.yml
- filename: keyshortcuts-net-feedback-api-openapi.yml
  format: yaml
  label: KeyShortcuts Feedback API
  slug: keyshortcuts-net-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-feedback-api-openapi.yml
- filename: keyshortcuts-net-health-api-openapi.yml
  format: yaml
  label: KeyShortcuts Health API
  slug: keyshortcuts-net-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-health-api-openapi.yml
- filename: keyshortcuts-net-mcp-api-openapi.yml
  format: yaml
  label: KeyShortcuts MCP API
  slug: keyshortcuts-net-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-mcp-api-openapi.yml
- filename: keyshortcuts-net-outreach-api-openapi.yml
  format: yaml
  label: KeyShortcuts Outreach API
  slug: keyshortcuts-net-outreach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-outreach-api-openapi.yml
- filename: keyshortcuts-net-pageviews-api-openapi.yml
  format: yaml
  label: KeyShortcuts Pageviews API
  slug: keyshortcuts-net-pageviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-pageviews-api-openapi.yml
- filename: keyshortcuts-net-personalized-api-openapi.yml
  format: yaml
  label: KeyShortcuts Personalized API
  slug: keyshortcuts-net-personalized-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-personalized-api-openapi.yml
- filename: keyshortcuts-net-reverse-lookup-api-openapi.yml
  format: yaml
  label: KeyShortcuts Reverse Lookup API
  slug: keyshortcuts-net-reverse-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-reverse-lookup-api-openapi.yml
- filename: keyshortcuts-net-schools-api-openapi.yml
  format: yaml
  label: KeyShortcuts Schools API
  slug: keyshortcuts-net-schools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-schools-api-openapi.yml
- filename: keyshortcuts-net-search-api-openapi.yml
  format: yaml
  label: KeyShortcuts Search API
  slug: keyshortcuts-net-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-search-api-openapi.yml
- filename: keyshortcuts-net-semantic-actions-api-openapi.yml
  format: yaml
  label: KeyShortcuts Semantic Actions API
  slug: keyshortcuts-net-semantic-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-semantic-actions-api-openapi.yml
- filename: keyshortcuts-net-sources-api-openapi.yml
  format: yaml
  label: KeyShortcuts Sources API
  slug: keyshortcuts-net-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-sources-api-openapi.yml
- filename: keyshortcuts-net-stack-export-api-openapi.yml
  format: yaml
  label: KeyShortcuts Stack Export API
  slug: keyshortcuts-net-stack-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-stack-export-api-openapi.yml
- filename: keyshortcuts-net-teams-api-openapi.yml
  format: yaml
  label: KeyShortcuts Teams API
  slug: keyshortcuts-net-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-teams-api-openapi.yml
- filename: keyshortcuts-net-translation-api-openapi.yml
  format: yaml
  label: KeyShortcuts Translation API
  slug: keyshortcuts-net-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyshortcuts-net/openapi/keyshortcuts-net-translation-api-openapi.yml
consequence_counts:
  physical: 4
  read: 21
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: KeyShortcuts Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /personalized/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /schools/admin/inquiries/{inquiryId}/invoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /schools/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /teams/leads
operation_count: 44
overview: 'KeyShortcuts exposes 44 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 19 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: KeyShortcuts
provider_slug: keyshortcuts-net
slug: keyshortcuts-net-agentic-access
source_filename: keyshortcuts-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/keyshortcuts-net-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    acting: 23\n    connected: 21\n  by_consequence:\n    write: 19\n    read: 21\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /pageviews\n  method: post\n  operationId: recordPageView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pageviews/confirm\n  method: post\n  operationId: confirmVisitorActivity\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pageviews/summary\n  method: get\n  operationId: getTrafficSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback\n  method: post\n  operationId: submitContactFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /analytics/conversion-summary\n  method: get\n  operationId: getConversionSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /copy-counts\n  method: get\n  operationId: getCopyCounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /copy-counts/{shortcutId}/increment\n  method: post\n  operationId: incrementCopyCount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /copy-counts/trending\n  method: get\n  operationId: getTrendingCounts\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stacks/pdf\n  method: post\n  operationId: exportShortcutStack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps\n  method: get\n  operationId: listShortcutApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{slug}\n  method: get\n  operationId: getApplicationShortcuts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchPublicShortcuts\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /actions/{slug}\n  method: get\n  operationId: getSemanticAction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys/{shortcut}\n  method: get\n  operationId: lookupPublicKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare\n  method: get\n  operationId: compareReviewedShortcuts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /translate\n  method: get\n  operationId: translateReviewedShortcut\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sources/{id}\n  method: get\n\
  \  operationId: getShortcutSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: callShortcutMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/leads\n  method: post\n  operationId: submitTeamInquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /personalized/checkout\n  method: post\n  operationId: createPersonalizedCheckout\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /personalized/order\n  method: get\n  operationId: getPersonalizedOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /personalized/pdf\n  method: get\n  operationId: downloadPersonalizedPdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outreach\n  method: get\n  operationId: getOutreachDashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /outreach/settings\n  method: patch\n  operationId: updateOutreachSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outreach/import\n  method: post\n  operationId: importOutreachContacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outreach/preview/{id}\n  method: get\n  operationId: getOutreachPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outreach/suppression\n  method: post\n  operationId:\
  \ addOutreachSuppression\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outreach/run\n  method: post\n  operationId: runOutreach\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outreach/gmail/check\n  method: post\n  operationId: checkOutreachGmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /outreach/scheduler-key\n  method: post\n  operationId: createOutreachSchedulerKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outreach/tick\n  method: post\n  operationId: tickOutreach\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schools/config\n  method: get\n  operationId: getSchoolConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schools/checkout\n  method: post\n  operationId: startSchoolCheckout\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schools/access\n  method: post\n  operationId: redeemSchoolAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schools/license\n  method: get\n  operationId: getSchoolLicense\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schools/resources/{resourceId}/pdf\n  method: get\n  operationId: downloadSchoolResource\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schools/portal\n  method: post\n  operationId: openSchoolBillingPortal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schools/inquiries\n  method: post\n  operationId: submitSchoolInquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schools/admin\n  method: get\n  operationId: getSchoolAdmin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schools/admin/inquiries/{inquiryId}\n  method: patch\n  operationId: updateSchoolInquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schools/admin/inquiries/{inquiryId}/invoice\n  method: post\n  operationId: createDistrictInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schools/admin/inquiries/{inquiryId}/activate\n  method: post\n  operationId: activateDistrictLicense\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schools/admin/licenses/{licenseId}\n  method: patch\n  operationId: updateSchoolLicense\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/keyshortcuts-net/agentic-access/keyshortcuts-net-agentic-access.yml
summary_line: 44 operations · 23 acting
tags:
- Keyboard Shortcuts
- Productivity Tools
- Reference Guides
- Developer Resources
---
