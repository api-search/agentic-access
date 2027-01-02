---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 17
api_specs:
- filename: artil-access-api-openapi.yml
  format: yaml
  label: Artil Access API
  slug: artil-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-access-api-openapi.yml
- filename: artil-addresses-api-openapi.yml
  format: yaml
  label: Artil Addresses API
  slug: artil-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-addresses-api-openapi.yml
- filename: artil-agents-api-openapi.yml
  format: yaml
  label: Artil Agents API
  slug: artil-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-agents-api-openapi.yml
- filename: artil-channels-api-openapi.yml
  format: yaml
  label: Artil Channels API
  slug: artil-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-channels-api-openapi.yml
- filename: artil-connections-api-openapi.yml
  format: yaml
  label: Artil Connections API
  slug: artil-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-connections-api-openapi.yml
- filename: artil-events-api-openapi.yml
  format: yaml
  label: Artil Events API
  slug: artil-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-events-api-openapi.yml
- filename: artil-me-api-openapi.yml
  format: yaml
  label: Artil Me API
  slug: artil-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-me-api-openapi.yml
- filename: artil-messages-api-openapi.yml
  format: yaml
  label: Artil Messages API
  slug: artil-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-messages-api-openapi.yml
- filename: artil-team-api-openapi.yml
  format: yaml
  label: Artil Team API
  slug: artil-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-team-api-openapi.yml
- filename: artil-tokens-api-openapi.yml
  format: yaml
  label: Artil Tokens API
  slug: artil-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-tokens-api-openapi.yml
- filename: artil-webhooks-api-openapi.yml
  format: yaml
  label: Artil Webhooks API
  slug: artil-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 17
  safety-critical: 2
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Artil Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /agents/{id}/tokens/{tokenId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /me/token
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agents/{id}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agents/{id}/url
operation_count: 33
overview: 'Artil exposes 33 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 12 write, 2 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Artil
provider_slug: artil
slug: artil-agentic-access
source_filename: artil-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/artil-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 17\n    acting: 16\n  by_consequence:\n    read: 17\n    write: 12\n    physical: 2\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /agents\n  method: get\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /agents\n  method: post\n  operationId: createAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /agents/{id}/url\n  method: post\n  operationId: sendToAgentUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /agents/{id}\n  method: get\n  operationId: readAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /agents/{id}\n  method: delete\n  operationId: deleteAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /agents/{id}\n  method: patch\n  operationId: updateAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /agents/{id}/tokens\n  method: get\n  operationId: listTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /agents/{id}/tokens/{tokenId}\n  method: delete\n  operationId: revokeToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n    scope:\n    - agent\n- path: /agents/{id}/messages\n  method: get\n  operationId: listMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /agents/{id}/messages\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /agents/{id}/messages/{messageId}\n  method: get\n  operationId: readMessage\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /agents/{id}/addresses\n  method: get\n  operationId: listAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /agents/{id}/addresses\n  method: post\n  operationId: addAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /agents/{id}/addresses/{addressId}\n  method: get\n  operationId: readAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n    scope:\n    - agent\n- path: /agents/{id}/addresses/{addressId}\n  method: patch\n  operationId: changeAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /agents/{id}/addresses/{addressId}\n  method: delete\n  operationId: removeAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /agents/{id}/addresses/setups\n  method: post\n  operationId: setUpAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /agents/{id}/addresses/{addressId}/primary\n  method: post\n  operationId: makeAddressPrimary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /agents/{id}/channels\n  method: get\n  operationId: listChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /agents/{id}/access\n  method: get\n  operationId: readAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /agents/{id}/access/{channel}\n  method: put\n  operationId: setAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /agents/{id}/events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /agents/{id}/events/stream\n  method: get\n  operationId: streamEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /agents/{id}/connection\n\
  \  method: get\n  operationId: readConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /agents/{id}/connection\n  method: put\n  operationId: connectClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /agents/{id}/listeners\n  method: get\n  operationId: listListeners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /agents/{id}/clients\n  method: get\n  operationId: listClients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /agents/{id}/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /agents/{id}/webhooks\n  method: post\n  operationId: addWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /agents/{id}/webhooks/{webhookId}\n  method: delete\n  operationId: removeWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /team\n  method: get\n  operationId: listTeam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /me/token\n  method: delete\n  operationId: revokeOwnToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n    scope:\n    - agent\n- path: /me\n  method: get\n  operationId: readMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n"
source_yaml_url: https://artifacts.apis.io/artil/agentic-access/artil-agentic-access.yml
summary_line: 33 operations · 16 acting · 2 human-in-the-loop
tags:
- Company
- AI Agents
- Email
- SMS
- Messaging
- MCP
- Webhook
- Agent Infrastructure
---
