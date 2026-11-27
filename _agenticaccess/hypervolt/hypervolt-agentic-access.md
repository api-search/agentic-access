---
acting_count: 47
action_class_counts:
  acting: 47
  connected: 58
api_specs:
- filename: hypervolt-account-api-openapi.yml
  format: yaml
  label: Hypervolt Account API
  slug: hypervolt-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-account-api-openapi.yml
- filename: hypervolt-address-api-openapi.yml
  format: yaml
  label: Hypervolt Address API
  slug: hypervolt-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-address-api-openapi.yml
- filename: hypervolt-adoption-api-openapi.yml
  format: yaml
  label: Hypervolt Adoption API
  slug: hypervolt-adoption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-adoption-api-openapi.yml
- filename: hypervolt-adoption-codes-api-openapi.yml
  format: yaml
  label: Hypervolt Adoption Codes API
  slug: hypervolt-adoption-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-adoption-codes-api-openapi.yml
- filename: hypervolt-analytics-api-openapi.yml
  format: yaml
  label: Hypervolt Analytics API
  slug: hypervolt-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-analytics-api-openapi.yml
- filename: hypervolt-charger-api-openapi.yml
  format: yaml
  label: Hypervolt Charger API
  slug: hypervolt-charger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-charger-api-openapi.yml
- filename: hypervolt-flex-registration-activity-summary-api-openapi.yml
  format: yaml
  label: Hypervolt Flex Registration Activity Summary API
  slug: hypervolt-flex-registration-activity-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-flex-registration-activity-summary-api-openapi.yml
- filename: hypervolt-jwt-refresh-api-openapi.yml
  format: yaml
  label: Hypervolt JWT Refresh API
  slug: hypervolt-jwt-refresh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-jwt-refresh-api-openapi.yml
- filename: hypervolt-metrics-api-openapi.yml
  format: yaml
  label: Hypervolt Metrics API
  slug: hypervolt-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-metrics-api-openapi.yml
- filename: hypervolt-ota-api-openapi.yml
  format: yaml
  label: Hypervolt Ota API
  slug: hypervolt-ota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-ota-api-openapi.yml
- filename: hypervolt-other-api-openapi.yml
  format: yaml
  label: Hypervolt Other API
  slug: hypervolt-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-other-api-openapi.yml
- filename: hypervolt-placement-api-openapi.yml
  format: yaml
  label: Hypervolt Placement API
  slug: hypervolt-placement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-placement-api-openapi.yml
- filename: hypervolt-profile-api-openapi.yml
  format: yaml
  label: Hypervolt Profile API
  slug: hypervolt-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-profile-api-openapi.yml
- filename: hypervolt-reporting-api-openapi.yml
  format: yaml
  label: Hypervolt Reporting API
  slug: hypervolt-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-reporting-api-openapi.yml
- filename: hypervolt-timeline-api-openapi.yml
  format: yaml
  label: Hypervolt Timeline API
  slug: hypervolt-timeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-timeline-api-openapi.yml
- filename: hypervolt-user-api-openapi.yml
  format: yaml
  label: Hypervolt User API
  slug: hypervolt-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-user-api-openapi.yml
