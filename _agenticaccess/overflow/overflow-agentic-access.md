---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 30
api_specs:
- filename: overflow-campaigns-api-openapi.yml
  format: yaml
  label: Overflow Campaigns API
  slug: overflow-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-campaigns-api-openapi.yml
- filename: overflow-chargebacks-api-openapi.yml
  format: yaml
  label: Overflow Chargebacks API
  slug: overflow-chargebacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-chargebacks-api-openapi.yml
- filename: overflow-contributions-api-openapi.yml
  format: yaml
  label: Overflow Contributions API
  slug: overflow-contributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-contributions-api-openapi.yml
- filename: overflow-deposits-api-openapi.yml
  format: yaml
  label: Overflow Deposits API
  slug: overflow-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-deposits-api-openapi.yml
- filename: overflow-donors-api-openapi.yml
  format: yaml
  label: Overflow Donors API
  slug: overflow-donors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-donors-api-openapi.yml
- filename: overflow-locations-api-openapi.yml
  format: yaml
  label: Overflow Locations API
  slug: overflow-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-locations-api-openapi.yml
- filename: overflow-payment-methods-api-openapi.yml
  format: yaml
  label: Overflow Payment Methods API
  slug: overflow-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-payment-methods-api-openapi.yml
- filename: overflow-payments-api-openapi.yml
  format: yaml
  label: Overflow Payments API
  slug: overflow-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-payments-api-openapi.yml
- filename: overflow-refunds-api-openapi.yml
  format: yaml
  label: Overflow Refunds API
  slug: overflow-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-refunds-api-openapi.yml
- filename: overflow-status-api-openapi.yml
  format: yaml
  label: Overflow Status API
  slug: overflow-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-status-api-openapi.yml
- filename: overflow-subscriptions-api-openapi.yml
  format: yaml
  label: Overflow Subscriptions API
  slug: overflow-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-subscriptions-api-openapi.yml
- filename: overflow-tap-api-openapi.yml
  format: yaml
  label: Overflow Tap API
  slug: overflow-tap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-tap-api-openapi.yml
- filename: overflow-webhooks-api-openapi.yml
  format: yaml
  label: Overflow Webhooks API
  slug: overflow-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 30
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Overflow Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v3/contributions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v3/contributions/{contributionId}/initiate-refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v3/payments/authorize
operation_count: 38
overview: 'Overflow exposes 38 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 5 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Overflow
provider_slug: overflow
slug: overflow-agentic-access
source_filename: overflow-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/overflow-campaigns-api-openapi.yml, openapi/overflow-chargebacks-api-openapi.yml,\n  openapi/overflow-contributions-api-openapi.yml, openapi/overflow-deposits-api-openapi.yml,\n  openapi/overflow-donors-api-openapi.yml, openapi/overflow-locations-api-openapi.yml, openapi/overflow-payment-methods-api-openapi.yml,\n  openapi/overflow-payments-api-openapi.yml, openapi/overflow-refunds-api-openapi.yml, openapi/overflow-status-api-openapi.yml,\n  openapi/overflow-subscriptions-api-openapi.yml, openapi/overflow-tap-api-openapi.yml, openapi/overflow-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    connected: 30\n    acting: 8\n  by_consequence:\n\
  \    read: 30\n    physical: 3\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v3/campaigns\n  method: get\n  operationId: OpenApiCampaignsController_getCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/campaigns/{campaignId}\n  method: get\n  operationId: OpenApiCampaignsController_getCampaignById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/chargebacks\n  method: get\n  operationId: OpenApiChargebacksController_getChargebacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/chargebacks/{chargebackId}\n  method: get\n  operationId: OpenApiChargebacksController_getChargebackById\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/contributions\n  method: get\n  operationId: OpenApiContributionsController_getContributions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/contributions\n  method: post\n  operationId: OpenApiContributionsController_chargeCashPaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/contributions/{contributionId}\n  method: get\n  operationId: OpenApiContributionsController_getContributionById\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/contributions/{contributionId}/initiate-refund\n  method: post\n  operationId: OpenApiContributionsController_initiateRefund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/deposits\n  method: get\n  operationId: OpenApiDepositsController_getDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/deposits/{depositId}\n  method: get\n  operationId: OpenApiDepositsController_getDepositById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/deposits/{depositId}/summary\n  method: get\n  operationId: OpenApiDepositsController_getDepositSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/donors\n  method: get\n  operationId: OpenApiDonorProfilesController_getDonorProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/donors\n  method: post\n  operationId: OpenApiDonorProfilesController_createDonorProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/donors/{donorId}\n  method: get\n\
  \  operationId: OpenApiDonorProfilesController_getDonorProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/donors/{donorId}\n  method: patch\n  operationId: OpenApiDonorProfilesController_updateDonorProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/locations\n  method: get\n  operationId: OpenApiLocationsController_getLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/locations/{locationId}\n  method: get\n  operationId: OpenApiLocationsController_getLocationById\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/payment-methods/{donorId}\n  method: get\n  operationId: OpenApiPaymentMethodsController_getPaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/payments/authorize\n  method: post\n  operationId: OpenApiPaymentsController_authorizePayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/refunds\n  method: get\n  operationId: OpenApiRefundsController_getRefunds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/refunds/{refundId}\n  method: get\n  operationId: OpenApiRefundsController_getRefundById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/health\n  method: get\n  operationId: OpenApiController_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/subscriptions/{donorId}\n  method: post\n  operationId: OpenApiSubscriptionsController_createSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/subscriptions/{donorId}\n  method: get\n  operationId:\
  \ OpenApiSubscriptionsController_getSubscriptionsByDonorProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/subscriptions\n  method: get\n  operationId: OpenApiSubscriptionsController_getSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/subscriptions/{donorId}/{subscriptionId}\n  method: get\n  operationId: OpenApiSubscriptionsController_getSubscriptionById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/subscriptions/{donorId}/{subscriptionId}\n  method: patch\n  operationId: OpenApiSubscriptionsController_updateSubscriptionById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/subscriptions/{donorId}/{subscriptionId}\n  method: delete\n  operationId: OpenApiSubscriptionsController_cancelSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/tap/destinations\n  method: get\n  operationId: OpenApiTapDestinationsController_getDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/tap/destinations/{destinationId}\n  method: get\n  operationId: OpenApiTapDestinationsController_getDestinationById\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/tap/devices\n  method: get\n  operationId: OpenApiTapDevicesController_getDevices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/tap/devices/{deviceId}\n  method: get\n  operationId: OpenApiTapDevicesController_getDeviceById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/tap/events\n  method: get\n  operationId: OpenApiTapEventsController_getEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/tap/groups\n  method: get\n  operationId: OpenApiTapGroupsController_getGroups\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/tap/groups/{groupId}\n  method: get\n  operationId: OpenApiTapGroupsController_getGroupById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/webhooks\n  method: get\n  operationId: OpenApiWebhooksController_getWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/webhooks/{webhookId}\n  method: get\n  operationId: OpenApiWebhooksController_getWebhookById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/webhooks/{webhookId}/event-logs\n  method: get\n  operationId: OpenApiWebhooksController_getWebhookEventLogs\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/overflow/agentic-access/overflow-agentic-access.yml
summary_line: 38 operations · 8 acting
tags:
- Company
- Fintech
- Payments
- Donations
- Fundraising
- Non-Profit
- Giving
- Recurring Payments
- Webhook
- Cryptocurrency
---
