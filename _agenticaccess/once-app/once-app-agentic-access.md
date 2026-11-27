---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 16
api_specs:
- filename: once-app-accounts-api-openapi.yml
  format: yaml
  label: ONCE Accounts API
  slug: once-app-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-accounts-api-openapi.yml
- filename: once-app-agent-auth-api-openapi.yml
  format: yaml
  label: ONCE Agent Auth API
  slug: once-app-agent-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-agent-auth-api-openapi.yml
- filename: once-app-audio-api-openapi.yml
  format: yaml
  label: ONCE Audio API
  slug: once-app-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-audio-api-openapi.yml
- filename: once-app-auth-api-openapi.yml
  format: yaml
  label: ONCE Auth API
  slug: once-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-auth-api-openapi.yml
- filename: once-app-cover-art-api-openapi.yml
  format: yaml
  label: ONCE Cover Art API
  slug: once-app-cover-art-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-cover-art-api-openapi.yml
- filename: once-app-credits-api-openapi.yml
  format: yaml
  label: ONCE Credits API
  slug: once-app-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-credits-api-openapi.yml
- filename: once-app-distribution-stores-api-openapi.yml
  format: yaml
  label: ONCE Distribution Stores API
  slug: once-app-distribution-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-distribution-stores-api-openapi.yml
- filename: once-app-drafts-api-openapi.yml
  format: yaml
  label: ONCE Drafts API
  slug: once-app-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-drafts-api-openapi.yml
- filename: once-app-files-api-openapi.yml
  format: yaml
  label: ONCE Files API
  slug: once-app-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-files-api-openapi.yml
- filename: once-app-fraud-api-openapi.yml
  format: yaml
  label: ONCE Fraud API
  slug: once-app-fraud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-fraud-api-openapi.yml
- filename: once-app-language-script-codes-api-openapi.yml
  format: yaml
  label: ONCE Language Script Codes API
  slug: once-app-language-script-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-language-script-codes-api-openapi.yml
- filename: once-app-me-api-openapi.yml
  format: yaml
  label: ONCE Me API
  slug: once-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-me-api-openapi.yml
- filename: once-app-metadata-rules-api-openapi.yml
  format: yaml
  label: ONCE Metadata Rules API
  slug: once-app-metadata-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-metadata-rules-api-openapi.yml
- filename: once-app-once-rest-api-api-openapi.yml
  format: yaml
  label: ONCE ONCE REST API
  slug: once-app-once-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-once-rest-api-api-openapi.yml
- filename: once-app-pricing-api-openapi.yml
  format: yaml
  label: ONCE Pricing API
  slug: once-app-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-pricing-api-openapi.yml
- filename: once-app-release-schema-api-openapi.yml
  format: yaml
  label: ONCE Release Schema API
  slug: once-app-release-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-release-schema-api-openapi.yml
- filename: once-app-releases-api-openapi.yml
  format: yaml
  label: ONCE Releases API
  slug: once-app-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-releases-api-openapi.yml
- filename: once-app-status-api-openapi.yml
  format: yaml
  label: ONCE Status API
  slug: once-app-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-status-api-openapi.yml
- filename: once-app-uploads-api-openapi.yml
  format: yaml
  label: ONCE Uploads API
  slug: once-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-uploads-api-openapi.yml
- filename: once-app-webhooks-api-openapi.yml
  format: yaml
  label: ONCE Webhooks API
  slug: once-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/once-app/openapi/once-app-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 16
  safety-critical: 2
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: ONCE Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /me/autoreload
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /webhooks/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /accounts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /credits/checkout
operation_count: 40
overview: 'ONCE exposes 40 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 20 write, 2 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ONCE
provider_slug: once-app
slug: once-app-agentic-access
source_filename: once-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/once-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    connected: 16\n    acting: 24\n  by_consequence:\n    read: 16\n    write: 20\n    safety-critical: 2\n    physical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-auth/verified-email/challenge\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-auth/verified-email/claim\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata-rules\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /distribution-stores\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /language-script-codes\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /release-schema\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/credits\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/from-url\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/ai-detection\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/acr-check\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cover-art\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /releases\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /releases\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /releases/quote\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /releases/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /releases/{id}/status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /releases/{id}/job\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /releases/{id}/distribute\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /releases/{id}/takedown\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /releases/{id}/stores\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /releases/{id}/ugc-policies\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /releases/{id}/ugc-policies\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/autoreload\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/autoreload\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /credits/checkout\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /fraud/score\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/token\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /auth/authorize\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/once-app/agentic-access/once-app-agentic-access.yml
summary_line: 40 operations · 24 acting · 2 human-in-the-loop
tags:
- Music
- Distribution
- Platform
- Artists
- Artificial Intelligence
---
