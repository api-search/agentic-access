---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 9
api_specs:
- filename: mentionsapi-com-ask-api-openapi.yml
  format: yaml
  label: MentionsAPI Ask API
  slug: mentionsapi-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-ask-api-openapi.yml
- filename: mentionsapi-com-billing-api-openapi.yml
  format: yaml
  label: MentionsAPI Billing API
  slug: mentionsapi-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-billing-api-openapi.yml
- filename: mentionsapi-com-check-api-openapi.yml
  format: yaml
  label: MentionsAPI Check API
  slug: mentionsapi-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-check-api-openapi.yml
- filename: mentionsapi-com-compare-api-openapi.yml
  format: yaml
  label: MentionsAPI Compare API
  slug: mentionsapi-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-compare-api-openapi.yml
- filename: mentionsapi-com-discover-api-openapi.yml
  format: yaml
  label: MentionsAPI Discover API
  slug: mentionsapi-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-discover-api-openapi.yml
- filename: mentionsapi-com-extract-brands-api-openapi.yml
  format: yaml
  label: MentionsAPI Extract Brands API
  slug: mentionsapi-com-extract-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-extract-brands-api-openapi.yml
- filename: mentionsapi-com-health-api-openapi.yml
  format: yaml
  label: MentionsAPI Health API
  slug: mentionsapi-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-health-api-openapi.yml
- filename: mentionsapi-com-keys-api-openapi.yml
  format: yaml
  label: MentionsAPI Keys API
  slug: mentionsapi-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-keys-api-openapi.yml
- filename: mentionsapi-com-mentions-api-openapi.yml
  format: yaml
  label: MentionsAPI Mentions API
  slug: mentionsapi-com-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-mentions-api-openapi.yml
- filename: mentionsapi-com-monitors-api-openapi.yml
  format: yaml
  label: MentionsAPI Monitors API
  slug: mentionsapi-com-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-monitors-api-openapi.yml
- filename: mentionsapi-com-usage-api-openapi.yml
  format: yaml
  label: MentionsAPI Usage API
  slug: mentionsapi-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-usage-api-openapi.yml
- filename: mentionsapi-com-watch-api-openapi.yml
  format: yaml
  label: MentionsAPI Watch API
  slug: mentionsapi-com-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-watch-api-openapi.yml
- filename: mentionsapi-com-webhooks-api-openapi.yml
  format: yaml
  label: MentionsAPI Webhooks API
  slug: mentionsapi-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionsapi-com/openapi/mentionsapi-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 9
  safety-critical: 1
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: MentionsAPI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/keys/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/stripe/subscribe
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/stripe/topup
operation_count: 28
overview: 'MentionsAPI exposes 28 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 16 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MentionsAPI
provider_slug: mentionsapi-com
slug: mentionsapi-com-agentic-access
source_filename: mentionsapi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/mentionsapi-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    acting: 19\n    connected: 9\n  by_consequence:\n    write: 16\n    read: 9\n    safety-critical: 1\n    physical: 2\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/ask\n  method: post\n  operationId: createAsk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ask/{id}\n  method: get\n  operationId: getAskById\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/extract_brands\n  method: post\n  operationId: extractBrands\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mentions/search\n  method: get\n  operationId: searchMentions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mentions/crawl\n  method: post\n  operationId: crawlMentions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check\n  method: post\n  operationId: createCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/discover\n  method: post\n  operationId: createDiscover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compare\n  method: post\n  operationId: createCompare\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watch\n  method: post\n  operationId: createWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watch/{id}\n  method: get\n  operationId: getWatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watch/{id}\n  method: delete\n  operationId: deleteWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: get\n  operationId: listKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: createKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{id}\n  method: delete\n  operationId: revokeKey\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}\n  method: patch\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/monitors\n  method: get\n  operationId: listMonitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/monitors\n  method: post\n  operationId: createMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/monitors/{id}\n  method: get\n  operationId: getMonitor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/monitors/{id}\n  method: patch\n  operationId: updateMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/monitors/{id}\n  method: delete\n  operationId: deleteMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /v1/stripe/subscribe\n  method: post\n  operationId: createSubscriptionCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/stripe/topup\n  method: post\n  operationId: createTopupCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/stripe/portal\n  method: post\n  operationId: createBillingPortal\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/mentionsapi-com/agentic-access/mentionsapi-com-agentic-access.yml
summary_line: 28 operations · 19 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Brand Monitoring
- Search Visibility
- Developer Tools
---
