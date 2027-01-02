---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 2
api_specs:
- filename: findprint-app-guardian-api-openapi.yml
  format: yaml
  label: FindPrint Website Tools Guardian API
  slug: findprint-app-guardian-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findprint-app/openapi/findprint-app-guardian-api-openapi.yml
- filename: findprint-app-market-references-api-openapi.yml
  format: yaml
  label: FindPrint Website Tools Market references API
  slug: findprint-app-market-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findprint-app/openapi/findprint-app-market-references-api-openapi.yml
- filename: findprint-app-seo-and-web-audits-api-openapi.yml
  format: yaml
  label: FindPrint Website Tools SEO and web audits API
  slug: findprint-app-seo-and-web-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findprint-app/openapi/findprint-app-seo-and-web-audits-api-openapi.yml
- filename: findprint-app-vanguard-api-openapi.yml
  format: yaml
  label: FindPrint Website Tools Vanguard API
  slug: findprint-app-vanguard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findprint-app/openapi/findprint-app-vanguard-api-openapi.yml
consequence_counts:
  read: 2
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FindPrint Website Tools Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'FindPrint Website Tools exposes 6 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FindPrint Website Tools
provider_slug: findprint-app
slug: findprint-app-agentic-access
source_filename: findprint-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: generated\nsource: openapi/findprint-app-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 2\n    acting: 4\n  by_consequence:\n    read: 2\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/markets\n  method: get\n  operationId: listMarketCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /regulatory-intelligence.json\n  method: get\n  operationId: getRegulatoryIntelligence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/page-metadata\n  method: post\n  operationId: checkPageMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/website-audit\n  method: post\n  operationId: audit_public_website\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/security-audit\n  method: post\n  operationId: audit_website_security\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/website-comparison\n  method: post\n  operationId: compare_competitor_websites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/findprint-app/agentic-access/findprint-app-agentic-access.yml
summary_line: 6 operations · 4 acting
tags:
- Website Audit
- Cybersecurity
- Competitor Intelligence
- SEO
- Accessibility
- Performance
- Privacy
- Analytics
---
