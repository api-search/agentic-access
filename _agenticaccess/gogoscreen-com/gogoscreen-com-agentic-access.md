---
acting_count: 38
action_class_counts:
  acting: 38
  connected: 33
api_specs:
- filename: gogoscreen-com-account-api-openapi.yml
  format: yaml
  label: GogoScreen Account API
  slug: gogoscreen-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-account-api-openapi.yml
- filename: gogoscreen-com-assistant-api-openapi.yml
  format: yaml
  label: GogoScreen Assistant API
  slug: gogoscreen-com-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-assistant-api-openapi.yml
- filename: gogoscreen-com-catalog-api-openapi.yml
  format: yaml
  label: GogoScreen Catalog API
  slug: gogoscreen-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-catalog-api-openapi.yml
- filename: gogoscreen-com-keys-api-openapi.yml
  format: yaml
  label: GogoScreen Keys API
  slug: gogoscreen-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-keys-api-openapi.yml
- filename: gogoscreen-com-marketing-api-openapi.yml
  format: yaml
  label: GogoScreen Marketing API
  slug: gogoscreen-com-marketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-marketing-api-openapi.yml
- filename: gogoscreen-com-renders-api-openapi.yml
  format: yaml
  label: GogoScreen Renders API
  slug: gogoscreen-com-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-renders-api-openapi.yml
- filename: gogoscreen-com-storyboards-api-openapi.yml
  format: yaml
  label: GogoScreen Storyboards API
  slug: gogoscreen-com-storyboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-storyboards-api-openapi.yml
- filename: gogoscreen-com-templates-api-openapi.yml
  format: yaml
  label: GogoScreen Templates API
  slug: gogoscreen-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-templates-api-openapi.yml
- filename: gogoscreen-com-usage-api-openapi.yml
  format: yaml
  label: GogoScreen Usage API
  slug: gogoscreen-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-usage-api-openapi.yml
- filename: gogoscreen-com-voices-api-openapi.yml
  format: yaml
  label: GogoScreen Voices API
  slug: gogoscreen-com-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-voices-api-openapi.yml
- filename: gogoscreen-com-wallet-api-openapi.yml
  format: yaml
  label: GogoScreen Wallet API
  slug: gogoscreen-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-wallet-api-openapi.yml
