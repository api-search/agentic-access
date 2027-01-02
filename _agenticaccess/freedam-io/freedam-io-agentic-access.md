---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 29
api_specs:
- filename: freedam-io-asset-api-openapi.yml
  format: yaml
  label: Freedam Asset API
  slug: freedam-io-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-asset-api-openapi.yml
- filename: freedam-io-assetembed-api-openapi.yml
  format: yaml
  label: Freedam Asset Embed API
  slug: freedam-io-assetembed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-assetembed-api-openapi.yml
- filename: freedam-io-collection-api-openapi.yml
  format: yaml
  label: Freedam Collection API
  slug: freedam-io-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-collection-api-openapi.yml
- filename: freedam-io-consent-api-openapi.yml
  format: yaml
  label: Freedam Consent API
  slug: freedam-io-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-consent-api-openapi.yml
- filename: freedam-io-metadata-api-openapi.yml
  format: yaml
  label: Freedam Metadata API
  slug: freedam-io-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-metadata-api-openapi.yml
- filename: freedam-io-operation-api-openapi.yml
  format: yaml
  label: Freedam Operation API
  slug: freedam-io-operation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-operation-api-openapi.yml
- filename: freedam-io-publication-api-openapi.yml
  format: yaml
  label: Freedam Publication API
  slug: freedam-io-publication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-publication-api-openapi.yml
- filename: freedam-io-share-api-openapi.yml
  format: yaml
  label: Freedam Share API
  slug: freedam-io-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-share-api-openapi.yml
- filename: freedam-io-suggestion-api-openapi.yml
  format: yaml
  label: Freedam Suggestion API
  slug: freedam-io-suggestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-suggestion-api-openapi.yml
- filename: freedam-io-upload-api-openapi.yml
  format: yaml
  label: Freedam Upload API
  slug: freedam-io-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-upload-api-openapi.yml
- filename: freedam-io-usage-api-openapi.yml
  format: yaml
  label: Freedam Usage API
  slug: freedam-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-usage-api-openapi.yml
- filename: freedam-io-user-api-openapi.yml
  format: yaml
  label: Freedam User API
  slug: freedam-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-user-api-openapi.yml
- filename: freedam-io-webhook-api-openapi.yml
  format: yaml
  label: Freedam Webhook API
  slug: freedam-io-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-webhook-api-openapi.yml
- filename: freedam-io-api-token-api-openapi.yml
  format: yaml
  label: Freedam API Token API
  slug: freedam-io-api-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-api-token-api-openapi.yml
consequence_counts:
  physical: 1
  read: 29
  safety-critical: 4
  write: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Freedam Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /assets/{gaid}/embed
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /operations
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /shares/{share}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /tokens/{token}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/{webhook}/test
operation_count: 57
overview: 'Freedam exposes 57 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read, 23 write, 1 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Freedam
provider_slug: freedam-io
slug: freedam-io-agentic-access
source_filename: freedam-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/freedam-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 57\n  by_action_class:\n    connected: 29\n    acting: 28\n  by_consequence:\n    read: 29\n    write: 23\n    safety-critical: 4\n    physical: 1\n  human_in_the_loop_required: 4\noperations:\n- path: /user\n  method: get\n  operationId: v1.user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens\n  method: get\n  operationId: v1.tokens.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens\n\
  \  method: post\n  operationId: v1.tokens.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokens/{token}\n  method: delete\n  operationId: v1.tokens.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /assets\n  method: get\n  operationId: v1.assets.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets/{gaid}\n  method: get\n  operationId: v1.assets.show\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets/{gaid}\n  method: put\n  operationId: v1.assets.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets/{gaid}\n  method: delete\n  operationId: v1.assets.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets/{gaid}/embed\n  method: get\n  operationId: v1.assets.embed.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets/{gaid}/embed\n  method: post\n  operationId: v1.assets.embed.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets/{gaid}/embed\n  method: delete\n  operationId: v1.assets.embed.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /collections\n  method: get\n  operationId: v1.collections.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /collections\n  method: post\n  operationId: v1.collections.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collections/{collection}\n  method: get\n  operationId: v1.collections.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection}\n  method: put\n  operationId: v1.collections.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collections/{collection}\n\
  \  method: delete\n  operationId: v1.collections.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collections/{collection}/assets\n  method: post\n  operationId: v1.collections.assets.add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collections/{collection}/assets\n  method: delete\n  operationId: v1.collections.assets.remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /consents/me\n  method: get\n  operationId: v1.consents.me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /consents/users/{user}\n  method: get\n  operationId: v1.consents.user-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /consents/users/{user}/history\n  method: get\n  operationId: v1.consents.user-history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/definitions\n  method: get\n  operationId: v1.metadata.definitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /metadata/vocabularies\n  method: get\n  operationId: v1.metadata.vocabularies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/vocabularies/{vocabulary}\n  method: get\n  operationId: v1.metadata.vocabulary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/vocabularies/{vocabulary}/terms\n  method: get\n  operationId: v1.metadata.terms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/vocabularies/{vocabulary}/terms/{term}\n  method: get\n  operationId: v1.metadata.term\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /operations\n\
  \  method: get\n  operationId: v1.operations.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /operations\n  method: post\n  operationId: v1.operations.store\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /operations/{operationId}\n  method: get\n  operationId: v1.operations.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /operations/{operationId}/cancel\n  method: post\n  operationId: v1.operations.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /publications/channels\n  method: get\n  operationId: v1.publications.channels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /publications/channels/{channelKey}/assets\n  method: get\n  operationId: v1.publications.channels.assets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets/{gaid}/publications\n  method: get\n  operationId: v1.assets.publications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shares\n  method: get\n  operationId: v1.shares.index\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shares\n  method: post\n  operationId: v1.shares.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shares/{share}\n  method: get\n  operationId: v1.shares.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shares/{share}\n  method: put\n  operationId: v1.shares.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /shares/{share}\n  method: delete\n  operationId: v1.shares.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shares/{share}/revoke\n  method: post\n  operationId: v1.shares.revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /suggestions\n  method: get\n  operationId: v1.suggestions.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /assets/{gaid}/suggestions\n  method: get\n  operationId: v1.assets.suggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /suggestions/decisions\n  method: post\n  operationId: v1.suggestions.decisions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/batches\n  method: post\n  operationId: uploads.createBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/batches/{batch}/files\n\
  \  method: post\n  operationId: uploads.uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/batches/{batch}\n  method: get\n  operationId: uploads.batchStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usages/{usageId}\n  method: get\n  operationId: v1.usages.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usages/{usageId}\n  method: delete\n  operationId: v1.usages.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usages\n  method: post\n  operationId: v1.usages.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usages/{usageId}/copies\n  method: post\n  operationId: v1.usages.copies.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  operationId: v1.webhooks.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: v1.webhooks.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook}\n  method: get\n  operationId: v1.webhooks.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhook}\n  method: put\n  operationId: v1.webhooks.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook}\n\
  \  method: delete\n  operationId: v1.webhooks.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook}/test\n  method: post\n  operationId: v1.webhooks.test\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook}/deliveries\n  method: get\n  operationId: v1.webhooks.deliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhook}/rotate-secret\n\
  \  method: post\n  operationId: v1.webhooks.rotate-secret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/freedam-io/agentic-access/freedam-io-agentic-access.yml
summary_line: 57 operations · 28 acting · 4 human-in-the-loop
tags:
- Company
- Digital Asset Management
- Brand Management
- Media Management
- MCP
- Webhook
- Content Credentials
---
