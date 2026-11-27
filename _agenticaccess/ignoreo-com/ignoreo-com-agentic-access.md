---
acting_count: 23
action_class_counts:
  acting: 23
api_specs:
- filename: ignoreo-com-backgammon-api-openapi.yml
  format: yaml
  label: IGNOREO Backgammon API
  slug: ignoreo-com-backgammon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-backgammon-api-openapi.yml
- filename: ignoreo-com-chess-api-openapi.yml
  format: yaml
  label: IGNOREO Chess API
  slug: ignoreo-com-chess-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-chess-api-openapi.yml
- filename: ignoreo-com-email-check-api-openapi.yml
  format: yaml
  label: IGNOREO Email Check API
  slug: ignoreo-com-email-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-email-check-api-openapi.yml
- filename: ignoreo-com-free-api-openapi.yml
  format: yaml
  label: IGNOREO Free API
  slug: ignoreo-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-free-api-openapi.yml
- filename: ignoreo-com-id-check-api-openapi.yml
  format: yaml
  label: IGNOREO Id Check API
  slug: ignoreo-com-id-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-id-check-api-openapi.yml
- filename: ignoreo-com-lockbox-api-openapi.yml
  format: yaml
  label: IGNOREO Lockbox API
  slug: ignoreo-com-lockbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-lockbox-api-openapi.yml
- filename: ignoreo-com-page-proof-api-openapi.yml
  format: yaml
  label: IGNOREO Page Proof API
  slug: ignoreo-com-page-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-page-proof-api-openapi.yml
- filename: ignoreo-com-privacy-guard-api-openapi.yml
  format: yaml
  label: IGNOREO Privacy Guard API
  slug: ignoreo-com-privacy-guard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-privacy-guard-api-openapi.yml
- filename: ignoreo-com-site-check-api-openapi.yml
  format: yaml
  label: IGNOREO Site Check API
  slug: ignoreo-com-site-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-site-check-api-openapi.yml
- filename: ignoreo-com-vin-check-api-openapi.yml
  format: yaml
  label: IGNOREO Vin Check API
  slug: ignoreo-com-vin-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-vin-check-api-openapi.yml
consequence_counts:
  physical: 1
  safety-critical: 1
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: IGNOREO Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/vin-check/lookup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/id-check/verify
operation_count: 23
overview: 'IGNOREO exposes 23 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: IGNOREO
provider_slug: ignoreo-com
slug: ignoreo-com-agentic-access
source_filename: ignoreo-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/ignoreo-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    acting: 23\n  by_consequence:\n    write: 21\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/privacy-guard/scan\n  method: post\n  operationId: privacy_guard.scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lockbox/workspaces\n  method: post\n  operationId: lockbox.create\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lockbox/acquire\n  method: post\n  operationId: lockbox.acquire\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lockbox/renew\n  method: post\n  operationId: lockbox.renew\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lockbox/release\n  method:\
  \ post\n  operationId: lockbox.release\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lockbox/status\n  method: post\n  operationId: lockbox.status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lockbox/get\n  method: post\n  operationId: lockbox.get\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/lockbox/set\n  method: post\n  operationId: lockbox.set\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lockbox/note\n  method: post\n  operationId: lockbox.note\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lockbox/notes\n  method: post\n  operationId: lockbox.notes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /v1/id-check/verify\n  method: post\n  operationId: id_check.verify\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vin-check/lookup\n  method: post\n  operationId: vin_check.lookup\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/site-check/check\n  method: post\n  operationId: site_check.check\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/page-proof/capture\n  method: post\n  operationId: page_proof.capture\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email-check/check\n  method: post\n  operationId: email_check.check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/backgammon/analyze\n  method: post\n  operationId: backgammon.analyze\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chess/analyze\n  method: post\n  operationId: chess.analyze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/free/password-check\n  method: post\n  operationId: free.password_check.check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/free/domain-lookup\n  method: post\n  operationId: free.domain_lookup.lookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/free/dns-lookup\n  method: post\n  operationId: free.dns_lookup.lookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/free/web-archive\n  method: post\n  operationId: free.web_archive.lookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/free/vin-decode\n  method: post\n  operationId: free.vin_decode.decode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/free/exchange-rates\n  method: post\n  operationId: free.exchange_rates.convert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ignoreo-com/agentic-access/ignoreo-com-agentic-access.yml
summary_line: 23 operations · 23 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Tools
- Pay-per-use
- Privacy
- Security
---
