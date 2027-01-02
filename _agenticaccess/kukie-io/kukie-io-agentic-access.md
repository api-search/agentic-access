---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 27
api_specs:
- filename: kukie-io-accessibility-widget-api-openapi.yml
  format: yaml
  label: Kukie.io Accessibility widget API
  slug: kukie-io-accessibility-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-accessibility-widget-api-openapi.yml
- filename: kukie-io-account-api-openapi.yml
  format: yaml
  label: Kukie.io Account API
  slug: kukie-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-account-api-openapi.yml
- filename: kukie-io-banner-api-openapi.yml
  format: yaml
  label: Kukie.io Banner API
  slug: kukie-io-banner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-banner-api-openapi.yml
- filename: kukie-io-consent-api-openapi.yml
  format: yaml
  label: Kukie.io Consent API
  slug: kukie-io-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-consent-api-openapi.yml
- filename: kukie-io-cookies-api-openapi.yml
  format: yaml
  label: Kukie.io Cookies API
  slug: kukie-io-cookies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-cookies-api-openapi.yml
- filename: kukie-io-events-api-openapi.yml
  format: yaml
  label: Kukie.io Events API
  slug: kukie-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-events-api-openapi.yml
- filename: kukie-io-kukie-io-api-api-openapi.yml
  format: yaml
  label: Kukie.io Kukie.io API
  slug: kukie-io-kukie-io-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-kukie-io-api-api-openapi.yml
- filename: kukie-io-openapi-json-api-openapi.yml
  format: yaml
  label: Kukie.io Openapi.json API
  slug: kukie-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-openapi-json-api-openapi.yml
- filename: kukie-io-region-rules-api-openapi.yml
  format: yaml
  label: Kukie.io Region rules API
  slug: kukie-io-region-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-region-rules-api-openapi.yml
- filename: kukie-io-scan-reports-api-openapi.yml
  format: yaml
  label: Kukie.io Scan reports API
  slug: kukie-io-scan-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-scan-reports-api-openapi.yml
- filename: kukie-io-scans-api-openapi.yml
  format: yaml
  label: Kukie.io Scans API
  slug: kukie-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-scans-api-openapi.yml
- filename: kukie-io-sites-api-openapi.yml
  format: yaml
  label: Kukie.io Sites API
  slug: kukie-io-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-sites-api-openapi.yml
- filename: kukie-io-webhooks-api-openapi.yml
  format: yaml
  label: Kukie.io Webhooks API
  slug: kukie-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 27
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kukie.io Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhook-endpoints/{endpointId}/test
operation_count: 46
overview: 'Kukie.io exposes 46 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read, 18 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kukie.io
provider_slug: kukie-io
slug: kukie-io-agentic-access
source_filename: kukie-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/kukie-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    connected: 27\n    acting: 19\n  by_consequence:\n    read: 27\n    write: 18\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1\n  method: get\n  operationId: root\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schemas/scan-report-1.json\n  method:\
  \ get\n  operationId: schemas.scan-report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: get\n  operationId: account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites\n  method: get\n  operationId: sites.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites\n  method: post\n  operationId: sites.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{siteKey}\n  method: get\n  operationId: sites.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{siteKey}\n  method: patch\n  operationId: sites.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{siteKey}\n  method: delete\n  operationId: sites.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{siteKey}/installation-check\n  method: post\n  operationId: sites.installation-check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{siteKey}/banner\n  method: get\n  operationId: sites.banner.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{siteKey}/banner\n  method: patch\n  operationId: sites.banner.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{siteKey}/banner/texts\n  method: get\n  operationId: sites.banner.texts.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{siteKey}/banner/texts/{locale}\n  method: get\n  operationId: sites.banner.texts.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{siteKey}/banner/texts/{locale}\n  method: put\n  operationId: sites.banner.texts.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{siteKey}/region-rules\n  method: get\n  operationId:\
  \ sites.region-rules.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{siteKey}/region-rules\n  method: post\n  operationId: sites.region-rules.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{siteKey}/region-rules/{regionCode}\n  method: get\n  operationId: sites.region-rules.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{siteKey}/region-rules/{regionCode}\n  method: patch\n  operationId: sites.region-rules.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{siteKey}/region-rules/{regionCode}\n  method: delete\n  operationId: sites.region-rules.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{siteKey}/cookies\n  method: get\n  operationId: sites.cookies.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{siteKey}/categories\n  method: get\n  operationId: sites.categories.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{siteKey}/cookies/categorise\n  method: post\n  operationId: sites.cookies.categorise\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{siteKey}/accessibility-widget\n  method: get\n  operationId: sites.accessibility-widget.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{siteKey}/accessibility-widget\n  method: patch\n  operationId: sites.accessibility-widget.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{siteKey}/accessibility-widget/texts\n  method: get\n  operationId: sites.accessibility-widget.texts.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{siteKey}/accessibility-widget/texts/{locale}\n  method: put\n  operationId: sites.accessibility-widget.texts.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{siteKey}/scans\n  method: post\n  operationId: sites.scans.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{siteKey}/scans\n  method: get\n  operationId: sites.scans.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{siteKey}/scans/{scanId}\n  method: get\n  operationId: sites.scans.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{siteKey}/scans/{scanId}/cookies\n  method: get\n  operationId: sites.scans.cookies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{siteKey}/scans/{scanId}/report\n  method: get\n  operationId: sites.scans.report\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{siteKey}/scans/{scanId}/report/pdf\n  method: get\n  operationId: sites.scans.report.pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{siteKey}/consent-records/{consentId}\n  method: get\n  operationId: sites.consent-records.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{siteKey}/consent-stats\n  method: get\n  operationId: sites.consent-stats.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{siteKey}/copy-settings\n  method: post\n  operationId: sites.copy-settings\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints\n  method: get\n  operationId: webhook-endpoints.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-endpoints\n  method: post\n  operationId: webhook-endpoints.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{endpointId}\n  method: get\n  operationId: webhook-endpoints.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-endpoints/{endpointId}\n  method: patch\n  operationId: webhook-endpoints.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{endpointId}\n  method: delete\n  operationId: webhook-endpoints.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{endpointId}/rotate-secret\n  method: post\n  operationId: webhook-endpoints.rotate-secret\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{endpointId}/test\n  method: post\n  operationId: webhook-endpoints.test\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events\n  method: get\n  operationId: events.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{eventId}\n  method: get\n  operationId: events.show\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kukie-io/agentic-access/kukie-io-agentic-access.yml
summary_line: 46 operations · 19 acting
tags:
- Cookie Consent
- GDPR
- CCPA
- Consent Management
- Privacy
- Cookie Scanner
- Analytics
---
