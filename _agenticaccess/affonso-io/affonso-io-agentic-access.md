---
acting_count: 82
action_class_counts:
  acting: 82
  connected: 64
api_specs:
- filename: affonso-io-affiliate-finder-api-openapi.yml
  format: yaml
  label: Affonso Affiliate Finder API
  slug: affonso-io-affiliate-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-affiliate-finder-api-openapi.yml
- filename: affonso-io-affiliates-api-openapi.yml
  format: yaml
  label: Affonso Affiliates API
  slug: affonso-io-affiliates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-affiliates-api-openapi.yml
- filename: affonso-io-billing-api-openapi.yml
  format: yaml
  label: Affonso Billing API
  slug: affonso-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-billing-api-openapi.yml
- filename: affonso-io-clicks-api-openapi.yml
  format: yaml
  label: Affonso Clicks API
  slug: affonso-io-clicks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-clicks-api-openapi.yml
- filename: affonso-io-commissions-api-openapi.yml
  format: yaml
  label: Affonso Commissions API
  slug: affonso-io-commissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-commissions-api-openapi.yml
- filename: affonso-io-conversions-api-openapi.yml
  format: yaml
  label: Affonso Conversions API
  slug: affonso-io-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-conversions-api-openapi.yml
- filename: affonso-io-coupons-api-openapi.yml
  format: yaml
  label: Affonso Coupons API
  slug: affonso-io-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-coupons-api-openapi.yml
- filename: affonso-io-discovery-api-openapi.yml
  format: yaml
  label: Affonso Discovery API
  slug: affonso-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-discovery-api-openapi.yml
- filename: affonso-io-embed-api-openapi.yml
  format: yaml
  label: Affonso Embed API
  slug: affonso-io-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-embed-api-openapi.yml
- filename: affonso-io-events-api-openapi.yml
  format: yaml
  label: Affonso Events API
  slug: affonso-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-events-api-openapi.yml
- filename: affonso-io-fraud-events-api-openapi.yml
  format: yaml
  label: Affonso Fraud Events API
  slug: affonso-io-fraud-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-fraud-events-api-openapi.yml
- filename: affonso-io-marketplace-api-openapi.yml
  format: yaml
  label: Affonso Marketplace API
  slug: affonso-io-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-marketplace-api-openapi.yml
- filename: affonso-io-onboarding-api-openapi.yml
  format: yaml
  label: Affonso Onboarding API
  slug: affonso-io-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-onboarding-api-openapi.yml
- filename: affonso-io-payouts-api-openapi.yml
  format: yaml
  label: Affonso Payouts API
  slug: affonso-io-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-payouts-api-openapi.yml
- filename: affonso-io-program-settings-api-openapi.yml
  format: yaml
  label: Affonso Program Settings API
  slug: affonso-io-program-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-program-settings-api-openapi.yml
- filename: affonso-io-promotion-urls-api-openapi.yml
  format: yaml
  label: Affonso Promotion URLs API
  slug: affonso-io-promotion-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-promotion-urls-api-openapi.yml
- filename: affonso-io-referrals-api-openapi.yml
  format: yaml
  label: Affonso Referrals API
  slug: affonso-io-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-referrals-api-openapi.yml
- filename: affonso-io-signups-api-openapi.yml
  format: yaml
  label: Affonso Signups API
  slug: affonso-io-signups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-signups-api-openapi.yml
- filename: affonso-io-sources-api-openapi.yml
  format: yaml
  label: Affonso Sources API
  slug: affonso-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-sources-api-openapi.yml
- filename: affonso-io-tags-api-openapi.yml
  format: yaml
  label: Affonso Tags API
  slug: affonso-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affonso-io/openapi/affonso-io-tags-api-openapi.yml
