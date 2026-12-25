---
acting_count: 85
action_class_counts:
  acting: 85
  connected: 92
api_specs:
- filename: nteli-io-aftermarket-api-openapi.yml
  format: yaml
  label: Nteli Aftermarket API
  slug: nteli-io-aftermarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-aftermarket-api-openapi.yml
- filename: nteli-io-channel-api-openapi.yml
  format: yaml
  label: Nteli Channel API
  slug: nteli-io-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-channel-api-openapi.yml
- filename: nteli-io-configurations-api-openapi.yml
  format: yaml
  label: Nteli Configurations API
  slug: nteli-io-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-configurations-api-openapi.yml
- filename: nteli-io-deal-desk-api-openapi.yml
  format: yaml
  label: Nteli Deal Desk API
  slug: nteli-io-deal-desk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-deal-desk-api-openapi.yml
- filename: nteli-io-eco-api-openapi.yml
  format: yaml
  label: Nteli Eco API
  slug: nteli-io-eco-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-eco-api-openapi.yml
- filename: nteli-io-events-api-openapi.yml
  format: yaml
  label: Nteli Events API
  slug: nteli-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-events-api-openapi.yml
- filename: nteli-io-governance-api-openapi.yml
  format: yaml
  label: Nteli Governance API
  slug: nteli-io-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-governance-api-openapi.yml
- filename: nteli-io-insights-api-openapi.yml
  format: yaml
  label: Nteli Insights API
  slug: nteli-io-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-insights-api-openapi.yml
- filename: nteli-io-ledger-api-openapi.yml
  format: yaml
  label: Nteli Ledger API
  slug: nteli-io-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-ledger-api-openapi.yml
- filename: nteli-io-me-api-openapi.yml
  format: yaml
  label: Nteli Me API
  slug: nteli-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-me-api-openapi.yml
- filename: nteli-io-models-api-openapi.yml
  format: yaml
  label: Nteli Models API
  slug: nteli-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-models-api-openapi.yml
- filename: nteli-io-negotiations-api-openapi.yml
  format: yaml
  label: Nteli Negotiations API
  slug: nteli-io-negotiations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-negotiations-api-openapi.yml
- filename: nteli-io-order-packets-api-openapi.yml
  format: yaml
  label: Nteli Order Packets API
  slug: nteli-io-order-packets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-order-packets-api-openapi.yml
- filename: nteli-io-price-book-api-openapi.yml
  format: yaml
  label: Nteli Price Book API
  slug: nteli-io-price-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-price-book-api-openapi.yml
- filename: nteli-io-price-governance-add-on-api-openapi.yml
  format: yaml
  label: Nteli Price governance (add-on) API
  slug: nteli-io-price-governance-add-on-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-price-governance-add-on-api-openapi.yml
- filename: nteli-io-quotes-api-openapi.yml
  format: yaml
  label: Nteli Quotes API
  slug: nteli-io-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-quotes-api-openapi.yml
- filename: nteli-io-rebates-commissions-api-openapi.yml
  format: yaml
  label: Nteli Rebates Commissions API
  slug: nteli-io-rebates-commissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-rebates-commissions-api-openapi.yml
- filename: nteli-io-rule-watch-api-openapi.yml
  format: yaml
  label: Nteli Rule watch API
  slug: nteli-io-rule-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-rule-watch-api-openapi.yml
- filename: nteli-io-add-ons-api-openapi.yml
  format: yaml
  label: Nteli Add Ons API
  slug: nteli-io-add-ons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-add-ons-api-openapi.yml
