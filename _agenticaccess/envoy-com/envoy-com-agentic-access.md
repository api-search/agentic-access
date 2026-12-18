---
acting_count: 29
action_class_counts:
  acting: 29
  connected: 30
api_specs:
- filename: envoy-com-blocklists-api-openapi.yml
  format: yaml
  label: Envoy Blocklists API
  slug: envoy-com-blocklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-blocklists-api-openapi.yml
- filename: envoy-com-companies-api-openapi.yml
  format: yaml
  label: Envoy Companies API
  slug: envoy-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-companies-api-openapi.yml
- filename: envoy-com-deliveries-api-openapi.yml
  format: yaml
  label: Envoy Deliveries API
  slug: envoy-com-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-deliveries-api-openapi.yml
- filename: envoy-com-desks-api-openapi.yml
  format: yaml
  label: Envoy Desks API
  slug: envoy-com-desks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-desks-api-openapi.yml
- filename: envoy-com-devices-api-openapi.yml
  format: yaml
  label: Envoy Devices API
  slug: envoy-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-devices-api-openapi.yml
- filename: envoy-com-employees-api-openapi.yml
  format: yaml
  label: Envoy Employees API
  slug: envoy-com-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-employees-api-openapi.yml
- filename: envoy-com-entries-api-openapi.yml
  format: yaml
  label: Envoy Entries API
  slug: envoy-com-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-entries-api-openapi.yml
- filename: envoy-com-flows-api-openapi.yml
  format: yaml
  label: Envoy Flows API
  slug: envoy-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-flows-api-openapi.yml
- filename: envoy-com-invites-api-openapi.yml
  format: yaml
  label: Envoy Invites API
  slug: envoy-com-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-invites-api-openapi.yml
- filename: envoy-com-locations-api-openapi.yml
  format: yaml
  label: Envoy Locations API
  slug: envoy-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-locations-api-openapi.yml
- filename: envoy-com-recurringinvites-api-openapi.yml
  format: yaml
  label: Envoy Recurring Invites API
  slug: envoy-com-recurringinvites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-recurringinvites-api-openapi.yml
- filename: envoy-com-reservations-api-openapi.yml
  format: yaml
  label: Envoy Reservations API
  slug: envoy-com-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-reservations-api-openapi.yml
- filename: envoy-com-spaces-api-openapi.yml
  format: yaml
  label: Envoy Spaces API
  slug: envoy-com-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-spaces-api-openapi.yml
- filename: envoy-com-work-schedules-api-openapi.yml
  format: yaml
  label: Envoy Work Schedules API
  slug: envoy-com-work-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-work-schedules-api-openapi.yml
