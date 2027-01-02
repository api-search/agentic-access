---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 10
api_specs:
- filename: walletpassbuilder-com-activity-api-openapi.yml
  format: yaml
  label: WalletPassBuilder Activity API
  slug: walletpassbuilder-com-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletpassbuilder-com/openapi/walletpassbuilder-com-activity-api-openapi.yml
- filename: walletpassbuilder-com-credits-api-openapi.yml
  format: yaml
  label: WalletPassBuilder Credits API
  slug: walletpassbuilder-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletpassbuilder-com/openapi/walletpassbuilder-com-credits-api-openapi.yml
- filename: walletpassbuilder-com-events-api-openapi.yml
  format: yaml
  label: WalletPassBuilder Events API
  slug: walletpassbuilder-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletpassbuilder-com/openapi/walletpassbuilder-com-events-api-openapi.yml
- filename: walletpassbuilder-com-loyalty-api-openapi.yml
  format: yaml
  label: WalletPassBuilder Loyalty API
  slug: walletpassbuilder-com-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletpassbuilder-com/openapi/walletpassbuilder-com-loyalty-api-openapi.yml
- filename: walletpassbuilder-com-me-api-openapi.yml
  format: yaml
  label: WalletPassBuilder Me API
  slug: walletpassbuilder-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletpassbuilder-com/openapi/walletpassbuilder-com-me-api-openapi.yml
- filename: walletpassbuilder-com-notifications-api-openapi.yml
  format: yaml
  label: WalletPassBuilder Notifications API
  slug: walletpassbuilder-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletpassbuilder-com/openapi/walletpassbuilder-com-notifications-api-openapi.yml
- filename: walletpassbuilder-com-passes-api-openapi.yml
  format: yaml
  label: WalletPassBuilder Passes API
  slug: walletpassbuilder-com-passes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletpassbuilder-com/openapi/walletpassbuilder-com-passes-api-openapi.yml
- filename: walletpassbuilder-com-places-api-openapi.yml
  format: yaml
  label: WalletPassBuilder Places API
  slug: walletpassbuilder-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletpassbuilder-com/openapi/walletpassbuilder-com-places-api-openapi.yml
consequence_counts:
  physical: 2
  read: 10
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WalletPassBuilder Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /events
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /passes/{id}/notifications
operation_count: 18
overview: 'WalletPassBuilder exposes 18 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 6 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WalletPassBuilder
provider_slug: walletpassbuilder-com
slug: walletpassbuilder-com-agentic-access
source_filename: walletpassbuilder-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/walletpassbuilder-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 10\n    acting: 8\n  by_consequence:\n    read: 10\n    write: 6\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /passes\n  method: get\n  operationId: listPasses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /passes\n  method: post\n  operationId: createPass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /passes/{id}\n  method: get\n  operationId: getPass\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /passes/{id}\n  method: patch\n  operationId: updatePass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /passes/{id}\n  method: delete\n  operationId: deletePass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /passes/{id}/recipients\n\
  \  method: get\n  operationId: findRecipients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /passes/{id}/recipients\n  method: post\n  operationId: addRecipient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /passes/{id}/recipients/{recipientId}\n  method: patch\n  operationId: updateRecipient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /activity\n  method: get\n  operationId: listWalletActivity\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /loyalty/members\n  method: get\n  operationId: listLoyaltyMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /places\n  method: get\n  operationId: searchPlaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /places/{placeId}\n  method: get\n\
  \  operationId: getPlace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /passes/{id}/notifications\n  method: post\n  operationId: sendNotification\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notifications\n  method: get\n  operationId: listNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notifications/{id}\n  method: delete\n  operationId: cancelNotification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events\n  method: post\n  operationId: sendEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/walletpassbuilder-com/agentic-access/walletpassbuilder-com-agentic-access.yml
summary_line: 18 operations · 8 acting
tags:
- Wallet Passes
- Loyalty
- Membership
- Coupons
- Gift Cards
- Event Tickets
- Digital Cards
---
