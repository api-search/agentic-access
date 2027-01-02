---
acting_count: 30
action_class_counts:
  acting: 30
  connected: 21
api_specs:
- filename: pereval-dating-capabilities-api-openapi.yml
  format: yaml
  label: Pereval Dating API Capabilities API
  slug: pereval-dating-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-capabilities-api-openapi.yml
- filename: pereval-dating-commerce-api-openapi.yml
  format: yaml
  label: Pereval Dating API Commerce API
  slug: pereval-dating-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-commerce-api-openapi.yml
- filename: pereval-dating-events-api-openapi.yml
  format: yaml
  label: Pereval Dating API Events API
  slug: pereval-dating-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-events-api-openapi.yml
- filename: pereval-dating-feed-api-openapi.yml
  format: yaml
  label: Pereval Dating API Feed API
  slug: pereval-dating-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-feed-api-openapi.yml
- filename: pereval-dating-healthz-api-openapi.yml
  format: yaml
  label: Pereval Dating API Healthz API
  slug: pereval-dating-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-healthz-api-openapi.yml
- filename: pereval-dating-integration-api-openapi.yml
  format: yaml
  label: Pereval Dating API Integration API
  slug: pereval-dating-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-integration-api-openapi.yml
- filename: pereval-dating-languages-api-openapi.yml
  format: yaml
  label: Pereval Dating API Languages API
  slug: pereval-dating-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-languages-api-openapi.yml
- filename: pereval-dating-likes-matches-api-openapi.yml
  format: yaml
  label: Pereval Dating API Likes & matches API
  slug: pereval-dating-likes-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-likes-matches-api-openapi.yml
- filename: pereval-dating-mcp-api-openapi.yml
  format: yaml
  label: Pereval Dating API MCP API
  slug: pereval-dating-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-mcp-api-openapi.yml
- filename: pereval-dating-members-api-openapi.yml
  format: yaml
  label: Pereval Dating API Members API
  slug: pereval-dating-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-members-api-openapi.yml
- filename: pereval-dating-messages-api-openapi.yml
  format: yaml
  label: Pereval Dating API Messages API
  slug: pereval-dating-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-messages-api-openapi.yml
- filename: pereval-dating-photo-check-api-openapi.yml
  format: yaml
  label: Pereval Dating API Photo check API
  slug: pereval-dating-photo-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-photo-check-api-openapi.yml
- filename: pereval-dating-readyz-api-openapi.yml
  format: yaml
  label: Pereval Dating API Readyz API
  slug: pereval-dating-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-readyz-api-openapi.yml
- filename: pereval-dating-safety-api-openapi.yml
  format: yaml
  label: Pereval Dating API Safety API
  slug: pereval-dating-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-safety-api-openapi.yml
consequence_counts:
  physical: 6
  read: 21
  safety-critical: 3
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Pereval Dating API Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/blocks
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/members/{external_id}/incognito
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/reports
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/commerce/delivery
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/commerce/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/matches/{match_id}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/matches/{match_id}/photos
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/matches/{match_id}/video-note
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/matches/{match_id}/voice
operation_count: 51
overview: 'Pereval Dating API exposes 51 API operations that an AI agent could call, of which 30 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 21 write, 6 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pereval Dating API
provider_slug: pereval-dating
slug: pereval-dating-agentic-access
source_filename: pereval-dating-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/pereval-dating-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 51\n  by_action_class:\n    connected: 21\n    acting: 30\n  by_consequence:\n    read: 21\n    physical: 6\n    write: 21\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /v1/members/{external_id}/boost\n  method: get\n  operationId: commerceBoost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/commerce/delivery\n  method: put\n  operationId: commerceDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/commerce/catalog\n  method: get\n  operationId: commerceCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/commerce/balance\n  method: get\n  operationId: commerceBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/commerce/quotes\n  method: post\n  operationId: commerceQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/commerce/orders\n  method: post\n  operationId: commerceOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members/{external_id}/entitlements\n  method: get\n  operationId: commerceEntitlements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/{external_id}/incognito\n  method: get\n  operationId: commerceGetIncognito\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/{external_id}/incognito\n  method: put\n  operationId: commerceIncognito\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /healthz\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: ready\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/capabilities\n  method: get\n  operationId: capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integration\n  method: get\n  operationId: getIntegration\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integration\n  method: patch\n  operationId: updateIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/media/video/{asset}\n  method: get\n  operationId: getReviewedVideoAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/demo\n  method: post\n  operationId: mcpDemo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members\n  method: put\n  operationId: upsertMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members/{external_id}\n  method: put\n  operationId: upsertMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members/{external_id}\n  method: delete\n  operationId: removeMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members/{external_id}/deactivate\n  method: post\n  operationId: deactivateMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members/{external_id}/reinstate\n  method: post\n  operationId: reinstateMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members/{external_id}/restore\n  method: post\n  operationId: restoreMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members/{external_id}/active\n  method: post\n  operationId: touchMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/activity\n  method: post\n  operationId: touchMembers\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members/{external_id}/feed\n  method: get\n  operationId: getFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/likes\n  method: post\n  operationId: like\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/likes/{network_id}\n  method: delete\n  operationId: unlike\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dislikes/{network_id}\n  method: delete\n  operationId: undislike\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dislikes\n  method: post\n  operationId: dislike\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members/{external_id}/likes\n  method: get\n  operationId: listLikes\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/{external_id}/matches\n  method: get\n  operationId: listMatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/matches/{match_id}\n  method: delete\n  operationId: unmatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/matches/{match_id}/clear\n  method: post\n  operationId: clearHistory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/matches/{match_id}/capabilities\n  method: get\n  operationId: getMatchCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/matches/{match_id}/photos\n  method: post\n  operationId: sendMessagePhoto\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/matches/{match_id}/voice\n  method: post\n  operationId: sendVoiceMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/matches/{match_id}/messages/{message_id}/voice\n  method: get\n  operationId: getVoiceMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/matches/{match_id}/video-note\n  method: post\n  operationId: sendVideoNote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/matches/{match_id}/messages/{message_id}/video-note\n  method: get\n  operationId: getVideoNote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/matches/{match_id}/messages/{message_id}/photo\n  method: get\n  operationId: getMessagePhoto\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/matches/{match_id}/messages\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/matches/{match_id}/messages\n  method: get\n  operationId: listMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/matches/{match_id}/messages/{message_id}/like\n  method: put\n  operationId:\
  \ setMessageLike\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/matches/{match_id}/read\n  method: post\n  operationId: markRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blocks\n  method: post\n  operationId: block\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n\
  \    audit: required\n- path: /v1/reports\n  method: post\n  operationId: report\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/languages\n  method: get\n  operationId: listLanguages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/photo-checks\n  method: post\n  operationId: createPhotoCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/photo-checks/{id}\n  method:\
  \ get\n  operationId: getPhotoCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: pullEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pereval-dating/agentic-access/pereval-dating-agentic-access.yml
summary_line: 51 operations · 30 acting · 3 human-in-the-loop
tags:
- Dating
- Cross-Platform
- Integration
- Networks
---
