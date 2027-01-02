---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 25
api_specs:
- filename: probable-media-agent-signups-api-openapi.yml
  format: yaml
  label: Probable Agent Signups API
  slug: probable-media-agent-signups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-agent-signups-api-openapi.yml
- filename: probable-media-auth-api-openapi.yml
  format: yaml
  label: Probable Auth API
  slug: probable-media-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-auth-api-openapi.yml
- filename: probable-media-base-rates-api-openapi.yml
  format: yaml
  label: Probable Base Rates API
  slug: probable-media-base-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-base-rates-api-openapi.yml
- filename: probable-media-brief-api-openapi.yml
  format: yaml
  label: Probable Brief API
  slug: probable-media-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-brief-api-openapi.yml
- filename: probable-media-bundle-api-openapi.yml
  format: yaml
  label: Probable Bundle API
  slug: probable-media-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-bundle-api-openapi.yml
- filename: probable-media-cards-api-openapi.yml
  format: yaml
  label: Probable Cards API
  slug: probable-media-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-cards-api-openapi.yml
- filename: probable-media-context-api-openapi.yml
  format: yaml
  label: Probable Context API
  slug: probable-media-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-context-api-openapi.yml
- filename: probable-media-discovery-api-openapi.yml
  format: yaml
  label: Probable Discovery API
  slug: probable-media-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-discovery-api-openapi.yml
- filename: probable-media-edition-api-openapi.yml
  format: yaml
  label: Probable Edition API
  slug: probable-media-edition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-edition-api-openapi.yml
- filename: probable-media-editions-api-openapi.yml
  format: yaml
  label: Probable Editions API
  slug: probable-media-editions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-editions-api-openapi.yml
- filename: probable-media-event-rates-api-openapi.yml
  format: yaml
  label: Probable Event Rates API
  slug: probable-media-event-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-event-rates-api-openapi.yml
- filename: probable-media-events-api-openapi.yml
  format: yaml
  label: Probable Events API
  slug: probable-media-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-events-api-openapi.yml
- filename: probable-media-health-api-openapi.yml
  format: yaml
  label: Probable Health API
  slug: probable-media-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-health-api-openapi.yml
- filename: probable-media-join-api-openapi.yml
  format: yaml
  label: Probable Join API
  slug: probable-media-join-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-join-api-openapi.yml
- filename: probable-media-mcp-api-openapi.yml
  format: yaml
  label: Probable MCP API
  slug: probable-media-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-mcp-api-openapi.yml
- filename: probable-media-member-api-openapi.yml
  format: yaml
  label: Probable Member API
  slug: probable-media-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-member-api-openapi.yml
- filename: probable-media-membership-api-openapi.yml
  format: yaml
  label: Probable Membership API
  slug: probable-media-membership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-membership-api-openapi.yml
- filename: probable-media-probable-public-api-api-openapi.yml
  format: yaml
  label: Probable Probable Public API
  slug: probable-media-probable-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-probable-public-api-api-openapi.yml
- filename: probable-media-score-headline-api-openapi.yml
  format: yaml
  label: Probable Score Headline API
  slug: probable-media-score-headline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-score-headline-api-openapi.yml
- filename: probable-media-subscribe-api-openapi.yml
  format: yaml
  label: Probable Subscribe API
  slug: probable-media-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-subscribe-api-openapi.yml
- filename: probable-media-taxonomy-api-openapi.yml
  format: yaml
  label: Probable Taxonomy API
  slug: probable-media-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-taxonomy-api-openapi.yml
consequence_counts:
  physical: 1
  read: 25
  safety-critical: 1
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Probable Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/member/tokens/{tokenId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp/chatgpt
operation_count: 41
overview: 'Probable exposes 41 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 14 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Probable
provider_slug: probable-media
slug: probable-media-agentic-access
source_filename: probable-media-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/probable-media-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 25\n    acting: 16\n  by_consequence:\n    read: 25\n    write: 14\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /join/{cadence}\n  method: get\n  operationId: openProbableCheckout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/brief\n  method: get\n  operationId: getProbableBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/context\n  method: post\n  operationId: getProbableHeadlineContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/edition\n  method: get\n  operationId: getLatestProbableEdition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/editions\n  method: get\n  operationId: listProbableEditions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/editions/{date}\n  method: get\n  operationId: getProbableEditionByDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - editions:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/discovery\n  method: get\n  operationId:\
  \ discoverProbableEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/event-rates\n  method: get\n  operationId: getOccurrenceReferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/event-rates/reference\n  method: get\n  operationId: getPopulationReference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/event-rates/reference\n  method: head\n  operationId: headPopulationReference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/event-rates/mortality\n  method: get\n  operationId: getPublishedMortalityRate\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/base-rates\n  method: get\n  operationId: getArchiveBaseRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/score-headline\n  method: post\n  operationId: scoreProbableHeadline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/score-headline\n  method: post\n  operationId: scoreProbableHeadlineLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/taxonomy\n  method: get\n  operationId: listProbableTaxonomyClasses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cards/{eventId}\n  method: get\n  operationId: getProbableEventCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1\n  method: get\n  operationId: getProbableArchiveEditionWithX402\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bundle\n  method: get\n  operationId: getProbableArchiveBundleWithX402\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /api/membership\n  method: get\n  operationId: getProbableMembership\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/request-link\n  method: post\n  operationId: requestProbableSignInLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/session\n  method: get\n  operationId: getProbableMemberSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/member/digest\n  method: get\n  operationId: getProbableMemberCategoryDigest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - exports:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/member/export\n  method: get\n  operationId: exportProbableMemberEdition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - exports:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/member/watches\n  method: get\n  operationId: listProbableWatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - watches:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/member/watches\n  method: post\n  operationId: createProbableWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - watches:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/member/watches/{watchId}\n  method: patch\n  operationId: updateProbableWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - watches:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/member/watches/{watchId}\n  method: delete\n  operationId: deleteProbableWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/member/watches/{watchId}/matches/read\n  method: patch\n  operationId: markProbableWatchMatchesRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - watches:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/member/tokens\n  method: get\n  operationId: listProbableMemberTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/member/tokens\n  method: post\n  operationId: createProbableMemberToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/member/tokens/{tokenId}/rotate\n  method: post\n  operationId: rotateProbableMemberToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/member/tokens/{tokenId}\n  method: delete\n  operationId: revokeProbableMemberToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/agent-signups\n  method: post\n  operationId: joinProbableAgentLaunchList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/events\n  method: post\n  operationId: recordProbableClientEvent\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/subscribe\n  method: post\n  operationId: subscribeToProbableDailyEdition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/subscribe/confirm\n  method: get\n  operationId: confirmProbableDailyEditionSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/subscribe/unsubscribe\n  method: get\n  operationId: getProbableUnsubscribeConfirmation\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/subscribe/unsubscribe\n  method: post\n  operationId: unsubscribeFromProbableDailyEdition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/health\n  method: get\n  operationId: getProbableHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: callProbableMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/chatgpt\n  method: post\n  operationId: callProbableChatGptMcpSurface\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/probable-media/agentic-access/probable-media-agentic-access.yml
summary_line: 41 operations · 16 acting · 1 human-in-the-loop
tags:
- News
- Data
- Analytics
- Artificial Intelligence
- Media
---
