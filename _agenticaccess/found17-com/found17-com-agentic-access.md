---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 4
api_specs:
- filename: found17-com-compare-products-api-openapi.yml
  format: yaml
  label: Found17 Compare Products API
  slug: found17-com-compare-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-compare-products-api-openapi.yml
- filename: found17-com-health-api-openapi.yml
  format: yaml
  label: Found17 Health API
  slug: found17-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-health-api-openapi.yml
- filename: found17-com-quote-api-openapi.yml
  format: yaml
  label: Found17 Quote API
  slug: found17-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-quote-api-openapi.yml
- filename: found17-com-services-api-openapi.yml
  format: yaml
  label: Found17 Services API
  slug: found17-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-services-api-openapi.yml
- filename: found17-com-source-snapshot-api-openapi.yml
  format: yaml
  label: Found17 Source Snapshot API
  slug: found17-com-source-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-source-snapshot-api-openapi.yml
- filename: found17-com-source-watches-api-openapi.yml
  format: yaml
  label: Found17 Source Watches API
  slug: found17-com-source-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-source-watches-api-openapi.yml
- filename: found17-com-verify-claim-api-openapi.yml
  format: yaml
  label: Found17 Verify Claim API
  slug: found17-com-verify-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-verify-claim-api-openapi.yml
- filename: found17-com-web-qa-api-openapi.yml
  format: yaml
  label: Found17 Web Qa API
  slug: found17-com-web-qa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-web-qa-api-openapi.yml
- filename: found17-com-web-to-product-api-openapi.yml
  format: yaml
  label: Found17 Web To Product API
  slug: found17-com-web-to-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-web-to-product-api-openapi.yml
- filename: found17-com-website-audit-api-openapi.yml
  format: yaml
  label: Found17 Website Audit API
  slug: found17-com-website-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-website-audit-api-openapi.yml
consequence_counts:
  read: 4
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Found17 Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Found17 exposes 13 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Found17
provider_slug: found17-com
slug: found17-com-agentic-access
source_filename: found17-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/found17-com-compare-products-api-openapi.yml, openapi/found17-com-health-api-openapi.yml,\n  openapi/found17-com-quote-api-openapi.yml, openapi/found17-com-services-api-openapi.yml, openapi/found17-com-source-snapshot-api-openapi.yml,\n  openapi/found17-com-source-watches-api-openapi.yml, openapi/found17-com-verify-claim-api-openapi.yml,\n  openapi/found17-com-web-qa-api-openapi.yml, openapi/found17-com-web-to-product-api-openapi.yml,\n  openapi/found17-com-website-audit-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 9\n    connected: 4\n  by_consequence:\n    write: 9\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n-\
  \ path: /v1/compare-products\n  method: post\n  operationId: compare_products\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quote\n  method: get\n  operationId: quoteService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /services\n  method: get\n  operationId: listServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/source-snapshot\n\
  \  method: post\n  operationId: source_snapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/source-watches\n  method: post\n  operationId: createSourceWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/source-watches/{watch_id}\n  method: get\n  operationId: getSourceWatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/source-watches/{watch_id}\n  method: delete\n  operationId: deleteSourceWatch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/source-watches/{watch_id}/check\n  method: post\n  operationId: checkSourceWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify-claim\n  method: post\n  operationId: verify_claim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/web-qa\n  method: post\n  operationId: web_qa\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/web-to-product\n  method: post\n  operationId: web_to_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/website-audit\n  method: post\n  operationId: website_audit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n"
source_yaml_url: https://artifacts.apis.io/found17-com/agentic-access/found17-com-agentic-access.yml
summary_line: 13 operations · 9 acting
tags:
- Website Audit
- Product Comparison
- claim check
- public web tools
- Agents
- REST API
- MCP
- structured results
---
