---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 17
api_specs:
- filename: xp-tickets-balance-api-openapi.yml
  format: yaml
  label: XP Balance API
  slug: xp-tickets-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-balance-api-openapi.yml
- filename: xp-tickets-bids-api-openapi.yml
  format: yaml
  label: XP Bids API
  slug: xp-tickets-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-bids-api-openapi.yml
- filename: xp-tickets-events-api-openapi.yml
  format: yaml
  label: XP Events API
  slug: xp-tickets-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-events-api-openapi.yml
- filename: xp-tickets-health-api-openapi.yml
  format: yaml
  label: XP Health API
  slug: xp-tickets-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-health-api-openapi.yml
- filename: xp-tickets-listings-api-openapi.yml
  format: yaml
  label: XP Listings API
  slug: xp-tickets-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-listings-api-openapi.yml
- filename: xp-tickets-performers-api-openapi.yml
  format: yaml
  label: XP Performers API
  slug: xp-tickets-performers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-performers-api-openapi.yml
- filename: xp-tickets-request-for-bids-api-openapi.yml
  format: yaml
  label: XP Request For Bids API
  slug: xp-tickets-request-for-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-request-for-bids-api-openapi.yml
- filename: xp-tickets-tickets-api-openapi.yml
  format: yaml
  label: XP Tickets API
  slug: xp-tickets-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-tickets-api-openapi.yml
- filename: xp-tickets-venues-api-openapi.yml
  format: yaml
  label: XP Venues API
  slug: xp-tickets-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-venues-api-openapi.yml
consequence_counts:
  physical: 1
  read: 17
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: XP Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/exchange/listings/{id}/transferred
operation_count: 31
overview: 'XP exposes 31 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 13 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: XP
provider_slug: xp-tickets
slug: xp-tickets-agentic-access
source_filename: xp-tickets-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/xp-tickets-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 17\n    acting: 14\n  by_consequence:\n    read: 17\n    write: 13\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/exchange/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exchange/events\n  method: get\n  operationId: list_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exchange/events/facets\n\
  \  method: get\n  operationId: list_event_facets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exchange/events/{id}\n  method: get\n  operationId: get_event\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exchange/venues\n  method: get\n  operationId: list_venues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exchange/venues/{id}\n  method: get\n  operationId: get_venue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exchange/performers\n  method: get\n  operationId: list_performers\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exchange/performers/facets\n  method: get\n  operationId: list_performer_facets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exchange/performers/{id}\n  method: get\n  operationId: get_performer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exchange/request-for-bids\n  method: get\n  operationId: list_request_for_bids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exchange/bids\n  method: get\n  operationId: list_bids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /api/v1/exchange/bids\n  method: post\n  operationId: create_bid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/exchange/bids/{id}\n  method: get\n  operationId: get_bid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exchange/bids/{id}\n  method: patch\n  operationId: update_bid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/exchange/bids/{id}/deadline\n\
  \  method: post\n  operationId: trigger_bid_deadline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/exchange/bids/{id}/rescind\n  method: post\n  operationId: rescind_bid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/exchange/bids/{id}/raise\n  method: post\n  operationId: raise_bid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n \
  \     - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/exchange/request-for-bids/{id}\n  method: get\n  operationId: get_request_for_bids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exchange/request-for-bids/{id}/meet-asking-price\n  method: post\n  operationId: meet_asking_price\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/exchange/balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exchange/events/resolve\n  method: post\n  operationId: resolve_events\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/exchange/listings\n  method: post\n  operationId: create_listing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/exchange/listings\n  method: get\n  operationId: list_listings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exchange/listings/{id}\n  method: get\n  operationId: get_listing\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exchange/listings/{id}\n  method: patch\n  operationId: update_listing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/exchange/listings/{id}/accept\n  method: post\n  operationId: accept_listing_bid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/exchange/listings/{id}/delist\n  method: post\n  operationId: delist_listing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/exchange/listings/{id}/confirm\n  method: post\n  operationId: confirm_listing_sale\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/exchange/listings/{id}/reject\n  method: post\n  operationId: reject_listing_sale\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/exchange/listings/{id}/transferred\n\
  \  method: post\n  operationId: mark_listing_transferred\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/exchange/ticket-price-matrix\n  method: get\n  operationId: get_ticket_price_matrix\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/xp-tickets/agentic-access/xp-tickets-agentic-access.yml
summary_line: 31 operations · 14 acting
tags:
- Ticketing
- Marketplace
- Event
- Fans
- Transparency
---
