---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 23
api_specs:
- filename: myzone-accounts-api-openapi.yml
  format: yaml
  label: Myzone Accounts API
  slug: myzone-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-accounts-api-openapi.yml
- filename: myzone-biometrics-api-openapi.yml
  format: yaml
  label: Myzone Biometrics API
  slug: myzone-biometrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-biometrics-api-openapi.yml
- filename: myzone-challenges-api-openapi.yml
  format: yaml
  label: Myzone Challenges API
  slug: myzone-challenges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-challenges-api-openapi.yml
- filename: myzone-classes-and-booking-api-openapi.yml
  format: yaml
  label: Myzone Classes And Booking API
  slug: myzone-classes-and-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-classes-and-booking-api-openapi.yml
- filename: myzone-facilities-api-openapi.yml
  format: yaml
  label: Myzone Facilities API
  slug: myzone-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-facilities-api-openapi.yml
- filename: myzone-groups-api-openapi.yml
  format: yaml
  label: Myzone Groups API
  slug: myzone-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-groups-api-openapi.yml
- filename: myzone-moves-api-openapi.yml
  format: yaml
  label: Myzone Moves API
  slug: myzone-moves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-moves-api-openapi.yml
- filename: myzone-reports-api-openapi.yml
  format: yaml
  label: Myzone Reports API
  slug: myzone-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-reports-api-openapi.yml
- filename: myzone-webhooks-api-openapi.yml
  format: yaml
  label: Myzone Webhooks API
  slug: myzone-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myzone/openapi/myzone-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 23
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Myzone Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/classes/occurrences/bookings/{bookingId}/delete
operation_count: 41
overview: 'Myzone exposes 41 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 17 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Myzone
provider_slug: myzone
slug: myzone-agentic-access
source_filename: myzone-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/myzone-external-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 23\n    acting: 18\n  by_consequence:\n    read: 23\n    write: 17\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/accounts/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:accounts\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:accounts\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{accountId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:accounts\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{accountId}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:accounts\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{accountId}/biometrics\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:biometrics\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{accountId}/biometrics\n  method: put\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:biometrics\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{accountId}/devices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:accounts\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{accountId}/devices\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:accounts\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{accountId}/devices/{deviceId}\n  method: delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{accountId}/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:accounts\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/biometrics\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:biometrics\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/challenges\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:challenges\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/challenges/{challengeId}/leaderboard\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:challenges\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/classes/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:classes_and_bookings\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/classes/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:classes_and_bookings\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/classes/occurrences/bookings/{bookingId}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - delete:classes_and_bookings\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/classes/occurrences/bookings/{bookingId}/delete\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/classes/occurrences/{occurrenceId}/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:classes_and_bookings\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/classes/occurrences/{occurrenceId}/\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:classes_and_bookings\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/classes/occurrences/{occurrenceId}/bookings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:classes_and_bookings\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/classes/occurrences/{occurrenceId}/bookings\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:classes_and_bookings\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/classes/shared/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    -\
  \ read:classes_and_bookings\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/classes/{classId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:classes_and_bookings\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/classes/{classId}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:classes_and_bookings\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/classes/{classId}/delete\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:classes_and_bookings\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/classes/{classId}/occurrences/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:classes_and_bookings\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/classtemplates/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:classes_and_bookings\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/facilities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:facilities\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/facilities/{facilityId}/groups\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:groups\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/facilities/{facilityId}/groups/{groupId}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - delete:groups\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/facilities/{facilityId}/groups/{groupId}/users\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:groups\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/facilities/{facilityId}/removeaccounts\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:accounts\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/facilities/{facilityId}/reports/{report}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:reports\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/groups\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:groups\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/groups/accounts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:groups\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/moves/{accountId}\n  method:\
  \ get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:moves\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/moves/{accountId}/{moveId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:moves\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/moves/{moveId}/reports/{report}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:moves:hr\n    - read:reports\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - read:moves\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /v1/webhooks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/myzone/agentic-access/myzone-agentic-access.yml
summary_line: 41 operations · 18 acting
tags:
- Fitness
- Motivation Technology
- Wearables
- Gym Management
- Software-as-a-Service
- Company
---
