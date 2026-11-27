---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 12
api_specs:
- filename: gajo-io-a-b-templates-api-openapi.yml
  format: yaml
  label: Gajo A/B Templates API
  slug: gajo-io-a-b-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gajo-io/openapi/gajo-io-a-b-templates-api-openapi.yml
- filename: gajo-io-account-api-openapi.yml
  format: yaml
  label: Gajo Account API
  slug: gajo-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gajo-io/openapi/gajo-io-account-api-openapi.yml
- filename: gajo-io-analytics-api-openapi.yml
  format: yaml
  label: Gajo Analytics API
  slug: gajo-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gajo-io/openapi/gajo-io-analytics-api-openapi.yml
- filename: gajo-io-app-links-api-openapi.yml
  format: yaml
  label: Gajo App Links API
  slug: gajo-io-app-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gajo-io/openapi/gajo-io-app-links-api-openapi.yml
- filename: gajo-io-bindings-api-openapi.yml
  format: yaml
  label: Gajo Bindings API
  slug: gajo-io-bindings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gajo-io/openapi/gajo-io-bindings-api-openapi.yml
- filename: gajo-io-route-templates-api-openapi.yml
  format: yaml
  label: Gajo Route Templates API
  slug: gajo-io-route-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gajo-io/openapi/gajo-io-route-templates-api-openapi.yml
- filename: gajo-io-routing-rules-api-openapi.yml
  format: yaml
  label: Gajo Routing Rules API
  slug: gajo-io-routing-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gajo-io/openapi/gajo-io-routing-rules-api-openapi.yml
- filename: gajo-io-urls-api-openapi.yml
  format: yaml
  label: Gajo URLs API
  slug: gajo-io-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gajo-io/openapi/gajo-io-urls-api-openapi.yml
consequence_counts:
  read: 12
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Gajo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 33
overview: 'Gajo exposes 33 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 21 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gajo
provider_slug: gajo-io
slug: gajo-io-agentic-access
source_filename: gajo-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/gajo-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 12\n    acting: 21\n  by_consequence:\n    read: 12\n    write: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shorten\n  method: post\n  operationId: shortenUrl\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shorten/batch\n  method: post\n  operationId: shortenUrlBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /urls\n  method: get\n  operationId: listUrls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /urls/{code}\n  method: get\n  operationId: getUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /urls/{code}\n  method: put\n  operationId: updateUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /urls/{code}\n  method: delete\n  operationId: deactivateUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /urls/{code}/reactivate\n  method: post\n  operationId: reactivateUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /urls/{code}/stats\n  method: get\n  operationId: getUrlStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /app-links\n  method: post\n  operationId: createAppLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /urls/{code}/app-link\n  method: get\n  operationId: getAppLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /urls/{code}/app-link\n  method: put\n  operationId: updateAppLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /urls/{code}/routing\n  method: get\n  operationId: getRoutingRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /urls/{code}/routing\n  method: post\n  operationId: createRoutingRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /urls/{code}/routing\n  method: delete\n  operationId: deleteAllRoutingRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /urls/{code}/routing/{ruleId}\n  method: put\n  operationId: updateRoutingRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /urls/{code}/routing/{ruleId}\n  method: delete\n  operationId: deleteRoutingRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /route-templates\n  method: get\n  operationId: listRouteTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /route-templates\n  method: post\n  operationId: createRouteTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /route-templates/{name}\n  method: get\n  operationId: getRouteTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /route-templates/{name}\n  method: put\n  operationId: updateRouteTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /route-templates/{name}\n  method: patch\n  operationId: renameRouteTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /route-templates/{name}\n  method: delete\n  operationId: deleteRouteTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ab-templates\n  method: get\n  operationId: listAbTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ab-templates\n  method: post\n\
  \  operationId: createAbTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ab-templates/{name}\n  method: get\n  operationId: getAbTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ab-templates/{name}\n  method: put\n  operationId: updateAbTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ab-templates/{name}\n  method: patch\n  operationId: renameAbTemplate\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ab-templates/{name}\n  method: delete\n  operationId: deleteAbTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /urls/{code}/binding\n  method: get\n  operationId: getUrlBinding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /urls/{code}/binding\n  method: post\n  operationId: bindUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /urls/{code}/binding\n  method: delete\n  operationId: unbindUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/gajo-io/agentic-access/gajo-io-agentic-access.yml
summary_line: 33 operations · 21 acting
tags:
- URL Shorteners
- Analytics
- Developer Tool
---
