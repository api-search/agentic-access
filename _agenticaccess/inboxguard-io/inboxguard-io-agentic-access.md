---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 21
api_specs:
- filename: inboxguard-io-account-api-openapi.yml
  format: yaml
  label: InboxGuard Account API
  slug: inboxguard-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxguard-io/openapi/inboxguard-io-account-api-openapi.yml
- filename: inboxguard-io-alerts-api-openapi.yml
  format: yaml
  label: InboxGuard Alerts API
  slug: inboxguard-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxguard-io/openapi/inboxguard-io-alerts-api-openapi.yml
- filename: inboxguard-io-domains-api-openapi.yml
  format: yaml
  label: InboxGuard Domains API
  slug: inboxguard-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxguard-io/openapi/inboxguard-io-domains-api-openapi.yml
- filename: inboxguard-io-integrations-api-openapi.yml
  format: yaml
  label: InboxGuard Integrations API
  slug: inboxguard-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxguard-io/openapi/inboxguard-io-integrations-api-openapi.yml
- filename: inboxguard-io-portfolio-api-openapi.yml
  format: yaml
  label: InboxGuard Portfolio API
  slug: inboxguard-io-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxguard-io/openapi/inboxguard-io-portfolio-api-openapi.yml
- filename: inboxguard-io-reports-api-openapi.yml
  format: yaml
  label: InboxGuard Reports API
  slug: inboxguard-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxguard-io/openapi/inboxguard-io-reports-api-openapi.yml
- filename: inboxguard-io-scanning-api-openapi.yml
  format: yaml
  label: InboxGuard Scanning API
  slug: inboxguard-io-scanning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxguard-io/openapi/inboxguard-io-scanning-api-openapi.yml
- filename: inboxguard-io-system-api-openapi.yml
  format: yaml
  label: InboxGuard System API
  slug: inboxguard-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxguard-io/openapi/inboxguard-io-system-api-openapi.yml
- filename: inboxguard-io-webhooks-api-openapi.yml
  format: yaml
  label: InboxGuard Webhooks API
  slug: inboxguard-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxguard-io/openapi/inboxguard-io-webhooks-api-openapi.yml
consequence_counts:
  read: 21
  safety-critical: 3
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: InboxGuard Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api-keys/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /domains/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /domains/{id}/share-link
operation_count: 40
overview: 'InboxGuard exposes 40 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 16 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: InboxGuard
provider_slug: inboxguard-io
slug: inboxguard-io-agentic-access
source_filename: inboxguard-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/inboxguard-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    connected: 21\n    acting: 19\n  by_consequence:\n    read: 21\n    write: 16\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scan-domain\n  method: post\n  operationId: scanDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scan-jobs\n  method: post\n  operationId: createScanJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scan-jobs/{id}\n  method: get\n  operationId: getScanJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /registrar-connections\n  method: get\n  operationId: listRegistrarConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notification-channels\n  method: get\n  operationId: listNotificationChannels\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notification-channels\n  method: post\n  operationId: createNotificationChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/snds\n  method: get\n  operationId: getSndsStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/snds\n  method: post\n  operationId: connectSnds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /integrations/snds\n  method: delete\n  operationId: disconnectSnds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/snds/ips\n  method: get\n  operationId: getSndsIpStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/inbox-placement\n  method: get\n  operationId: getInboxPlacementStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/inbox-placement\n  method: post\n  operationId: connectInboxPlacement\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/inbox-placement\n  method: delete\n  operationId: disconnectInboxPlacement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/inbox-placement/tests\n  method: get\n  operationId: listInboxPlacementTests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/inbox-placement/tests\n  method: post\n  operationId: startInboxPlacementTest\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/inbox-placement/tests/{id}\n  method: get\n  operationId: getInboxPlacementTest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{id}/share-link\n  method: post\n  operationId: createShareLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{id}/share-link\n  method: delete\n  operationId: revokeShareLink\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /analyze-headers\n  method: post\n  operationId: analyzeHeaders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains\n  method: get\n  operationId: listDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{id}\n  method: get\n  operationId: getDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /domains/{id}\n  method: delete\n  operationId: deleteDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /domains/{id}/dns-diff\n  method: get\n  operationId: getDnsDiff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{id}/dns-apply\n  method: post\n  operationId: applyDnsFix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{id}/report\n  method: get\n\
  \  operationId: getDeliverabilityReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{id}/report.pdf\n  method: get\n  operationId: getDeliverabilityReportPdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scans\n  method: get\n  operationId: listScans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{id}/dmarc-reports\n  method: get\n  operationId: getDmarcReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts\n  method: get\n  operationId: listAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts/{id}\n  method: patch\n  operationId: resolveAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/{id}\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /portfolio\n  method: get\n  operationId: getPortfolio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio/client-groups\n  method: get\n  operationId: listClientGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio/client-groups\n\
  \  method: post\n  operationId: createClientGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portfolio/client-groups/{id}\n  method: delete\n  operationId: deleteClientGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portfolio/domains/{id}/group\n  method: post\n  operationId: assignDomainClientGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/inboxguard-io/agentic-access/inboxguard-io-agentic-access.yml
summary_line: 40 operations · 19 acting · 3 human-in-the-loop
tags:
- Email Deliverability
- DMARC
- DNS Monitoring
- Authentication
- Security
---
