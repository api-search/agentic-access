---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 3
api_specs:
- filename: ceadigital-io-billing-api-openapi.yml
  format: yaml
  label: CEA Digital Billing API
  slug: ceadigital-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceadigital-io/openapi/ceadigital-io-billing-api-openapi.yml
- filename: ceadigital-io-health-api-openapi.yml
  format: yaml
  label: CEA Digital Health API
  slug: ceadigital-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceadigital-io/openapi/ceadigital-io-health-api-openapi.yml
- filename: ceadigital-io-tools-api-openapi.yml
  format: yaml
  label: CEA Digital Tools API
  slug: ceadigital-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceadigital-io/openapi/ceadigital-io-tools-api-openapi.yml
consequence_counts:
  read: 3
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CEA Digital Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'CEA Digital exposes 12 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CEA Digital
provider_slug: ceadigital-io
slug: ceadigital-io-agentic-access
source_filename: ceadigital-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/ceadigital-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 9\n    connected: 3\n  by_consequence:\n    write: 9\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/tools/skip-trace-owner-phone-finder\n  method: post\n  operationId: skipTraceOwnerPhoneFinder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/skip-trace\n  method: post\n  operationId: skipTraceLlcPiercer\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/instagram-tiktok-youtube-transcript-scraper\n  method: post\n  operationId: instagramTiktokYoutubeTranscriptScraper\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/video-hook\n  method: post\n  operationId: shortVideoHookTranscriptExtractor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/ebay-sold-listings-comps-scraper\n  method: post\n  operationId: ebaySoldListingsCompsScraper\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/sold-comps\n  method: post\n  operationId: ebayMercariSoldCompsApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/building-permits-code-violations-scraper\n  method: post\n  operationId: buildingPermitsCodeViolationsScraper\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/building-permits\n  method: post\n  operationId: municipalPermitLienTriggerScraper\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/plans\n  method: get\n  operationId: getBillingPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/portal\n  method: post\n  operationId: createBillingPortalSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/tools/free-preview\n  method: post\n  operationId: runFreeSingleRowPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/health\n  method: get\n  operationId: getGatewayHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ceadigital-io/agentic-access/ceadigital-io-agentic-access.yml
summary_line: 12 operations · 9 acting
tags:
- Websites
- Operations apps
- Small service businesses
- Field & lawn crews
- Legal & advisory
- Appointment studios
- Multi‑Site Operations
---