consequence_counts:
  physical: 4
  read: 64
  safety-critical: 1
  write: 77
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Affonso Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /program/groups/{groupId}/promotion-url-default
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /conversions/{id}/refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /payouts/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payouts/{id}/revert
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /program/payment-terms
operation_count: 146
overview: 'Affonso exposes 146 API operations that an AI agent could call, of which 82 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 64 read, 77 write, 4 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Affonso
provider_slug: affonso-io
slug: affonso-io-agentic-access
source_filename: affonso-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/affonso-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 146\n  by_action_class:\n    connected: 64\n    acting: 82\n  by_consequence:\n    read: 64\n    write: 77\n    physical: 4\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /affiliates\n  method: get\n  operationId: listAffiliates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /affiliates\n  method: post\n  operationId: createAffiliate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /affiliates/{id}\n  method: get\n  operationId: getAffiliate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /affiliates/{id}\n  method: put\n  operationId: updateAffiliate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /affiliates/{id}\n  method: delete\n  operationId: deleteAffiliate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /affiliates/{id}/analytics\n  method: get\n  operationId: getAffiliateAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /affiliates/{id}/portal-token\n  method: post\n  operationId: generatePortalToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags\n  method: get\n  operationId: listTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags\n  method: post\n  operationId: createTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{id}\n  method: get\n  operationId: getTag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{id}\n  method: patch\n  operationId: updateTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{id}\n  method: delete\n  operationId: deleteTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /tags/assignments\n  method: post\n  operationId: updateAffiliateTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fraud-events\n  method: get\n  operationId: listFraudEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fraud-events/confirm\n  method: post\n  operationId: confirmFraudEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fraud-events/resolve\n\
  \  method: post\n  operationId: resolveFraudEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /referrals\n  method: get\n  operationId: listReferrals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /referrals\n  method: post\n  operationId: createReferral\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /referrals/{id}\n  method: get\n  operationId: getReferral\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /referrals/{id}\n  method: put\n  operationId: updateReferral\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /referrals/{id}\n  method: delete\n  operationId: deleteReferral\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /track\n  method: post\n  operationId: trackPublicClick\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clicks\n  method: post\n  operationId: trackClick\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clicks/{id}\n  method: delete\n  operationId: deleteClick\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signups\n  method: post\n  operationId: createSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /commissions\n  method: get\n  operationId: listCommissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /commissions\n  method: post\n  operationId: createCommission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /commissions/bonus\n  method: post\n  operationId: createBonusEarning\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversions\n  method: post\n  operationId: createConversion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversions/{id}/refund\n  method: post\n  operationId: refundConversion\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events\n  method: post\n  operationId: createEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sources/segment/events\n  method: post\n  operationId: createSegmentSourceEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sources/{source}/events\n  method: post\n  operationId: createSourceEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /commissions/{id}\n  method: get\n  operationId: getCommission\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /commissions/{id}\n  method: put\n  operationId: updateCommission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /commissions/{id}\n  method: delete\n  operationId: deleteCommission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/invoices\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /payouts\n  method: get\n  operationId: listPayouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payouts/{id}\n  method: get\n  operationId: getPayout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payouts/{id}\n  method: put\n  operationId: updatePayout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payouts/{id}/revert\n  method: post\n  operationId: revertPayout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embed/token\n  method: post\n  operationId: createEmbedToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /coupons\n  method: get\n  operationId: listCoupons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coupons\n  method: post\n  operationId: createCoupon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /coupons/{id}\n  method: get\n  operationId: getCoupon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coupons/{id}\n  method: delete\n  operationId: deleteCoupon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace\n  method: get\n  operationId: listMarketplacePrograms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/campaigns\n  method: get\n  operationId: listMarketplaceCampaigns\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/campaigns/{id}\n  method: get\n  operationId: getMarketplaceCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/{id}\n  method: get\n  operationId: getMarketplaceProgram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program\n  method: get\n  operationId: getProgram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program\n  method: patch\n  operationId: updateProgram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program\n  method: put\n  operationId: putProgram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/brand\n  method: get\n  operationId: getBrandMarketProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/brand\n  method: patch\n  operationId: updateBrandMarketProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/promotion-urls\n  method: get\n  operationId: listPromotionUrls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/promotion-urls\n  method: post\n  operationId: createPromotionUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/promotion-urls/default\n  method: put\n  operationId: setProgramPromotionUrlDefault\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /program/promotion-urls/{id}\n  method: get\n  operationId: getPromotionUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/promotion-urls/{id}\n  method: patch\n  operationId: updatePromotionUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/promotion-urls/{id}\n  method: delete\n  operationId: deletePromotionUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /program/groups/{groupId}/promotion-url-default\n  method: put\n  operationId: setGroupPromotionUrlDefault\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /program/payment-terms\n  method: get\n  operationId: getPaymentTerms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/payment-terms\n  method: patch\n  operationId: updatePaymentTerms\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/tracking\n  method: get\n  operationId: getTrackingSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/tracking\n  method: patch\n  operationId: updateTrackingSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/restrictions\n  method: get\n  operationId: getRestrictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/restrictions\n  method: patch\n  operationId: updateRestrictions\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/groups/{groupId}/incentives\n  method: get\n  operationId: listGroupIncentives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/groups/{groupId}/incentives\n  method: post\n  operationId: createGroupIncentive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/groups/{groupId}/incentives/{id}\n  method: get\n  operationId: getGroupIncentive\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/groups/{groupId}/incentives/{id}\n  method: patch\n  operationId: updateGroupIncentive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/groups/{groupId}/incentives/{id}\n  method: delete\n  operationId: deleteGroupIncentive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/groups\n  method: get\n  operationId: listGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/groups\n  method: post\n  operationId: createGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/groups/{id}\n  method: get\n  operationId: getGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/groups/{id}\n  method: patch\n  operationId: updateGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/groups/{id}\n\
  \  method: delete\n  operationId: deleteGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/creatives\n  method: get\n  operationId: listCreatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/creatives\n  method: post\n  operationId: createCreative\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/creatives/{id}\n  method: get\n  operationId: getCreative\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/creatives/{id}\n  method: patch\n  operationId: updateCreative\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/creatives/{id}\n  method: delete\n  operationId: deleteCreative\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/campaigns\n  method: get\n  operationId: listProgramCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/campaigns\n  method: post\n  operationId: createProgramCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/campaigns/{id}\n  method: get\n  operationId: getProgramCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/campaigns/{id}\n  method: patch\n  operationId: updateProgramCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /program/campaigns/{id}/applications\n  method: get\n  operationId: listCampaignApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/campaigns/{id}/applications\n  method: post\n  operationId: applyToCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/campaigns/{id}/applications/{applicationId}/accept\n  method: post\n  operationId: acceptCampaignApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /program/campaigns/{id}/submissions/{submissionId}/approve\n  method: post\n  operationId: approveCampaignSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/campaigns/{id}/applications/{applicationId}/reject\n  method: post\n  operationId: rejectCampaignApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/campaigns/{id}/applications/{applicationId}/condition\n  method: patch\n  operationId: updateCampaignRetainerCondition\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/campaigns/{id}/applications/{applicationId}/end-retainer\n  method: post\n  operationId: endCampaignRetainer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/campaigns/{id}/applications/{applicationId}/resume-retainer\n  method: post\n  operationId: resumeCampaignRetainer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /program/campaigns/{id}/retainer-periods\n  method: get\n  operationId: listCampaignRetainerPeriods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/campaigns/{id}/retainer-periods/{periodId}/approve\n  method: post\n  operationId: approveCampaignRetainerPeriod\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/campaigns/{id}/retainer-periods/{periodId}/reject\n  method: post\n  operationId: rejectCampaignRetainerPeriod\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/notifications\n  method: get\n  operationId: listNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/notifications/{emailTypeId}\n  method: patch\n  operationId: updateNotificationSetting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/portal\n  method: get\n  operationId: getPortalSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/portal\n  method: patch\n  operationId:\
  \ updatePortalSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program/fraud-rules\n  method: get\n  operationId: getFraudRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program/fraud-rules\n  method: patch\n  operationId: updateFraudRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /onboarding-form\n  method: get\n  operationId: getOnboardingForm\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /onboarding-form\n  method: post\n  operationId: createOnboardingForm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /onboarding-form\n  method: patch\n  operationId: updateOnboardingForm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (42 KB total) ---\n# Full source: https://artifacts.apis.io/affonso-io/agentic-access/affonso-io-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/affonso-io/agentic-access/affonso-io-agentic-access.yml
summary_line: 146 operations · 82 acting · 1 human-in-the-loop
tags:
- Company
- Affiliate Marketing
- Partner Programs
- Referrals
- Commissions
- Payouts
- Software-as-a-Service
- MCP
---