- filename: gogoscreen-com-webhooks-api-openapi.yml
  format: yaml
  label: GogoScreen Webhooks API
  slug: gogoscreen-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 33
  safety-critical: 6
  write: 31
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: GogoScreen Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /keys/{id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /marketing/exports/{id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /marketing/generations/{id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /marketing/sources/{id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /renders/{id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /storyboards/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/{id}/test
operation_count: 71
overview: 'GogoScreen exposes 71 API operations that an AI agent could call, of which 38 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 33 read, 31 write, 1 physical, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GogoScreen
provider_slug: gogoscreen-com
slug: gogoscreen-com-agentic-access
source_filename: gogoscreen-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/gogoscreen-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 71\n  by_action_class:\n    connected: 33\n    acting: 38\n  by_consequence:\n    read: 33\n    write: 31\n    safety-critical: 6\n    physical: 1\n  human_in_the_loop_required: 6\noperations:\n- path: /account\n  method: get\n  operationId: account.me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - account:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assistant/conversations/current\n  method: get\n  operationId: assistant.conversations.current\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assistant/conversations/{id}\n  method: get\n  operationId: assistant.conversations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assistant/conversations/{id}/close\n  method: post\n  operationId: assistant.conversations.close\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assistant/handoffs\n  method: post\n  operationId: assistant.handoffs.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /assistant/messages\n  method: post\n  operationId: assistant.messages.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /catalog/marketing/templates\n  method: get\n  operationId: catalog.marketing.templates.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - catalog:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/plans\n  method: get\n  operationId: catalog.plans.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - catalog:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/render-options\n  method: get\n\
  \  operationId: catalog.renderOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - catalog:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/voices\n  method: get\n  operationId: catalog.voices.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - catalog:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys\n  method: get\n  operationId: keys.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys\n  method: post\n  operationId: keys.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /keys/{id}\n  method: get\n  operationId: keys.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys/{id}/revoke\n  method: post\n  operationId: keys.revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /keys/{id}/rotate\n  method: post\n  operationId: keys.rotate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketing/brand-kit\n  method: get\n  operationId: marketing.brandKit.get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - marketing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketing/brand-kit\n  method: put\n  operationId: marketing.brandKit.put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - marketing:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketing/exports\n  method: get\n  operationId: marketing.exports.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - marketing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketing/exports/quote\n  method: post\n  operationId: marketing.exports.quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - marketing:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketing/exports/{id}\n  method: get\n  operationId: marketing.exports.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - marketing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketing/exports/{id}/cancel\n  method: post\n  operationId: marketing.exports.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - marketing:export\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /marketing/exports/{id}/download\n  method:\
  \ get\n  operationId: marketing.exports.download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - marketing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketing/generations\n  method: get\n  operationId: marketing.generations.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - marketing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketing/generations\n  method: post\n  operationId: marketing.generations.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - marketing:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketing/generations/preflight\n  method: post\n  operationId: marketing.generations.preflight\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - marketing:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketing/generations/{id}\n  method: get\n  operationId: marketing.generations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - marketing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketing/generations/{id}/cancel\n  method: post\n  operationId: marketing.generations.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - marketing:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /marketing/generations/{id}/retry\n  method: post\n  operationId: marketing.generations.retry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - marketing:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketing/projects\n  method: get\n  operationId: marketing.projects.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - marketing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketing/projects\n  method: post\n  operationId: marketing.projects.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - marketing:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketing/projects/{id}\n  method: delete\n  operationId: marketing.projects.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - marketing:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketing/projects/{id}\n  method: get\n  operationId: marketing.projects.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - marketing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketing/projects/{id}/edits\n  method: post\n  operationId: marketing.revisions.edit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - marketing:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketing/projects/{id}/exports\n  method: post\n  operationId: marketing.exports.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - marketing:export\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketing/projects/{id}/revisions\n  method: get\n  operationId: marketing.revisions.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - marketing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketing/projects/{id}/revisions\n  method: post\n  operationId: marketing.revisions.create\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - marketing:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketing/sources\n  method: get\n  operationId: marketing.sources.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - marketing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketing/sources\n  method: post\n  operationId: marketing.sources.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - marketing:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketing/sources/{id}\n  method: delete\n\
  \  operationId: marketing.sources.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - marketing:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketing/sources/{id}\n  method: get\n  operationId: marketing.sources.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - marketing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketing/sources/{id}/cancel\n  method: post\n  operationId: marketing.sources.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - marketing:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n- path: /marketing/sources/{id}/refresh\n  method: post\n  operationId: marketing.sources.refresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - marketing:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /renders\n  method: get\n  operationId: renders.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - renders:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /renders\n  method: post\n  operationId: renders.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - renders:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /renders/quote\n  method: post\n  operationId: renders.quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - renders:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /renders/{id}\n  method: get\n  operationId: renders.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - renders:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /renders/{id}/cancel\n  method: post\n  operationId: renders.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - renders:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /renders/{id}/download\n  method: get\n  operationId: renders.download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - renders:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storyboards\n  method: get\n  operationId: storyboards.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - storyboards:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storyboards\n  method: post\n  operationId: storyboards.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - storyboards:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /storyboards/hint/improve\n  method: post\n  operationId: storyboards.improveHint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - storyboards:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storyboards/suggestions\n  method: post\n  operationId: storyboards.suggest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - storyboards:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storyboards/{id}\n  method: get\n  operationId: storyboards.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n\
  \    - storyboards:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storyboards/{id}/cancel\n  method: post\n  operationId: storyboards.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - storyboards:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /storyboards/{id}/renders\n  method: post\n  operationId: renders.createFromStoryboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - renders:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates\n  method: get\n  operationId: templates.list\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - renders:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates\n  method: post\n  operationId: templates.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - renders:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{id}\n  method: delete\n  operationId: templates.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - renders:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{id}\n  method: get\n  operationId: templates.get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - renders:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{id}\n  method: put\n  operationId: templates.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - renders:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usage\n  method: get\n  operationId: usage.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - usage:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /voices/preview\n  method: post\n  operationId: voices.preview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - catalog:read\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wallet\n  method: get\n  operationId: wallet.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - wallet:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallet/ledger\n  method: get\n  operationId: wallet.ledger.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - wallet:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: webhooks.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - webhooks:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: webhooks.create\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    scope:\n    - webhooks:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  operationId: webhooks.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: get\n  operationId: webhooks.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - webhooks:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}\n  method: patch\n  operationId: webhooks.update\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/deliveries\n  method: get\n  operationId: webhooks.deliveries.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - webhooks:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}/test\n  method: post\n  operationId: webhooks.test\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - webhooks:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/gogoscreen-com/agentic-access/gogoscreen-com-agentic-access.yml
summary_line: 71 operations · 38 acting · 6 human-in-the-loop
tags:
- demo video
- Web App
- Developers
---