consequence_counts:
  physical: 2
  read: 30
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Envoy Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/reservations/{id}/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/work-schedules/{id}/checkout
operation_count: 59
overview: 'Envoy exposes 59 API operations that an AI agent could call, of which 29 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 27 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Envoy
provider_slug: envoy-com
slug: envoy-com-agentic-access
source_filename: envoy-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/envoy-com-core-openapi.yml, openapi/envoy-com-legacy-visitor-openapi.yml, openapi/envoy-com-spaces-openapi.yml,\n  openapi/envoy-com-visitors-and-workplace-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 59\n  by_action_class:\n    connected: 30\n    acting: 29\n  by_consequence:\n    read: 30\n    write: 27\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /rest/v1/companies\n  method: get\n  operationId: companies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - companies.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rest/v1/locations/{id}\n  method: get\n  operationId:\
  \ location\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - locations.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rest/v1/locations\n  method: get\n  operationId: locations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - locations.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a/visitors/api/v3/invites\n  method: post\n  operationId: create-invite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /a/visitors/api/v3/invites\n  method: get\n  operationId: retrieve-invite-by-date\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /api/configuration/employee_list\n  method: post\n  operationId: CSVUploadEmployees\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /a/visitors/api/v2/entries/{entry-id}\n  method: patch\n  operationId: delete-entry-by-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /a/visitors/api/v2/entries/{entry-id}\n  method: get\n  operationId:\
  \ retrieve-entry-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /a/visitors/api/v2/entries\n  method: post\n  operationId: https://app.envoy.com/a/visitors/api/v2/entries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /a/visitors/api/v2/entries\n  method: get\n  operationId: retrieve-entries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /a/visitors/api/v3/devices\n  method: get\n  operationId: retrieve-devices\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /a/visitors/api/v3/employees\n  method: get\n  operationId: retrieve-employees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /a/visitors/api/v3/flows\n  method: get\n  operationId: retrieve-flows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /a/visitors/api/v3/invites/{invite-id}\n  method: get\n  operationId: retrieve-invite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n    - write\n- path: /a/visitors/api/v3/invites/{invite-id}\n\
  \  method: patch\n  operationId: update-invite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n    - write\n- path: /v1/reservations/{id}/cancel\n  method: post\n  operationId: cancelReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - reservations.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reservations/{Id}/checkin\n  method: post\n  operationId: checkinReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - reservations.read\n    - reservations.write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reservations/{id}/checkout\n  method: post\n  operationId: checkoutReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - reservations.write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/desks\n  method: post\n  operationId: createDesk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - spaces.read\n    - spaces.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /v1/desks\n  method: get\n  operationId: desks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - spaces.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reservations\n  method: post\n  operationId: createReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - employees.read\n    - reservations.read\n    - reservations.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reservations\n  method: get\n  operationId: reservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - employees.read\n    - reservations.read\n    - spaces.read\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/desks/{id}\n  method: delete\n  operationId: deleteDesk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - spaces.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/desks/{id}\n  method: get\n  operationId: desk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - spaces.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/desks/{id}\n  method: patch\n  operationId: updateDesk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - spaces.read\n    - spaces.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/reservations/{id}\n  method: get\n  operationId: reservation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - employees.read\n    - reservations.read\n    - spaces.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{id}\n  method: get\n  operationId: space\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - reservations.read\n    - spaces.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces\n  method: get\n  operationId: spaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - reservations.read\n    - spaces.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blocklists/{id}\n  method: get\n  operationId: blocklist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - blacklist-filters.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blocklists/{id}\n  method: delete\n  operationId: deleteBlocklist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - blacklist-filters.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blocklists/{id}\n  method: post\n  operationId: updateBlocklist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - blacklist-filters.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blocklists\n  method: get\n  operationId: blocklists\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - blacklist-filters.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blocklists\n  method: post\n  operationId: createBlocklist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - blacklist-filters.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invites/{id}/checkin\n  method: post\n  operationId: checkinInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - entries.write\n    - intives.write\n    - invites.read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/work-schedules/{id}/checkin\n\
  \  method: post\n  operationId: checkinWorkSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - work-schedules.read\n    - work-schedules.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/work-schedules/{id}/checkout\n  method: post\n  operationId: checkoutWorkSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - work-schedules.read\n    - work-schedules.write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deliveries\n  method: post\n  operationId: createDelivery\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - deliveries.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deliveries\n  method: get\n  operationId: deliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - deliveries.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entries\n  method: post\n  operationId: createEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - employees.read\n    - entries.write\n    - invites.read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/entries\n  method: get\n  operationId: entries\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - entries.read\n    - invites.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invites\n  method: post\n  operationId: createInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - employees.read\n    - invites.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invites\n  method: get\n  operationId: invites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - invites.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recurring-invites\n  method: post\n  operationId: createRecurringInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - employees.read\n    - invites.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/work-schedules\n  method: post\n  operationId: createWorkSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - employees.read\n    - work-schedules.read\n    - work-schedules.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deliveries/{id}\n  method: delete\n  operationId: deleteDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - deliveries.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deliveries/{id}\n  method: get\n  operationId: delivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - deliveries.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invites/{id}\n  method: delete\n  operationId: deleteInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - invites.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invites/{id}\n  method: get\n  operationId: invite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - invites.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invites/{id}\n  method: post\n  operationId:\
  \ updateInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - employees.read\n    - invites.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/work-schedules/{id}\n  method: delete\n  operationId: deleteWorkSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - work-schedules.read\n    - work-schedules.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/work-schedules/{id}\n  method: get\n  operationId: workSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - work-schedules.read\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/employees/{id}\n  method: get\n  operationId: employee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - employees.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employees\n  method: get\n  operationId: employees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - employees.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entries/{id}\n  method: get\n  operationId: entry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - entries.read\n    - invites.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entries/{id}\n  method: post\n  operationId: updateEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - employees.read\n    - entries.write\n\
  \    - invites.read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flows/{id}\n  method: get\n  operationId: flow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - flows.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/flows\n  method: get\n  operationId: flows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - flows.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recurring-invites/{id}\n  method: get\n  operationId: recurringInvite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - invites.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recurring-invites/{id}\n  method: post\n  operationId:\
  \ updateRecurringInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - employees.read\n    - invites.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/envoy-com/agentic-access/envoy-com-agentic-access.yml
summary_line: 59 operations · 29 acting
tags:
- Company
- Visitor Management
- Workplace Management
- Facilities
- Security
- Webhooks
- Integrations
---