consequence_counts:
  physical: 12
  read: 92
  safety-critical: 1
  write: 72
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Nteli Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /configurations/{cid}/submittal
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /aftermarket/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /aftermarket/units
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /channel/claims
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /channel/price-check
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /eco/imports/{kind}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /eco/notices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /negotiations/{tid}/withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /order-packets
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /order-packets/{pid}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /price-governance/pass-throughs
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /price-governance/pass-throughs/{rid}/expire
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /rebates-commissions/uploads
operation_count: 177
overview: 'Nteli exposes 177 API operations that an AI agent could call, of which 85 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 92 read, 72 write, 12 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nteli
provider_slug: nteli-io
slug: nteli-io-agentic-access
source_filename: nteli-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/nteli-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 177\n  by_action_class:\n    connected: 92\n    acting: 85\n  by_consequence:\n    read: 92\n    write: 72\n    safety-critical: 1\n    physical: 12\n  human_in_the_loop_required: 1\noperations:\n- path: /me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - configure\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /configurations\n  method: post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /configurations/{cid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - configure\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /configurations/{cid}/steps\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - configure\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /configurations/{cid}/answers\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /configurations/{cid}/devices\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /configurations/{cid}/devices\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /configurations/{cid}/devices\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /configurations/{cid}/deal\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /configurations/{cid}/custom-lines\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /configurations/{cid}/custom-lines\n  method: delete\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /configurations/{cid}/proposal\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - configure\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /configurations/{cid}/submittal\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - configure\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /quotes\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - quote:submit\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quotes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - quote:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes/{qid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - quote:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes/{qid}/won\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - quote:won\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /quotes/{qid}/refs\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - quote:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /price-book\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - pricebook:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price-book/proposals\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - pricebook:propose\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /order-packets\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - orders:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /order-packets\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - orders:create\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /order-packets/{pid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - orders:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /order-packets/{pid}\n\
  \  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - orders:create\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /aftermarket/summary\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aftermarket\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /aftermarket/units\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aftermarket\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /aftermarket/units\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - aftermarket\n  \
  \  audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /aftermarket/imports/{kind}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - aftermarket\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /aftermarket/units/{uid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aftermarket\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /aftermarket/units/{uid}/spares\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aftermarket\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /aftermarket/units/{uid}/spares-quotes\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - aftermarket\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /aftermarket/units/{uid}/warranty\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aftermarket\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /aftermarket/units/{uid}/contracts\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - aftermarket\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /aftermarket/orders\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - aftermarket\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /aftermarket/catalog\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aftermarket\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /aftermarket/catalog\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - aftermarket\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /aftermarket/templates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aftermarket\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /aftermarket/templates\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - aftermarket\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /aftermarket/renewals\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aftermarket\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /aftermarket/renewals/drafts\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - aftermarket\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /aftermarket/quotes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aftermarket\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /aftermarket/quotes/{qid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aftermarket\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /aftermarket/quotes/{qid}/status\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - aftermarket\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /aftermarket/ledger\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aftermarket\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /aftermarket/settings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aftermarket\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /aftermarket/settings\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - aftermarket\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /addons\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/win-loss\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - insights:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/waterfall\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - insights:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/profile\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - insights:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/profile\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - insights:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /insights/profitability\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - insights:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/waterfall/{step}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - insights:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/discounts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - insights:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/deals\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - insights:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/deals\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - insights:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /insights/deals\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - insights:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ledger\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - insights:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deal-desk/guardrails\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - dealdesk\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deal-desk/guardrails\n\
  \  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - dealdesk\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deal-desk/reviews\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - dealdesk\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deal-desk/reviews\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - dealdesk\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deal-desk/reviews/{qid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - dealdesk\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deal-desk/reviews/{qid}/decision\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - dealdesk\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deal-desk/history\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - dealdesk\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deal-desk/ledger\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - dealdesk\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /price-governance\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - pricebook:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price-governance/price-book\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - pricebook:propose\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /price-governance/quotes\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - pricebook:propose\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /price-governance/pass-throughs\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - pricebook:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price-governance/pass-throughs\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - pricebook:propose\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /price-governance/pass-throughs/{rid}/expire\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - pricebook:propose\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /price-governance/pass-throughs/applications\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - pricebook:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price-governance/rollouts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - pricebook:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price-governance/rollouts\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - pricebook:propose\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /price-governance/rollouts/preview\n  method: post\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - pricebook:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price-governance/rollouts/{rid}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - pricebook:propose\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /price-governance/price-files\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - pricebook:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price-governance/price-files\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - pricebook:propose\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /price-governance/price-files/{fid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - pricebook:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price-governance/price-files/{fid}/diff\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - pricebook:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price-governance/leaks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - pricebook:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rule-watch\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    -\
  \ rulewatch:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rule-watch/hits/{hid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - rulewatch:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rule-watch/check\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - rulewatch:propose\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rule-watch/letters\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - rulewatch:propose\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /rule-watch/hits/{hid}/propose\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - rulewatch:propose\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rule-watch/hits/{hid}/dismiss\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - rulewatch:propose\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rule-watch/hits/{hid}/reopen\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - rulewatch:propose\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /eco/summary\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - eco:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eco/ecos\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - eco:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eco/ecos\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - eco:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /eco/imports/{kind}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    scope:\n    - eco:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /eco/ecos/{eco}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - eco:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eco/ecos/{eco}/submit\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - eco:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /eco/ecos/{eco}/decision\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - eco:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /eco/ecos/{eco}/impact\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - eco:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eco/ecos/{eco}/erp\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - eco:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eco/ecos/{eco}/requote\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - eco:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /eco/items/{item}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - eco:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eco/ledger\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - eco:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eco/notices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - eco:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eco/notices\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - eco:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /rebates-commissions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - rebates\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rebates-commissions/uploads\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - rebates\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rebates-commissions/uploads\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - rebates\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rebates-commissions/uploads/{uid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - rebates\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rebates-commissions/uploads/{uid}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - rebates\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rebates-commissions/programs\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - rebates\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rebates-commissions/programs/{tid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - rebates\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rebates-commissions/programs/{tid}\n  method: put\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - rebates\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rebates-commissions/programs/{tid}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - rebates\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rebates-commissions/plans\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - rebates\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rebates-commissions/plans/{tid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - rebates\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (48 KB total) ---\n# Full source: https://artifacts.apis.io/nteli-io/agentic-access/nteli-io-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/nteli-io/agentic-access/nteli-io-agentic-access.yml
summary_line: 177 operations · 85 acting · 1 human-in-the-loop
tags:
- Company
- CPQ
- Quoting
- Manufacturing
- Quote-to-Cash
- Salesforce
- MCP
- Pricing
- Channel Revenue Management
---