consequence_counts:
  physical: 4
  read: 58
  safety-critical: 1
  write: 42
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Hypervolt Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /password-reset
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /placements/{id}/flex-withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /placements/{id}/handover-email
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /placements/{id}/report
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /users/{userId}/flex-payout-account
operation_count: 105
overview: 'Hypervolt exposes 105 API operations that an AI agent could call, of which 47 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 58 read, 42 write, 4 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hypervolt
provider_slug: hypervolt
slug: hypervolt-agentic-access
source_filename: hypervolt-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/hypervolt-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 105\n  by_action_class:\n    connected: 58\n    acting: 47\n  by_consequence:\n    read: 58\n    write: 42\n    physical: 4\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /users/{userId}\n  method: get\n  operationId: user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/by-email/{email}\n  method: get\n  operationId: user-by-email\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /users/{userId}/consents\n  method: get\n  operationId: user-get-consent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}/consents\n  method: put\n  operationId: user-upsert-consent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}/flex-payout-account\n  method: get\n  operationId: get-flex-bank-account-info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}/flex-payout-account\n  method: post\n  operationId: create-flex-payout-account\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}/push/register\n  method: post\n  operationId: register-push-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}/preferences\n  method: get\n  operationId: get-user-preferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}/preferences\n  method: post\n  operationId: set-user-preferences\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}/silent-push-message\n  method: get\n  operationId: get-silent-push-message\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}/silent-push-messages\n  method: get\n  operationId: get-silent-push-messages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}/past-push-notifications\n  method: get\n  operationId: get-past-push-notifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /users/{userId}/app-metadata\n  method: post\n  operationId: put-app-metadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /placements/{id}\n  method: get\n  operationId: placement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}\n  method: patch\n  operationId: placement-update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /placements/{id}/versions\n  method: get\n  operationId: placement-versions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/logs\n  method: get\n  operationId: placement-logs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/mpan-info\n  method: get\n  operationId: mpan-info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/is-flex-eligible\n  method: get\n  operationId: placement-is-flex-eligible\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/archive\n  method: post\n  operationId: placement-archive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /placements/{id}/unarchive\n  method: post\n  operationId: placement-unarchive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /placements/{id}/owner/{owner}\n  method: put\n  operationId: placement-update-owner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /placements/{id}/mms\n  method: get\n  operationId: placement-mms\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/epi-io\n  method: get\n  operationId: placement-epi-io\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/timeline/by-period/{period}/energy\n  method: get\n  operationId: placement-timeline-energy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/report\n  method: get\n  operationId: placement-report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/report\n  method: post\n  operationId: placement-send-report\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /placements/{id}/handover-email\n  method: post\n  operationId: placement-handover-email\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /placements/{id}/flex-withdraw\n  method: post\n  operationId: flex-payout-withdraw\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /placements/{id}/tariff\n  method: get\n  operationId: placement-tariff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/tariff\n  method: put\n  operationId: placement-tariff-set\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /placements/{id}/tariff/history\n  method: get\n  operationId: placement-tariff-history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/guess-mpan\n\
  \  method: post\n  operationId: guess-mpan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /placements/{id}/flex-transactions\n  method: get\n  operationId: get-flex-payout-transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/sessions\n  method: get\n  operationId: placement-sessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/composite-sessions\n  method: get\n  operationId: placement-composite-sessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/handover-link\n  method: post\n  operationId: placement-handover-link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /placements/{id}/flex-transactions/pdf\n  method: get\n  operationId: get-flex-payout-transactions-pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/metrics/wifi\n  method: get\n  operationId: placement-metrics-wifi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/metrics/power\n  method: get\n  operationId: placement-metrics-power\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/metrics/power-to-grid\n  method: get\n  operationId: placement-metrics-power-to-grid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/metrics/power-from-grid\n  method: get\n  operationId: placement-metrics-power-from-grid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/metrics/power-to-ev\n  method: get\n  operationId: placement-metrics-power-to-ev\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/metrics/grid/voltage\n  method: get\n  operationId: placement-metrics-grid-voltage\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/metrics/pilot\n  method: get\n  operationId: placement-metrics-pilot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/metrics/current-limits\n  method: get\n  operationId: placement-metrics-current-limits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/metrics/cp-current-availability\n  method: get\n  operationId: placement-metrics-cp-current-availability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /placements/{id}/metrics/faults\n  method: get\n  operationId: placement-metrics-faults\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charger/by-id/{id}\n  method: get\n  operationId: charger-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chargers/{id}\n  method: get\n  operationId: charger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chargers\n  method: get\n  operationId: id-by-mac\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chargers/{id}/adoption-token\n  method: get\n  operationId: adoption-token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /chargers/{id}/firmware\n  method: get\n  operationId: charger-firmware\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chargers/{id}/firmware\n  method: post\n  operationId: charger-firmware-upgrade\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charger/{id}/firmware-update-status\n  method: get\n  operationId: charger-firmware-update-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chargers/{id}/reconnect\n  method: post\n  operationId: charger-reconnect\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chargers/{id}/restart-firmware\n  method: post\n  operationId: charger-restart-firmware\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chargers/{id}/wake-up-routine-script\n  method: put\n  operationId: charger-wake-up-routine-script-set\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chargers/{id}/is-flex-eligible\n\
  \  method: get\n  operationId: is-flex-eligible\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chargers/{id}/binding-logs\n  method: get\n  operationId: charger-binding-logs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charger/by-id/{id}/bind\n  method: post\n  operationId: charger-bind\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charger/by-id/{id}/unbind/{placementId}\n  method: post\n  operationId: charger-unbind\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charger/by-id/{id}/bind/{placementId}\n  method: post\n  operationId: charger-rebind\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charger/by-id/{id}/schedule\n  method: get\n  operationId: charger-schedule-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charger/by-id/{id}/schedule\n  method: put\n  operationId: charger-schedule-put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charger/by-id/{id}/led/brightness\n  method: get\n  operationId: charger-brightness-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charger/by-id/{id}/led/brightness\n  method: put\n  operationId: charger-brightness-put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile\n  method: get\n  operationId: get-profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: delete\n\
  \  operationId: delete-account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile/metadata\n  method: patch\n  operationId: update-user-metadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile/links/google\n  method: put\n  operationId: link-google-account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /profile/links/google\n  method: delete\n  operationId: unlink-google-account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile/links/apple\n  method: put\n  operationId: link-apple-account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile/links/apple\n  method: delete\n  operationId: unlink-apple-account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile/links/password\n  method: put\n  operationId: putProfileLinksPassword\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile/links/password\n  method: delete\n  operationId: deleteProfileLinksPassword\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile/links\n  method: get\n  operationId: getProfileLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /address/GB/autocomplete\n  method: get\n  operationId: address-gb-autocomplete\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /address/GB/{autocompletion-id}\n  method: get\n  operationId: address-gb-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/charger/by-placement/{id}/charging-timeline/by-period/{period}\n  method: get\n  operationId: timeline-by-period-by-placement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charger/by-adoption-token/{token}/owner\n  method: put\n  operationId: adopt-by-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charger/by-id/{id}/is-adopted\n  method: get\n  operationId: is-adopted\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charger/by-adoption-token/{token}/is-adopted\n  method: get\n  operationId: is-adopted-by-token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charger/by-token/{token}/csr\n  method: put\n  operationId: adopt-by-certificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /charger/by-token/{token}/csr/installer\n  method: put\n  operationId: adopt-by-certificate-installer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charger/by-owner\n  method: get\n  operationId: chargers-by-owner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charger/by-id/{id}/owner\n  method: delete\n  operationId: unadopt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charger/by-id/{id}/adoption\n\
  \  method: get\n  operationId: adoption-full-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/charger/by-token/{token}/csr\n  method: put\n  operationId: adopt-by-certificate-v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/charger/by-token/{token}/csr/installer\n  method: put\n  operationId: adopt-by-certificate-installer-v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/charger/by-owner\n  method:\
  \ get\n  operationId: chargers-by-owner-v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charger/adoption-code\n  method: post\n  operationId: create-adoption-code\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charger/adoption-code/omnibus\n  method: post\n  operationId: create-adoption-code-and-unadopt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charger/adoption-code/{code}\n  method: delete\n  operationId:\
  \ consume-adoption-code\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ota/device/{id}/version\n  method: get\n  operationId: ota-device-version\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ota/device/{id}/upgrade\n  method: post\n  operationId: ota-device-upgrade\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ota/device/{id}/audience\n  method: post\n  operationId: ota-device-audience\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signup\n  method: post\n  operationId: signup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /password-reset\n  method: post\n  operationId: password-reset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /login-status\n\
  \  method: get\n  operationId: login-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/token\n  method: post\n  operationId: postAuthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flex/summary\n  method: post\n  operationId: flex-registration-summary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /currencies\n  method: get\n  operationId: currencies\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /timezones\n  method: get\n  operationId: timezones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batteries\n  method: get\n  operationId: batteries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hypervolt/agentic-access/hypervolt-agentic-access.yml
summary_line: 105 operations · 47 acting · 1 human-in-the-loop
tags:
- Company
- Electric Vehicles
- Chargers
- United Kingdom
- Sustainability
---
