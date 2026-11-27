---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 15
api_specs:
- filename: nothumansearch-ai-action-interests-api-openapi.yml
  format: yaml
  label: Not Human Search Action Interests API
  slug: nothumansearch-ai-action-interests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-action-interests-api-openapi.yml
- filename: nothumansearch-ai-action-receipts-api-openapi.yml
  format: yaml
  label: Not Human Search Action Receipts API
  slug: nothumansearch-ai-action-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-action-receipts-api-openapi.yml
- filename: nothumansearch-ai-action-tickets-api-openapi.yml
  format: yaml
  label: Not Human Search Action Tickets API
  slug: nothumansearch-ai-action-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-action-tickets-api-openapi.yml
- filename: nothumansearch-ai-api-keys-api-openapi.yml
  format: yaml
  label: Not Human Search Api Keys API
  slug: nothumansearch-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-api-keys-api-openapi.yml
- filename: nothumansearch-ai-catalog-api-openapi.yml
  format: yaml
  label: Not Human Search Catalog API
  slug: nothumansearch-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-catalog-api-openapi.yml
- filename: nothumansearch-ai-categories-api-openapi.yml
  format: yaml
  label: Not Human Search Categories API
  slug: nothumansearch-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-categories-api-openapi.yml
- filename: nothumansearch-ai-check-api-openapi.yml
  format: yaml
  label: Not Human Search Check API
  slug: nothumansearch-ai-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-check-api-openapi.yml
- filename: nothumansearch-ai-checkout-api-openapi.yml
  format: yaml
  label: Not Human Search Checkout API
  slug: nothumansearch-ai-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-checkout-api-openapi.yml
- filename: nothumansearch-ai-monitor-api-openapi.yml
  format: yaml
  label: Not Human Search Monitor API
  slug: nothumansearch-ai-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-monitor-api-openapi.yml
- filename: nothumansearch-ai-not-human-search-api-api-openapi.yml
  format: yaml
  label: Not Human Search Not Human Search API
  slug: nothumansearch-ai-not-human-search-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-not-human-search-api-api-openapi.yml
- filename: nothumansearch-ai-provider-api-openapi.yml
  format: yaml
  label: Not Human Search Provider API
  slug: nothumansearch-ai-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-provider-api-openapi.yml
- filename: nothumansearch-ai-quote-api-openapi.yml
  format: yaml
  label: Not Human Search Quote API
  slug: nothumansearch-ai-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-quote-api-openapi.yml
- filename: nothumansearch-ai-search-api-openapi.yml
  format: yaml
  label: Not Human Search Search API
  slug: nothumansearch-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-search-api-openapi.yml
- filename: nothumansearch-ai-site-api-openapi.yml
  format: yaml
  label: Not Human Search Site API
  slug: nothumansearch-ai-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-site-api-openapi.yml
- filename: nothumansearch-ai-stats-api-openapi.yml
  format: yaml
  label: Not Human Search Stats API
  slug: nothumansearch-ai-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-stats-api-openapi.yml
- filename: nothumansearch-ai-submit-api-openapi.yml
  format: yaml
  label: Not Human Search Submit API
  slug: nothumansearch-ai-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-submit-api-openapi.yml
- filename: nothumansearch-ai-top-api-openapi.yml
  format: yaml
  label: Not Human Search Top API
  slug: nothumansearch-ai-top-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-top-api-openapi.yml
- filename: nothumansearch-ai-verify-mcp-api-openapi.yml
  format: yaml
  label: Not Human Search Verify Mcp API
  slug: nothumansearch-ai-verify-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothumansearch-ai/openapi/nothumansearch-ai-verify-mcp-api-openapi.yml
consequence_counts:
  physical: 2
  read: 15
  safety-critical: 3
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Not Human Search Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /action-interests
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /provider/action-tickets/resolve
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /provider/claims/{claim_id}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api-keys/subscribe
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout
operation_count: 36
overview: 'Not Human Search exposes 36 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 16 write, 2 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Not Human Search
provider_slug: nothumansearch-ai
slug: nothumansearch-ai-agentic-access
source_filename: nothumansearch-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nothumansearch-ai-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 15\n    acting: 21\n  by_consequence:\n    read: 15\n    write: 16\n    physical: 2\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog\n  method: get\n  operationId: getCommerceCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /quote\n  method: post\n  operationId: createCommerceQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkout\n  method: post\n  operationId: createCommerceCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/subscribe\n  method: get\n  operationId: getAPIKeySubscriptionPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys/subscribe\n\
  \  method: post\n  operationId: createAPIKeySubscriptionCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitor/register\n  method: post\n  operationId: registerMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search\n  method: get\n  operationId:\
  \ searchSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /provider/claims\n  method: get\n  operationId: listProviderClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /provider/claims\n  method: post\n  operationId: createProviderClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider/claims/{claim_id}/verify\n  method: post\n  operationId: verifyProviderClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider/claims/{claim_id}/challenge\n  method: post\n  operationId: rotateProviderClaimChallenge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider/claims/{claim_id}/revoke\n  method: post\n  operationId: revokeProviderClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /provider/claims/{claim_id}/keys/rotate\n  method: post\n  operationId: rotateProviderCallbackKey\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider/offers\n  method: get\n  operationId: listProviderOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /provider/offers\n  method: post\n  operationId: createProviderOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider/offers/{offer_id}\n  method: get\n  operationId: getProviderOffer\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /provider/offers/{offer_id}\n  method: put\n  operationId: updateProviderOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider/offers/{offer_id}/pause\n  method: post\n  operationId: pauseProviderOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider/commercial-acceptances\n  method: post\n  operationId: recordProviderCommercialAcceptance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider/pilot-status\n  method: get\n  operationId: getProviderPilotStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /provider/demand\n  method: get\n  operationId: getProviderDemand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /provider/action-tickets/resolve\n  method: post\n  operationId: resolveProviderControlledIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n\
  \    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /action-interests\n  method: post\n  operationId: recordActionInterest\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /action-tickets\n  method: post\n  operationId: createActionTicket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /action-tickets/handoff\n  method: post\n  operationId: handoffActionTicket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider/outcomes\n  method: post\n  operationId: recordProviderOutcome\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /provider/receipts/{receipt_id}\n  method: get\n  operationId: getProviderReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /action-receipts/verify\n  method: post\n  operationId: verifyActionReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /site/{domain}\n  method: get\n  operationId: getSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /submit\n  method: post\n  operationId: submitSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /check\n  method: post\n  operationId: checkSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /verify-mcp\n  method: get\n  operationId: verifyMCP\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /top\n  method: get\n  operationId: getTop\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nothumansearch-ai/agentic-access/nothumansearch-ai-agentic-access.yml
summary_line: 36 operations · 21 acting · 3 human-in-the-loop
tags:
- Artificial Intelligence
- Agent Readiness
- Search
- Analytics
---
